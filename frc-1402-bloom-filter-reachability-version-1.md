---
FRC: "1402"
Title: Bloom Filter Reachability Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

A FIPS node tells each of its neighbors which nodes can be reached through it. It does so with a filter of
1,024 bytes, in which any node address can be looked up, and which serves a mesh of up to about 2,000 nodes.
This document specifies the filter, the message that carries it, what a node puts into it, and when it sends
a new one.

## 1. Overview

A node that wants to find another in the mesh asks its neighbors (FRC-1403). It would be a waste to ask all
of them. So each node keeps, for each of its neighbors, a summary of who can be reached through that one,
and asks only where the answer can be yes. Forwarding uses the same summaries to see which neighbors can
lead to a destination, and takes one that is closer to it in the tree (FRC-1404).

A list of node addresses, at 16 bytes each, would be far too long to send around whenever something changes.
The summary is a *Bloom filter* instead.

### 1.1 What a Bloom filter does

A Bloom filter is a row of bits, all 0 at first. To add an address, a few positions are computed from it,
and the bits there are set to 1. To find out whether an address is in the filter, the same positions are
computed. If one of the bits is 0, the address is not in it. If all are 1, it probably is. Other addresses
may have set the same bits by chance.

So a filter never misses an address that was added, but sometimes says yes to one that was not. Here that
does little harm: a request goes one way in vain. The more addresses are in a filter, the more often it
happens. An address cannot be taken out again, since its bits may also belong to others. A filter without it
has to be made anew.

Two filters can be joined by taking the OR of their bits. The result contains what either contained, and is
no larger. This is what makes it possible to summarize a whole part of the mesh in 1,024 bytes.

### 1.2 How the filters spread

The filters follow the spanning tree (FRC-1401). In it, every node but one, the root, has one of its
neighbors as its parent. Links between other neighbors are not part of the tree. A node's *tree peers* are
its parent and its children. To each of its neighbors, or *peers*, a node sends a filter with its own
address and everything that its *other* tree peers have told it (Section 5.3 has one exception):

```text
             R                P tells R:  P, S, T
           /   \              P tells S:  P, T, R, O
          P     O             P tells T:  P, S, R, O
        /   \                 P tells O:  P, S, T, R, O
       S     T                            (P and O also have a link,
                                           which is not in the tree)
```

So each node knows for each tree peer who is on the other side. A peer that is not a tree peer, like O for
P, gets the whole picture, itself included. What it says in return is used to reach nodes through it, but is
not passed on.

The filter is the only message, and it is always sent whole. When something changes, the nodes concerned
send new ones, and the change moves through the tree from node to node.

### 1.3 How large a mesh can be

All filters have the same size, so they get fuller as the mesh grows. One that holds all nodes of a mesh of
800 is wrong for about one address in a hundred that it does not hold, and at 2,000 nodes for one in six.
Beyond about 2,100 nodes it is wrong so often that receivers may discard it (Section 5.2). That is the limit
of version 1.

### 1.4 Terms

*Link*, *link MTU*, *peer*, *frame*, *rekey*, and *to install* and *to drop a peer* are as in FRC-1201.
*Parent*, *child* and *tree peer* are as in FRC-1401. A *neighbor* is a peer.

All times are measured on a clock that only runs forward at a steady rate, as in FRC-1201. Requirement
words, data types and notation are as in FRC-0002.

## 2. The filter

### 2.1 Its size

A filter has 8,192 bits, and an address sets 5 of them. That is small enough to send whole in one frame, and
5 is the best number for about 1,100 addresses. Both numbers are fixed. Filters can only be joined if they
were made in the same way, and one that was received cannot be made again in another way, because it does
not tell which addresses are in it.

### 2.2 The bits of an address

What is put into a filter is the node address, as its 16 bytes (FRC-1101). Its positions MUST be computed
like this:

1. Take the SHA-256 of the 16 bytes.
2. Read bytes 0 to 7 of it as a `u64le`, `h1`, and bytes 8 to 15 as a `u64le`, `h2`.
3. For `i` from 0 to 4, the position is `(h1 + i * h2) mod 8192`. It makes no difference if the sum
   overflows 64 bits.

Position `j` is bit `j mod 8` of byte `floor(j / 8)`, where bit 0 is the lowest of a byte.

An address *is in* a filter if all of its bits are 1. Two of the five positions can be the same. The address
then has fewer bits.

### 2.3 How often it is wrong

