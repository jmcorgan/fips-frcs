---
FRC: "1401"
Title: Spanning Tree Protocol Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

FIPS nodes arrange themselves in a tree that spans the whole mesh. Each node picks one of its neighbors as
its parent, and the chain of parents up to the root is the node's place in the mesh. From two such places
anyone can tell how far apart two nodes are, and which neighbor is closer to a destination. This document
specifies the tree, the message in which nodes tell each other where they are in it, and the rules by which
they agree on one root and find a new place when something changes.

## 1. Overview

In a mesh with no center, a node has to decide for each datagram which of its neighbors to give it to. It
does not have a map. What it needs is a way to tell whether a neighbor is closer to the destination than it
is itself. If every hop gets closer, the datagram arrives, and never goes in circles.

The spanning tree provides that. One node is the *root*. Every other node has one of its neighbors as its
*parent*, so that the chain of parents always ends at the root:

```text
              R                    R:  (R)
            /   \                  P:  (P, R)
           P     O                 O:  (O, R)
          /                        S:  (S, P, R)
         S
```

The list on the right is each node's *coordinate*: its own node address, which is 16 bytes computed from its
public key (FRC-1101), then its parent's, and so on up to the root. Two coordinates are enough to count the
steps between two nodes in the tree. From S to O it is three: up to P, up to R, down to O.

The tree does not say which way traffic goes. Links that are not part of it are used as well, whenever the
neighbor at the other end is closer to the destination. FRC-1404 decides that. The tree only gives the
measure. Once it has settled, there is always a way: the parent or one of the children is one step closer. A
node learns the coordinate of a destination by a lookup (FRC-1403) or from the messages of a session
(FRC-1501).

### 1.1 How it comes about

Nobody plans the tree. Each node sends its neighbors a message with its own coordinate, the `TreeAnnounce`,
and sends it again whenever its place changes. From what its neighbors have told it, a node decides by
itself:

- **Who is the root?** The node with the smallest node address in the mesh. An address never changes and
  looks the same from everywhere, unlike a node's position or the quality of its links. So all nodes come to
  the same answer without a vote. Whenever a node hears of a smaller root than the one it has, it joins that
  one and tells its neighbors, and so the news spreads until all agree.
- **Who is my parent?** One of the neighbors that lead to that root. Which one is the node's own choice. It
  normally takes one that is near the root and has a good link.

A node that has just started, and knows nobody, is its own root. When two parts of a mesh meet, the part
with the larger root joins the other. When the root disappears, its neighbors notice, and the next smallest
takes its place.

### 1.2 Why it is done this way

A node only needs to remember one coordinate for each of its neighbors, however large the mesh is. And the
only costs it uses are those of its own links. In many routing protocols, each node adds the cost of its own
link to what it was told and passes on the sum. In a mesh that anyone can join, a node could claim any cost,
and nobody could check it. Here costs are never passed on. They only play a part when a node chooses among
its own neighbors (Section 5.3).

The price is that the tree is good but not the best possible, and that a node has to believe its neighbors
about the way from them to the root (Section 3).

### 1.3 Terms

*Link*, *link MTU*, *peer*, *frame*, *to install* and *to drop a peer* are as in FRC-1201. A *neighbor* is a
peer. An *announcement* is a `TreeAnnounce`. Node addresses are compared byte by byte, first byte first, to
see which is smaller.

All times are measured on a clock that only runs forward at a steady rate, as in FRC-1201. Requirement
words, data types and notation are as in FRC-0002.

## 2. Places in the tree

### 2.1 Coordinates

A coordinate is a list of node addresses. It starts with the node itself and ends with the root. The
coordinate of a root has one entry, itself. That of any other node is its own address followed by the
coordinate of its parent. The root at the end is the one the node *has*. A node without a parent is *a
root*. Until the mesh has settled there can be several.

The *depth* of a node is the number of steps to the root, which is one less than the number of entries.

### 2.2 Tree distance

The *tree distance* of two coordinates is the number of steps between them in the tree: up from one to the
first node they have in common, and down to the other.

To compute it, compare the two lists from the end, where the root is, and count how many entries are the
same before the first difference. If this is `m`, and the lists have `a` and `b` entries:

```text
distance = (a - m) + (b - m)
```

If the roots differ there is no distance. The two nodes are in different trees and cannot be compared.

### 2.3 The step toward a destination

FRC-1404 needs to know which peer is the next step toward a destination by the tree alone. This is the
*greedy tree step*. Given the node's own coordinate, those of its peers, and that of the destination:

1. If the node's root is not that of the destination, there is no such peer.
2. Otherwise it is the peer with the smallest distance to the destination, among those with the same root,
   if that distance is smaller than the node's own. If it is not smaller, there is no such peer.

If several are equally close, the node may take any of them. But a peer that is only as close as the node
itself MUST NOT be taken. Two nodes could otherwise hand a datagram back and forth without end.

### 2.4 Parent and children

The *children* of a node are the peers whose last accepted announcement names it as their parent. Its parent
and its children together are its *tree peers*. FRC-1402 uses them: a node tells every peer who can be
reached through it, and takes that from what its tree peers have told it.

## 3. What can be checked and what cannot

A `TreeAnnounce` is signed by the node that sends it, with its node key. The signature covers only the
node's *declaration*: who its parent is, with a number that grows with each new declaration, and a
timestamp. The rest of its coordinate is what the parent said about itself, and what that one's parent said,
and so on. No one has signed it.

So a node knows for certain that its peer makes this claim about its own parent. It takes on trust that this
parent agrees, that the nodes above it are really there, and that there is a root at the end. A node that
lies can do harm, which Section 9 describes. Version 1 accepts that.

## 4. The TreeAnnounce

### 4.1 Layout