If a share `f` of the bits is set, the filter says yes to an address that was not put in with the
probability `f^5`. This is its *error rate*. With `n` addresses, `f` is about `1 - e^(-5n / 8192)`:

| Addresses | Share of bits set | Error rate |
| --------- | ----------------- | ---------- |
| 100 | 6% | 0.00007% |
| 400 | 22% | 0.05% |
| 800 | 39% | 0.9% |
| 1,200 | 52% | 3.8% |
| 1,600 | 62% | 9.4% |
| 2,000 | 70% | 17% |
| 2,114 | 72% | 20% |
| 2,500 | 78% | 29% |

## 3. What a node sends

The *stored filter* of a peer is the last one that the node has accepted from it. The filter that a node
sends to a peer MUST contain exactly these:

- the node's own address;
- the stored filters of all its tree peers, except that of the peer it is sent to.

There is one exception. For a child that gives the node's own filter back to it, Section 5.3 allows
something else in the place of the child's stored filter.

A node MUST NOT add that peer's own filter. It would tell the peer that it can reach through the node what
the node can only reach through the peer. And it MUST NOT add the filter of a peer that is not a tree peer.

A node makes each filter anew from the stored ones, and so an address goes away when the node that put it in
is gone. This works because there are no circles in a tree. In a circle, nodes could go on telling each
other about a node that is gone, for ever. A circle can arise all the same, when a node takes another for
its child that has a different parent by now. Section 5.3 is about that.

A node sends filters to all its peers, whether they are tree peers or not. For one that is not, no filter is
left out, apart from the exception of Section 5.3.

The addresses in a peer's stored filter are those that may be reached through it. The filter does not say
how far away they are, or whether another peer is the better way. If a node has no filter from a peer,
nobody can be reached through it as far as this document is concerned.

While a change is on its way, a filter can still have a node that is gone, or lack one that has come. A
stored filter does not expire, since a peer sends no new one as long as nothing changes. It is used until
there is a newer one, or until the peer is dropped or has restarted.

## 4. The FilterAnnounce

### 4.1 Layout