A `TreeAnnounce` is a message of the FIPS Mesh Protocol (FMP, FRC-1201), which encrypts everything on a
link. Its type is `0x10`. It goes to one peer and is never passed on. The offsets count from the type:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x10  |version|               :
      +-------+-------+               :
      :         sequence (8)          :
      +-------------------------------+
  10  :         timestamp (8)         :
      +-------------------------------+
  18  :          parent (16)          :
      +-------------------------------+
  34  :           count (2)           :
      +-------------------------------+
  36  :    entries (32 bytes each)    :
      +-------------------------------+
      :        signature (64)         :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x10` |
| `version` | 1 | `u8` | `0x01`, the version of this format |
| `sequence` | 2 | `u64le` | The number of this declaration (Section 6.1) |
| `timestamp` | 10 | `u64le` | Any value. It is signed, and a receiver ignores it |
| `parent` | 18 | `bytes[16]` | The node address of the parent, or the sender's own if it is a root |
| `count` | 34 | `u16le` | The number of entries, at least 1 |
| `entries` | 36 | `bytes[32 * count]` | The sender's coordinate, one entry for each node, the sender first and the root last |
| `signature` | 36 + 32 * `count` | `bytes[64]` | Section 4.2 |

Each entry:

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `node_addr` | 0 | `bytes[16]` | The node address |
| `sequence` | 16 | `u64le` | Any value. A receiver ignores it |
| `timestamp` | 24 | `u64le` | Any value. A receiver ignores it |

In the entries, a node usually writes the sequence and timestamp of its own declaration, and for the others
what its parent sent. They can help someone who looks for a fault. Nothing depends on them, and they are not
signed.

### 4.2 The signature

The declaration of a node is these 48 bytes:

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `node_addr` | 0 | `bytes[16]` | The node address of the sender, as in its first entry |
| `parent` | 16 | `bytes[16]` | As in the message |
| `sequence` | 32 | `u64le` | As in the message |
| `timestamp` | 40 | `u64le` | As in the message |

The signature is a BIP340 signature over the SHA-256 of these bytes, made with the node key as FRC-1101
specifies. A node MUST sign only declarations about itself. The length of 48 bytes keeps such a signature
from being taken for any other that the node key makes (FRC-1101), so it cannot be changed without looking
at the others.

### 4.3 Checking it

A receiver MUST discard a `TreeAnnounce`, without an answer and without changing anything, unless all of
these are true:

1. `version` is `0x01`, `count` is at least 1, and the message is at least `100 + 32 * count` bytes long.
   Anything after the signature is ignored.
2. The first entry is the node address of the peer that sent the frame.
3. The signature is valid under the public key of that peer, which is known from the handshake. The key is
   never taken from the message.
4. If `parent` is the sender itself, there is one entry. Otherwise there are at least two, and the second is
   `parent`.
5. The last entry is the smallest of all node addresses in the list, since the root is always the smallest
   node.

Frames can overtake each other, so it MUST then compare `sequence` with that of the last announcement it
accepted from this peer. If it has one, and the new sequence is not larger, it MUST ignore the message.
Otherwise it accepts it, and the new coordinate takes the place of the old one.

**What is accepted although it looks wrong:**

- A coordinate that contains the receiver itself. Every child of a node sends it one. It is stored like any
  other, because the node needs it to know its children and for the step of Section 2.3. Section 5.1 says
  what it means for the choice of a parent.
- A coordinate with the same address twice. No honest node adds one, but it passes on what it got from its
  parent, and nodes in use today accept it. It is no danger to the rule of Section 2.3.

### 4.4 Its size, and how deep a tree can be

FMP does not split messages. The frame with a `TreeAnnounce` is `136 + 32 * count` bytes long, of which FMP
adds 36, and has to fit the link MTU (FRC-1301). A link of 1,280 bytes carries coordinates of up to 35
entries, one of 1,400 bytes up to 39, and one of 256 bytes, the smallest allowed, only 3.

There is no other limit to the depth of a tree. But a node whose coordinate is too long for a link cannot
announce itself there, and the rules of Section 6 for sending do not apply until it fits. Its peer goes on
with the last coordinate it got, or has none, and nothing tells it so. If the root in that coordinate
leaves, the peer may keep it and pass it on, until the link is dropped or the coordinate fits again. So the
links should leave room for the deepest tree that is expected, and a node should tell whoever runs it when
an announcement does not fit.

### 4.5 Coordinates in other messages

Lookup requests and answers (FRC-1403) and session messages (FRC-1501) contain coordinates too, in a shorter
form:

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `count` | 0 | `u16le` | The number of node addresses |
| `addresses` | 2 | `bytes[16 * count]` | The node addresses, the node itself first and the root last |

Where a coordinate may be left out, a `count` of 0 says that there is none. Where it is required, a `count`
of 0 is an error, and so is a field that is shorter than its `count` says. What else has to be checked is
specified where the message is.

## 5. Choosing a parent

### 5.1 What a peer offers

A node goes by the last coordinate it has accepted from each of its peers. A peer *offers* the root at the
end of its coordinate, unless the coordinate contains the node itself. In that case it offers nothing: its
way to the root goes through this node, and says nothing about whether the root can still be reached without
it.

Take the smallest root that any peer offers. The peers that offer it are the *candidates*.

### 5.2 The rules

A node MUST look at its choice again each time it accepts a `TreeAnnounce`, and when it loses its parent. It
may do so at other times, for example every minute or so, to notice when links get better or worse. The
result has to meet these rules, except in the two cases at the end of this section:

1. **Be the root if nobody has a smaller one.** If no peer offers a root, or if the node's own address is
   smaller than every root it is offered, it MUST be a root itself.
2. **Join a smaller root at once.** If rule 1 does not apply and a peer offers a smaller root than the one
   the node has, or than the one its parent has moved to, it MUST take a candidate as its parent.
3. **Never have a parent that has you above it.** A node MUST NOT have a parent whose coordinate contains
   the node itself. If its parent sends one, the node MUST give it up. If the node's own address is larger
   than the smallest root it is offered, it MUST take a candidate as its new parent, and otherwise be a
   root.
4. **Replace a parent that is gone.** When its parent is lost, the node MUST choose as in rule 3: a
   candidate if its own address is larger than the smallest root it is offered, and otherwise itself as a
   root.
5. **Follow your parent.** If the parent announces another coordinate and remains the parent, the node MUST
   form its own coordinate anew from it.
6. **Never announce a root larger than yourself.** If that would put a root at the end of the coordinate
   that is larger than the node's own address, it MUST be a root itself instead. This can happen when its
   parent moves to a larger root. Its peers would discard such a coordinate (Section 4.3).

Rules 1 to 4 make all nodes agree on one root, and rule 3 breaks loops. A loop can form when two nodes
choose each other at the same moment. Each then sees itself in the other's next announcement. In a longer
loop it takes until the news has gone round. No delay that a node uses to avoid changing too often (Section
5.4) may hold up any of these.

A node that has several candidates may take any of them. It may also go on with its parent as long as no
rule is against it.

**A parent that moves to a larger root.** Another peer may still offer the smaller root by a way that goes
through that parent. Its coordinate is then out of date and will soon be replaced. If this is the peer the
node would take, the node may follow its parent first. If the smaller root is still offered the next time it
looks, rule 2 applies.

**A parent that stays silent.** The link to a new parent may already be dead, since FMP takes 30 s or more
to notice (FRC-1201). A node MAY therefore give up a new parent if no frame has come from it for some time
since it was chosen. It then chooses as if the parent were lost, but keeps it if it would otherwise become a
root. It may also keep it if all the candidates it would then have are peers it has given up in the same
way. A peer that was given up can be left out until a frame arrives from it. But if nobody else offers the
smallest root, rule 2 brings it back the next time the node looks.

### 5.3 A good choice

A good candidate is near the root and has a good link. FRC-1202 gives the cost of a link, which is 1 for a
perfect one, and more for one that is slow or loses frames. So a node can take the candidate with the
smallest

```text
depth + link cost
```

The depth is the candidate's, and the cost is that of the link to it. A cost that is higher by 1 weighs as
much as one more step to the root.

A link that has only just been set up has not been measured yet. FRC-1202 gives it a cost of 1, but that is
not a measurement, and it is lower than that of nearly every link that has been measured. A node that
compares the two makes each new neighbor its parent, and changes back when the first measurement is there.
It should prefer peers it has measured, and look at its choice again when a link gets its first round-trip
time.

### 5.4 Not changing too often

Each change of parent is passed on to every node below, and makes others look up places again. So a node may
wait before it changes only for a better link. It SHOULD change only if the gain is clearly larger than the
difference that the two ends of a link can measure. Otherwise a few nodes can go on changing for ever, each
because of the others. How large a gain it asks for is its own choice. The reference implementation asks for
a fifth of the present sum of depth and link cost.

## 6. Telling the peers

### 6.1 New declarations

A node makes a new declaration, signs it, and gives it a larger `sequence`:

- when it gets another parent, or becomes a root;
- when the node addresses in its coordinate change for another reason, because its parent has another place.

It may do so at other times. The `sequence` MUST be larger than that of its last one, since receivers ignore
any that is not. When a node starts, its first declaration says that it is a root. It may start counting
from the beginning, because its peers have forgotten the old numbers by then (Section 7.1).

### 6.2 When to send

A node always sends its declaration and coordinate as they are at that moment. It MUST send them:

- to a peer that has just been installed;
- to a peer for which FMP reports that it was switched (Section 7.1);
- to a peer with which a rekey was completed (Section 7.1);
- to every peer, when the node has another parent or the node addresses in its coordinate have changed. If
  this is because the parent was lost, it MAY wait a short time first.

A new declaration with the same node addresses in the coordinate need not be sent.

A node MAY leave some time between two announcements to the same peer. If something changes in the meantime,
it sends the newest state when that time is over, and not each state in between. If sending fails, the
announcement counts as lost (Section 6.3).

A node may send its announcement at any other time, since a peer ignores one it already has. Two occasions
are useful:

- **An answer to a larger root.** A peer that announces a larger root than the node has may not have heard
  of the smaller one. The node sends it its own announcement at once.
- **From time to time to everyone**, about once a minute. That repairs whatever has gone wrong unnoticed.

### 6.3 When one is lost

A peer that has missed an announcement does not know it and cannot ask for it. It might stay with the wrong
root. After sending an announcement to a peer, a node MUST therefore send its current one again at some
point, unless the peer's reports, which count the frames that have arrived, show that this one or a later
one is among them. FRC-1202 describes how to tell. This goes on until the reports show it, or until the peer
is lost. A node MUST NOT stop after a number of attempts, even if the peer never sends a report.

When and how often is its own choice. It should leave more and more time in between, up to a limit.

## 7. When peers come and go

### 7.1 What FMP reports

FMP reports four events for each peer (FRC-1201). In each case the node MUST do this:

| Event | What the node does |
| ----- | ------------------ |
| Established | Sends the peer its announcement |
| Lost | Forgets the coordinate and the sequence it had from the peer. If it was the parent, chooses a new one (Section 5.2) |
| Restarted | The same as if the peer had been lost and then established |
| Switched | Sends the peer its announcement, since the last one may not have arrived |

Forgetting the sequence of a peer that has restarted is essential. The peer may count from the beginning
again, and its announcements would otherwise be ignored.

**One case is not reported.** A peer that has lost the link without restarting may set it up again in a way
that FMP takes for a rekey (FRC-1201). It has then forgotten the announcement, and the node cannot tell this
from any other rekey. So it MUST send its announcement again after each rekey, whichever of the two began
it. A peer that still has it ignores it.

### 7.2 When a link is lost

Only the two nodes at its ends notice directly. If the link was not one between parent and child, nothing
changes in the tree. If it was, the child looks for another parent:

- **Another peer still offers the same root.** The child takes it. Its coordinate changes and those of the
  nodes below it, and nobody else's.
- **None does.** Then the child may have lost the root altogether. Its own children still announce the old
  root, but by a way that goes through the child, so they offer nothing (Section 5.1). It takes the smallest
  root it is offered, or becomes one. The nodes below follow, one after the other.

A node cannot tell whether only its link is gone or the root itself, and it does not have to. The rules are
the same.

### 7.3 When the root is lost

The former neighbors of the root notice first, and each acts as above. The news then travels down the tree.
For a while there are still coordinates with the old root in them, at nodes that have not heard yet. Since
the old root is the smallest, a node that is offered such a coordinate joins it again, and leaves it when it
is corrected. This can happen several times before all have settled on the new root. It ends because a
coordinate in which a node finds itself offers nothing, so the old root cannot go round for ever, as long as
every announcement fits its link (Section 4.4).

There is no time limit on what a node knows about a root. It is replaced only by a newer announcement, or
forgotten with the peer that sent it.

### 7.4 What others do with a change

A node that gets another place tells more than its neighbors. The filters it sends change with its tree
peers (FRC-1402). What it has remembered about the way to others may no longer be right (FRC-1404). And
others learn its new coordinate from lookups and from the messages of its sessions (FRC-1403, FRC-1501).

## 8. Conformance

Every FIPS version 1 implementation has to conform to this document. It is free to choose among several
candidates, to change its parent early or late within the rules of Section 5.2, and to send more often than
Section 6 demands.

## 9. Security considerations

Only peers can send a `TreeAnnounce`, over an encrypted link. So nearly everything here is about what a peer
can do that has been let in.

**A false root.** A peer can announce a root that does not exist, with an address smaller than all others.
The whole mesh then joins it, through that peer. It can take it back and announce it again, and each time
the whole mesh changes. It could do the same with a real node by making keys until one has a small address.
In version 1 nothing prevents this.

**A false place.** A peer can claim to be close to nodes it has nothing to do with, by putting them in its
coordinate. Traffic for them then comes its way, and it can drop it. It cannot read it (FRC-1501).

**A false cost.** A peer can make its link look better than it is, because the cost comes from its own
reports (FRC-1202), and so become the parent of more nodes. This concerns only its own neighbors, since
costs are not passed on.

**The signature protects little in version 1.** A receiver accepts a declaration only from the node it is
about, over a link that already proves who that is. It would be needed if declarations were passed on to
others.

**Work.** Each `TreeAnnounce` costs the receiver the check of a signature, and one from its parent also a
new signature of its own. A peer can send as many as it likes, and this document sets no limit. A peer that
sends no reports, or false ones, gets the announcement sent again and again, but only as often as the node
chooses.

**Forged addresses.** A node sends its announcement to a new peer before it has heard from it. A recorded
first message of a handshake, sent again from a forged address, can thus make a node send its announcement
there, and send it again until the silent peer is dropped. The announcement is larger than the message that
caused it. FRC-1201 says how a node can limit this.

**Common mistakes:**

- Checking the signature with a key found by an address in the message, and not with that of the peer.
- Taking anything in a coordinate after the second entry for proven. Only the peer's word stands behind it.
- Counting the root in a coordinate that contains the node itself as offered. After the root is lost, a node
  then waits for its own children to change, and is cut off with all of them.
- Comparing coordinates with different roots.
- Accepting a next step that is only as close as the node itself.
- Keeping what a peer sent before it restarted, when FMP reports the restart in a rekey.

## 10. Privacy considerations

**The peers** of a node learn its coordinate, and with it the node addresses of all nodes above it. Someone
who knows the public key of one of them recognizes it. The sequence shows about how often the node has
changed its place, and when it has restarted. A timestamp that is taken from a clock shows how that clock is
set.

**Others in the mesh** see coordinates in lookup requests and answers and in session messages (FRC-1403,
FRC-1501). Every node that passes such a message on can read them, and so learns roughly where those nodes
are in the network.

**Someone who listens on a link** cannot read the announcement. Its length shows the depth of the node.

## 11. Registries

This document creates one registry. The registry page has its current content and the rules that apply to
it. Its policy is FRC Required.

### 11.1 TreeAnnounce versions

- **What the values identify**: the format of a `TreeAnnounce`, in its second byte (`u8`, Section 4.1).
- **Unknown values**: the receiver discards the message. A node that sends only a new version is not seen by
  older ones.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x01` | Version 1 | Section 4.1 |

## 12. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1101, "Identity and Addressing Version 1", for node addresses and signatures.
- FRC-1201, "FIPS Mesh Protocol Version 1".
- FRC-1202, "Metrics Measurement Protocol Version 1", for telling whether an announcement has arrived.

For context:

- FRC-1301, "Transports Version 1", for the link MTU.
- FRC-1402, "Bloom Filter Reachability Version 1".
- FRC-1403, "Mesh Lookup Version 1".
- FRC-1404, "Mesh Forwarding Version 1".
- FRC-1501, "FIPS Session Protocol Version 1".
- [BIP340] "Schnorr Signatures for secp256k1", Bitcoin Improvement Proposal 340.

## Appendix A. Test vectors

The signatures are made with 32 zero bytes as the random input that BIP340 allows, so that they can be
reproduced. Any valid signature is as good.

### A.1 Keys

| Node | Secret key | Public key | Node address |
| ---- | ---------- | ---------- | ------------ |
| R | `0000000000000000000000000000000000000000000000000000000000000002` | `c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5` | `0135da2f8acf7b9e3090939432e47684` |
| P | `0000000000000000000000000000000000000000000000000000000000000003` | `f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` | `7c79f3071e28344e8153bf6c73c294eb` |
| S | `b7e151628aed2a6abf7158809cf4f3c762e7160f38b4da56a784d9045190cfef` | `dff1d77f2a671c5f36183726db2341be58feae1da2deced843240f7b502ba659` | `4fbdbf30768ac87343fc0ebf5a5ed37c` |
| O | `0000000000000000000000000000000000000000000000000000000000000009` | `acd484e2f0c7f65309ad178a9f559abde09796974c57e714c35f110dfc27ccbe` | `1c6ad0339ceb13433701dc6b4349363a` |