A `FilterAnnounce` is a message of the FIPS Mesh Protocol (FMP, FRC-1201), which encrypts everything on a
link. Its type is `0x20`. It goes to one peer and is never passed on. The offsets count from the type:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x20  |                       :
      +-------+     sequence (8)      :
      :       +-------+-------+-------+
   8  :       | count | size  |       :
      +-------+-------+-------+       :
      :      filter (1024 bytes)      :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x20` |
| `sequence` | 1 | `u64le` | The number of this message (Section 5.1) |
| `hash_count` | 9 | `u8` | The number of bits for each address, `5` |
| `size_class` | 10 | `u8` | The size of the filter, which is `512 << size_class` bytes. In version 1 always `1` |
| `filter` | 11 | `bytes[1024]` | The filter, in the order of Section 2.2 |

The message is 1,035 bytes long. A sender MUST set `hash_count` to 5 and `size_class` to 1. A receiver MUST
discard a message with other values, and one that is shorter or longer than 1,035 bytes.

### 4.2 It needs a link that can carry it

The frame with a `FilterAnnounce` is 1,071 bytes long, of which FMP adds 36, and FMP does not split it. Over
a link with a smaller link MTU, which FRC-1301 allows, it cannot be sent, and the rules of Section 5 for
sending do not apply there. The link then works, but the peer never learns whom it can reach through this
node, and nothing tells it so. A link that is to be of use for more than its two ends needs a link MTU of at
least 1,071 bytes.

## 5. Sending and receiving

### 5.1 When to send

After a peer has been installed, a node MUST send it a filter. From then on it MUST send a new one whenever
the filter for this peer is no longer the same as the last one it sent. That can be when it has accepted a
filter from another peer, when a peer has been dropped, or when another peer has become a tree peer or
ceased to be one. If the change is undone before the filter is sent, there is nothing to send.

A node MAY send the same filter again. A peer that has it accepts it like any other.

**Not too soon.** A new peer might not be who it seems: its first message may be an old one that somebody
sends again from a forged address (FRC-1201). Whoever really has that address would then get the filter,
again and again (Section 5.4). A node MUST NOT send a filter to a peer before it has *heard from* it, as
FRC-1201 defines it. It MAY also wait for the first frame from a peer that it dialed itself.

**Not too often.** A node MUST NOT send two filters to one peer within 500 ms. The peer has no other
protection, since it must not discard them for being too many (Section 5.2). The node may leave more time
between them. Filters from before the peer was last established do not count. A filter that has to wait is
sent afterward, with what is true by then, and the changes in between are left out. But a node MUST NOT put
it off for ever.

**The sequence.** By the sequence, a receiver tells a new filter from an old one that arrives late. Each
`FilterAnnounce` MUST have a larger `sequence` than all that the node has sent to that peer since the node
started, also if the link has been set up anew in between. The peer may not have noticed that, and would
discard anything with a smaller number. A `sequence` MUST NOT be 0, which stands for no filter yet. There
can be gaps, so a node can use one counter for all its peers (but see Section 9).

**If sending fails,** the node MUST try again, with a new `sequence`. It may find out only later that a
frame has never left. Then the filter counts as lost (Section 5.4).

### 5.2 What to do with one that arrives

A receiver goes through these steps. To discard a filter means that the stored one stays, and that nothing
is sent.

1. If the message does not have the form of Section 4.1, it MUST discard it.
2. If `sequence` is 0, or not larger than that of the last one it accepted from this peer, it MUST discard
   it. It is an old one that was overtaken.
3. If the filter is too full, it MAY discard it. It MUST NOT do so if the error rate (Section 2.3) is 20% or
   less, which is up to 5,937 bits set.
4. Otherwise it MUST accept the filter, which then takes the place of the one before. That is also so for
   a filter from a child that gives the node's own filter back to it. Section 5.3 says what the node may do
   then.

Step 3 is a protection. A filter with nearly all bits set says yes to every address. A peer that sends one
would get requests for everybody, and if it is a tree peer, it would spoil the filters that the node sends
to others. A receiver that is stricter than 20% would shut out honest nodes in a mesh that is not yet too
large. The price is paid in a mesh that has grown too large: there, the filters of honest nodes are
discarded, and the receiver goes on with the last one it accepted. The sender is not told. It sends its
filter however full that is, because the receiver may accept more than 20%.

A node MUST NOT discard a filter because its peer sends too many. The peer would believe that it has
arrived. A node that gets more than it can handle may put one off, and may skip it once it has accepted a
newer one from the same peer.

### 5.3 A child that gives back what it was told

When a child gets another parent, it sends its old parent a new filter. The old parent is no longer its tree
peer, so this filter contains everything the child knows. That includes what the new parent has told it,
which is nearly the whole mesh, and so most of what the old parent had told it before. If the filter arrives
before the child's announcement of its new parent (FRC-1401), the old parent believes until then that it can
reach most of the mesh through its child, and tells its own parent so.

Mostly this is over when the announcement arrives. It can also last: the announcement may be lost, or a
node further down may have such a child of its own. Then what a node tells its child comes back to it again
and again. That is a circle (Section 3), and a node that has left the mesh stays in the filters for as long
as it lasts.

A filter from a child *gives back* the node's own if both of these are true for the last filter that the
node has sent to the child, or for one that was the last until shortly before:

- It contains clearly more of that filter than chance explains, however full the two are, up to the limit
  of step 3 of Section 5.2. If 60% of the bits of a filter are set, it has about 60% of the bits of any
  other one by chance. Only clearly more than that says something.
- It contains most of the node's ancestors (FRC-1401), or most of the node itself and its other children,
  counting only those that are in the filter that was sent. None of these can be below an honest child. The
  first condition is not enough without this one: a part of the mesh can really have moved to below the
  child, and the child's filter then has much of what the child was told before.

While the filters of a child give back the node's own, a later one does so too if it meets the second
condition alone.

The node accepts such a filter like any other (Section 5.2), and it goes on using it to see who can be
reached through the child. But in the filters that it sends (Section 3), it MAY put one of these in the
place of that child's stored filter:

- the last filter from the child that did not give back the node's own, for a short time, until it is clear
  where the child is;
- the child's address alone, for a short time, so that nodes that are gone drop out of the circle;
- nothing, if another of its tree peers has the child in its filter, and most of what was below the child.
  The child then most likely has another parent. For as long as that is so, the node treats it as a peer
  that is not a tree peer, also when it passes on a request (FRC-1403).

When it does this and for how long is its own choice, but there are three conditions:

- It MUST NOT do so for a child whose stored filter does not give back the node's own. The first filter
  from the child that does not do so ends it.
- It MUST NOT leave out for long what is below a child that no other tree peer has in its filter. Nodes that
  really are below the child cannot be found from elsewhere in the meantime. And a filter can meet the
  second condition by chance although the child is honest: one with 1,000 addresses has a given other
  address in about one case in 50 (Section 2.3).
- It MAY leave them out for longer only while the filters it sends would otherwise be so full that a
  receiver may discard them (Section 5.2, step 3), and only if that brings them under this limit.

About 10 s is a good time to find out where the child is. Most announcements of a new parent have arrived
by then. If the child says again that the node is its parent (FRC-1401), that counts for more than what
another peer has in its filter. About 8 s is enough for a filter to go once round most circles, and a
minute or more should lie between two such pauses.

### 5.4 When one is lost

A peer that has missed a filter does not know it and cannot ask for it. It would go on with the old one
until the next change, which in a quiet mesh may be a long time. After sending a filter to a peer, a node
MUST therefore send one again at some point, unless the peer's reports, which count the frames that have
arrived, show that this one or a later one is among them. FRC-1202 describes how to tell. What it sends is a
new message with the filter as it is then, and a new `sequence`. This goes on until the reports show it, or
until the peer is dropped. A node MUST NOT stop after a number of attempts, even if the peer never sends a
report.

When and how often is its own choice. It should leave more and more time in between, up to a limit.

## 6. When peers come and go

FMP reports four events for each peer (FRC-1201). In each case the node MUST do this:

| Event | What the node does |
| ----- | ------------------ |
| Established | Begins without a stored filter from the peer, and sends it its own as soon as it has heard from it (Section 5.1) |
| Lost | Forgets the peer's stored filter and its sequence, what it has concluded about the peer under Section 5.3, and which filters it has sent to the peer. Its own sequence goes on (Section 5.1) |
| Restarted | The same as if the peer had been lost and then established |
| Switched | Sends the peer its filter, even if it is the same as the last one. The peer may have lost what it had |

When a peer is lost or has restarted, the filters for the others may change, and the node then sends them
(Section 5.1). Forgetting the sequence of a peer that has restarted is essential. The peer may count from
the beginning again, and its filters would otherwise be discarded.

**One case is not reported.** A peer that has lost the link without restarting may set it up again in a way
that FMP takes for a rekey (FRC-1201). To the node nothing has happened, but the peer has no filter from it
any more. The node cannot tell this from any other rekey. So it MUST send its filter again after each rekey,
whichever of the two began it, even if the filter is the same.

## 7. Conformance

Every FIPS version 1 implementation has to conform to this document. It is free in when it sends within the
limits of Sections 5.1 and 5.4, and in whether and how it uses step 3 of Section 5.2 and the exception of Section 5.3.

## 8. Security considerations

**A filter is only a claim.** It is not signed, and nobody can check it. A peer can say that it reaches
anybody. It then gets the requests for them. If its place in the tree is close enough too, it also gets
their traffic, which it can drop but not read (FRC-1404, FRC-1501). What a tree peer passes on from further
away is only as true as every node on the way has been. The one limit is step 3 of Section 5.2.

**A tree peer can spoil the filters of others.** What it sends is part of what the node sends to its other
peers. If it fills its filter just below what the node accepts, those of the node can become too full for
its peers. They then keep the old ones, and no longer hear of changes. Section 5.3 does not protect against
a peer that means harm: such a peer can leave out the few addresses by which the node would recognize its
own filter.

**Bad addresses.** For about one node address in 2,000, some of the five positions are the same, and for one
in 8,000 all of them. Such an address appears to be in many filters it is not in. Anyone can make keys until
they have one like that. It harms mostly the node that has it.

**Common mistakes:**

- Reading `h1` and `h2` with the most significant byte first, or counting bits from the highest.
- Hashing the text form of an address, and not its 16 bytes.
- Putting a peer's own filter into the one that is sent to it, or adding those of peers that are not tree
  peers.
- Expecting that sequences have no gaps.
- Starting the sequence again when a link is set up anew.
- Keeping the sequence of a peer that has restarted, when FMP reports the restart in a rekey.

## 9. Privacy considerations

**The peers** of a node can test for every node address they know whether it is in the filter. A tree peer
thus learns whether that node is on the other side of the link, and any other peer whether it is in the
mesh. They cannot read the addresses from the filter if they do not know them.

**Changes show something too.** A new filter comes when somebody has joined, left or moved. If a node uses
one counter for all its peers, the gaps in the sequence show how many filters it has sent to others.

**Someone who listens on a link** cannot read a filter, but recognizes it by its length of 1,071 bytes, and
sees when something has changed.

## 10. Registries

This document creates no registry. The type `0x20` is in the registry of FMP message types (FRC-1201).

## 11. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1101, "Identity and Addressing Version 1", for the node address.
- FRC-1201, "FIPS Mesh Protocol Version 1".
- FRC-1202, "Metrics Measurement Protocol Version 1", for telling whether a filter has arrived.
- FRC-1401, "Spanning Tree Protocol Version 1", for the parent and the children.
- [FIPS180-4] "Secure Hash Standard (SHS)", FIPS PUB 180-4, for SHA-256.

For context:

- FRC-1301, "Transports Version 1", for the link MTU.
- FRC-1403, "Mesh Lookup Version 1".
- FRC-1404, "Mesh Forwarding Version 1".
- FRC-1501, "FIPS Session Protocol Version 1".
- [BLOOM] Bloom, B., "Space/Time Trade-offs in Hash Coding with Allowable Errors", Communications of the
  ACM, 1970.
- [KM2006] Kirsch, A. and M. Mitzenmacher, "Less Hashing, Same Performance: Building a Better Bloom Filter",
  2006, for computing all positions from two numbers.

## Appendix A. Test vectors

### A.1 The bits of an address

| | A | B | C |
| - | - | - | - |
| Node address | `7c79f3071e28344e8153bf6c73c294eb` | `4fbdbf30768ac87343fc0ebf5a5ed37c` | `c6e87880c9204af27d2c02e857dfb4f4` |
| Its SHA-256, bytes 0 to 15 | `f83c6ec8017f27aa261ed66a8b6271b3` | `e80fc2bfc308081b368efe785fb05bc0` | `236799c4fa7be1bec2521801222855d9` |
| `h1` | `0xaa277f01c86e3cf8` | `0x1b0808c3bfc20fe8` | `0xbee17bfac4996723` |
| `h2` | `0xb371628b6ad61e26` | `0xc05bb05f78fe8e36` | `0xd9552822011852c2` |
| Positions | 7416, 6942, 6468, 5994, 5520 | 4072, 7710, 3156, 6794, 2240 | 1827, 6629, 3239, 8041, 4651 |
| Bytes of the filter | 927: `01`, 867: `40`, 808: `10`, 749: `04`, 690: `01` | 509: `01`, 963: `40`, 394: `10`, 849: `04`, 280: `01` | 228: `08`, 828: `20`, 404: `80`, 1005: `02`, 581: `08` |

### A.2 Messages

A has the tree peers B and C. Each of them has sent it a filter with only its own address. D is a peer of A,
but not a tree peer. Bytes of the filter that are not listed are zero.

**A, before it has a filter from B or C**, with `sequence` 1:

- First 11 bytes: `2001000000000000000501`
- Filter: the bytes of A in Section A.1
- SHA-256 of the message: `5e626e8f0d4adaadd92d6d00f2918fc04eb6605be3ada5405b61d42b58b96c22`

**A to B**, with `sequence` 7. It contains A and C:

- First 11 bytes: `2007000000000000000501`
- Filter: 228: `08`, 404: `80`, 581: `08`, 690: `01`, 749: `04`, 808: `10`, 828: `20`, 867: `40`, 927: `01`,
  1005: `02`
- SHA-256 of the message: `05b941d0d882855ec5ce2de72378267217995fa660e7bddc5a6879e56e50910a`

**A to D**, with `sequence` 8. It contains A, B and C:

- First 11 bytes: `2008000000000000000501`
- Filter: 228: `08`, 280: `01`, 394: `10`, 404: `80`, 509: `01`, 581: `08`, 690: `01`, 749: `04`, 808: `10`,
  828: `20`, 849: `04`, 867: `40`, 927: `01`, 963: `40`, 1005: `02`
- SHA-256 of the message: `5edf6708823d4770cc809c5b3386b229f94533c6e63b49ec87917cbe5772731f`

### A.3 Messages that are discarded

Each is the first message of A.2 with one change:

- `size_class` 0 and a filter of 512 bytes, or 2 and 2,048 bytes, or 4 and the same filter;
- `hash_count` 0 or 7;
- one byte less, or one more.

A receiver whose last accepted `sequence` from the peer is 7 discards a message with 0, 6 or 7, and accepts
one with 8.

### A.4 Too full

| Bits set | Error rate | A receiver |
| -------- | ---------- | ---------- |
| 5,937 | 0.199933 | Must not discard it for being too full |
| 5,938 | 0.200102 | May discard it |
| 8,136 | 0.966284 | May discard it |