They have the places of the figure in Section 1.

### A.2 A root

R announces itself with the sequence 1 and the timestamp 1700000000, which it also writes in its entry.

| Quantity | Value |
| -------- | ----- |
| Declaration | `0135da2f8acf7b9e3090939432e476840135da2f8acf7b9e3090939432e47684010000000000000000f1536500000000` |
| Its SHA-256 | `c3d7d59f643a3cc034e5782b9bef589381955aaea8b7eb9bedc099deb6027846` |
| Signature | `d2993f629af2967a56b86dc4aaa23a87c9411ac72b71faf17bc108736a1e7c95ed8711c768106876db6249875df95004bccbe1233d03c37cd522f241d33fb203` |
| `TreeAnnounce`, 132 bytes | `1001010000000000000000f15365000000000135da2f8acf7b9e3090939432e4768401000135da2f8acf7b9e3090939432e47684010000000000000000f1536500000000d2993f629af2967a56b86dc4aaa23a87c9411ac72b71faf17bc108736a1e7c95ed8711c768106876db6249875df95004bccbe1233d03c37cd522f241d33fb203` |
| Coordinate as in Section 4.5 | `01000135da2f8acf7b9e3090939432e47684` |

### A.3 A node at depth 2

S announces P as its parent, with the sequence 7 and the timestamp 1700000300. The other entries are as P
sent them: P with 5 and 1700000200, R with 3 and 1700000100.

| Quantity | Value |
| -------- | ----- |
| Declaration | `4fbdbf30768ac87343fc0ebf5a5ed37c7c79f3071e28344e8153bf6c73c294eb07000000000000002cf2536500000000` |
| Its SHA-256 | `67ea015b0c26d0b72eb4bd4e9245ea5f25fbb1ca77f46eaece6ca38625721504` |
| Signature | `495d908a8c6360cbe53b365b54122dec237c215b0d8786a395df93d07824d8a918ea3d0628f5226ddd4e3f97edc4cc2e9144e889837a5f9cbff21a7cc760add9` |
| `TreeAnnounce`, 196 bytes | `100107000000000000002cf25365000000007c79f3071e28344e8153bf6c73c294eb03004fbdbf30768ac87343fc0ebf5a5ed37c07000000000000002cf25365000000007c79f3071e28344e8153bf6c73c294eb0500000000000000c8f15365000000000135da2f8acf7b9e3090939432e47684030000000000000064f1536500000000495d908a8c6360cbe53b365b54122dec237c215b0d8786a395df93d07824d8a918ea3d0628f5226ddd4e3f97edc4cc2e9144e889837a5f9cbff21a7cc760add9` |
| Coordinate as in Section 4.5 | `03004fbdbf30768ac87343fc0ebf5a5ed37c7c79f3071e28344e8153bf6c73c294eb0135da2f8acf7b9e3090939432e47684` |

### A.4 What a receiver does with changed messages

Each row changes the message of A.3. *Signed again* means with a new, valid signature by S.

| Change | Result |
| ------ | ------ |
| `version` is `0x02` | Discarded |
| The last byte is missing | Discarded |
| `count` is 0, there are no entries, and the signature is the same | Discarded |
| One byte is added at the end | Accepted |
| It comes from P and not from S | Discarded: the first entry is not the sender |
| One bit of `timestamp` at offset 10 is changed | Discarded: the signature is not valid |
| One bit of the sequence in P's entry is changed | Accepted: entries are not signed |
| `parent` is O, signed again | Discarded: the second entry is not `parent` |
| `parent` is S, signed again | Discarded: a root has only one entry |
| The entries are (S, R, P) and `parent` is R, signed again | Discarded: the root is not the smallest |
| The entries are (S, P, P, R) | Accepted |
| It comes a second time, or after one with a larger sequence | Ignored: the sequence is not larger |

### A.5 Distances and steps

| From | To | Distance |
| ---- | -- | -------- |
| (S, P, R) | (S, P, R) | 0 |
| (S, P, R) | (P, R) | 1 |
| (S, P, R) | (O, R) | 3 |
| (P, R) | (O, R) | 2 |
| (R) | (O, R) | 1 |
| (S, P, R) | (O) | None: the roots differ |

In the next table, S has two peers, P and O, and looks for the next step:

| Destination | Distance from S | From P | From O | Next step |
| ----------- | --------------- | ------ | ------ | --------- |
| (O, R) | 3 | 2 | 0 | O |
| (P, R) | 1 | 0 | 2 | P |
| (S, P, R) | 0 | 1 | 3 | None: no peer is closer |
| (R) | 2 | 1 | 1 | P or O |
| (O) | None | None | None | None: the roots differ |

### A.6 Choosing a parent

A node with the address `50...` has these peers. Only the first byte of each address is given, and the rest
is zero. The node's parent is `60`, unless the row says that it is lost. The rules are those of Section 5.2.

| Coordinates of the peers | Result |
| ------------------------ | ------ |
| (60, 10), (70, 20) | The parent stays: `10` is the smallest root offered, and only `60` offers it |
| (60, 10), (70, 05) | `70`, by rule 2 |
| (60, 50, 10), (70, 20) | `70`, by rule 3: `60` offers nothing, and `20` is the smallest root offered |
| (60, 50, 10), (70, 65) | Root, by rule 3: `50` is smaller than `65` |
| `60` is lost, (80, 50, 60, 10), (70, 20) | `70`, by rule 4: the coordinate of `80` contains the node |
| `60` is lost, (80, 50, 60, 10) | Root: nothing is offered |
| (60, 55) | Root, by rule 1 |
