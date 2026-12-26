---
FRC: "1404"
Title: Mesh Forwarding Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

A FIPS node passes on what is meant for others. For each datagram it has to choose the neighbor that is the
next step to the destination. It chooses only neighbors that are closer to the destination in the spanning
tree, and normally one that says it can reach it. This document specifies that choice, what a node remembers
about where others are, and what happens if there is no next step.

## 1. Overview

Traffic between two nodes that are not neighbors goes from node to node. It travels as *datagrams*, each
with the node addresses of its sender and its destination (FRC-1201). Nobody plans the whole way. Each node
only chooses the next step, for each datagram anew, and forgets the datagram.

The nodes form a *tree*: every node but one, the *root*, has one of its neighbors as its *parent*
(FRC-1401). A node knows three things about the mesh:

- **Where others are in the tree.** The *coordinate* of a node is the list of node addresses from the node
  up to the root. Two coordinates are enough to tell how many steps apart two nodes are in the tree.
  Neighbors tell each other theirs. Those of other nodes have to be learned.
- **Who may be reached through each neighbor.** Each neighbor sends a *filter*, a short summary in which any
  node address can be looked up, and which is sometimes wrong (FRC-1402).
- **What each link costs**, from its own measurements (FRC-1202).

### 1.1 How it goes

The basic rule is: *a datagram goes only to a neighbor that is closer to the destination than the node
itself.* So it comes closer with every step, and cannot go in circles. Here S sends a datagram to U:

```text
             R             S to P: P is closer to U than S (3 steps, not 4).
           /   \
          P- - -O          P has two that are closer: R (2 steps) and O (1).
        /   \    \         Both say they can reach U. P takes the one
       S     T    U        with the cheaper link.

    P- - -O is a link      O to U: U is a neighbor of O.
    outside the tree
```

Once the tree has settled, there is always a way: up toward the root, and down again on the other side.
Links that are not part of the tree, like that between P and O, are used as shortcuts whenever they lead
closer.

### 1.2 Where the coordinate comes from

A datagram does not say where its destination is, only who it is. So, unless the destination is a neighbor,
a node needs to have its coordinate. It learns that from a lookup (FRC-1403), or by reading the messages
with which two nodes set up a session, because these contain both coordinates (FRC-1501). It remembers it
for a while in its *coordinate cache*.

If it needs the coordinate and does not have it, it cannot pass the datagram on. It then tries to tell the
sender with a *signal*, and the sender sends the coordinate along the way again.

### 1.3 Terms

*Link*, *link MTU*, *peer*, *frame* and *to hear from a peer* are as in FRC-1201. A *datagram* is a
`SessionDatagram`, also specified there. A *neighbor* is a peer. *Coordinate*, *tree distance* and *greedy
tree step* are as in FRC-1401. The *stored filter* of a peer is as in FRC-1402. A *session* is one between
two nodes that may be far apart, as in FRC-1501.

Node addresses are always compared in all 16 bytes (FRC-1101).

All times are measured on a clock that only runs forward at a steady rate, as in FRC-1201. Requirement
words, data types and notation are as in FRC-0002.

## 2. The next step

### 2.1 Closer

A peer is *closer* to a destination than the node if its tree distance to the coordinate of the destination
is smaller than that of the node. The coordinate of a peer is the last one that the node has accepted from
it (FRC-1401).

There is no tree distance between nodes with different roots. That happens while the mesh is changing. Then:

- A peer that has another root than the destination is not closer.
- If the node itself has another root than the destination, every peer that has the destination's root is
  closer. So traffic can still cross while the mesh settles on one root.
- A peer whose coordinate the node does not have is not closer.

### 2.2 The choice

Three rules bind every node:

1. It MUST NOT send a datagram to a peer that is neither the destination nor closer to it.
2. If it does not have the coordinate of the destination in its cache (Section 3), it MUST NOT send the
   datagram to any peer but the destination.
3. It MUST choose a peer that one of these gives. There is no way (Section 4.2) only if none of them gives
   one:
   - the destination is itself a peer, and the node has heard from it;
   - a closer peer has the destination in its stored filter;
   - the greedy tree step gives a peer. That is the closest of the closer peers, whatever its filter says,
     but only if the node has the same root as the destination.

If these give several peers, which one it takes is its own choice. It is a good choice to go through the
three in this order, and in the second to take the peer with the cheapest link (FRC-1202). Costs change, so
the datagrams of one session may take different ways and overtake each other. The nodes on a new way may not
have the coordinate, and then the datagram is lost (Section 4.2). So a node should not change its choice
without a reason.

There is no default route, that is, no neighbor that gets whatever a node has no better idea for.

These rules also hold for a node's own datagrams, and for the signals of Section 4.

**What the filter is for.** The tree step alone would find a way, but it always takes the closest peer,
however bad its link is. The filters show which other closer peers may lead to the destination, so there is
something to choose from. A filter can be missing or out of date, and then the tree step still works. The
filter MUST NOT take the place of the comparison of distances. It can say yes by mistake, and a peer that is
not closer may send the datagram back.

**A peer it has not heard from** may not be who it seems. A recorded first message of a handshake, sent
again by someone else, can set up a link in the name of another node (FRC-1201). So such a peer does not
count for the first part of rule 3, and a datagram for it is treated like one for any distant node.

### 2.3 Why nothing goes in circles

Each step makes the distance to the destination smaller by at least one, and it cannot be less than 0. If
all nodes on the way have the same coordinate for the destination, and the right ones for their peers, no
node can come twice. The way has at most as many steps as the distance at its beginning. There is no circle
either if a node has another root than the destination and sends the datagram to a peer that has the right
one. To that peer the node is not closer, so it does not send it back.

The datagram is sure to arrive only if this coordinate is also that of the destination as it is now. With an
old one, it can come to where the destination used to be, and end there.

**While the mesh is changing, that can be wrong.** News takes time to spread. Two nodes on the way may then
have different coordinates for the destination, or a node an old one for its peer. A datagram can then go in
circles, even back and forth between two nodes, since the peer it came from is not excluded. Its `ttl`, the
number of steps it may still take, puts an end to it (FRC-1201). The sender is not told, and the traffic
keeps the old entries alive (Section 3.2). So this can last until newer coordinates arrive, often only with
the next rekey of the session (FRC-1501).

## 3. What a node remembers

The coordinate cache has for each node address at most one *entry*, with a coordinate and what the node
knows about its origin.

### 3.1 Two kinds of entries

- **Verified**: from the answer to one of the node's own lookups, whose signature it has checked (FRC-1403).
  It is what the destination has said about itself. For 300 s after it was written, the entry is called
  *fresh*. Using the entry does not make that longer, only a new answer does.
- **Hint**: everything else. In version 1, these are the coordinates in the messages of sessions (FRC-1501).
  Every node on the way reads them there, and so do the two ends. They are not encrypted, and nothing proves
  that they are right, or that they belong to the node they are said to belong to.

Mostly only the two ends of a session look each other up. The nodes in between live on hints.

**When to read them.** The first message of a session normally contains the coordinate of its destination. A
node that writes it to the cache before it chooses the next step can pass on this very message, even if it
has never heard of the destination. A node may also write it afterward, but that is worse. If it did not
know the destination, the message then does not get through, and the sender has to repeat it. That happens
once at each such node on the way, so if there are many, the sender may give up first.

### 3.2 How long an entry stays

An entry MUST stay for at least 300 s after it was last written, or last used to look for a next step, even
if none was found. After that, the node may forget it at any time. Traffic thus keeps alive the entries that
it needs. That matters, because most messages of a session do not contain the coordinates.

An entry may go earlier only for one of these reasons:

- the node has learned that it leads nowhere (Section 3.4);
- the node itself has another place in the tree (Section 3.5);
- there is no more room. How many entries a node keeps, and which it gives up first, is its own choice.

### 3.3 Which coordinate counts

A new coordinate for a node address takes the place of the old one:

- One from the node's own lookup always does. The entry is then verified, and fresh. Even that can be out of
  date, if the destination signed it before it knew of its own move.
- A hint does too, and makes the entry a hint. But the node MAY refuse it:
  - if the entry is verified and still fresh;
  - if the hint has another root than the node itself, and so is of little use (Section 2.2);
  - if it is over a limit that the node has set for hints, in all or from one peer;
  - if it contains the node's own address and, from there to the root, is not the same as the node's
    coordinate. It is certainly out of date then, and would bring back what Section 3.5 deletes.

A refused hint changes nothing. The node goes on with the coordinate it had, if any. That can be an old one,
and the traffic for the destination then goes to the wrong place until a newer coordinate is accepted or the
entry is gone.

**Protecting a fresh entry** keeps others from putting a false coordinate in the place of the one that the
destination has signed. But if the destination moves, it also keeps out the new, true one. For that there is
one exception. A node that has a session with the destination MUST NOT refuse a hint because the entry is
fresh, if all of these are true:

- it comes from the destination itself, in the answer that first sets up their session or in an encrypted
  message of it, and has proved genuine (FRC-1501);
- it is what the destination says about its own place, and begins with its node address;
- it differs from the coordinate in the entry.

The coordinate of the sender in a `SessionSetup` is not covered by this, since nothing proves it. If a node
refuses the one in a `SessionSetup` for itself because the entry is fresh, and it differs from the one in
the entry, the node SHOULD look the sender up (FRC-1403), but not too often. Its answer would otherwise go
to where the sender used to be, and the sender might get no session until the entry is no longer fresh.

A hint does not otherwise have to begin with the address that it is for. A node that starts a session
without knowing where the other is may put its own coordinate there.

### 3.4 When an entry leads nowhere

A node can learn from others that there is no way to where its entry says (Section 4.2). FRC-1501 specifies
when it believes them, since such a report can be false, and which of two things it then does:

- It *removes* the entry.
- It *demotes* it. A verified entry becomes a hint and is no longer fresh. It keeps its coordinate, and
  stays as long as it would have. It is used as before, but the next hint can replace it.

### 3.5 When the node itself moves

Suppose that P is a child of R, T of P, and X of T. P has the coordinate of X in its cache: X, T, P, R. Now
P takes O as its parent. X is still below P, but its coordinate is now X, T, P, O, R. The old one describes
a way through a place where P no longer is. If P used it, it could find that its new parent is closer to X
than itself, and send the datagram up. The parent, which has the new coordinate, would send it back, until
its `ttl` is used up. And because P uses the entry all the time, it would never go.

So whenever its own coordinate changes, because it has another parent, has become a root, or its parent has
another place, a node MUST delete every entry that contains its own node address and, from there to the
root, is not the same as its new coordinate. It MUST do that before it chooses the next step for another
datagram, and also for verified entries.

It MAY also delete any others that contain its own node address, any with another root than its new one, and
any that contain a node above it and lead from there to the root in another way than its new coordinate. It
MUST NOT delete any more because of the change. The others are as good as before, and without them traffic
would stop until the coordinates are sent again.

## 4. What becomes of a datagram

FRC-1201 says what comes first: a datagram for the node itself is delivered, and one whose `ttl` is used up
is discarded. For all others the node makes the choice of Section 2.2. In the cases of Sections 4.2 and 4.3
the node SHOULD tell the sender with a *signal*. FRC-1501 specifies the signals, and how often a node sends
one. There is none about a datagram that is itself a signal, and none about the node's own.

### 4.1 It is passed on

The node sends the datagram to the chosen peer. FRC-1201 specifies what changes in it, and that the node may
mark it if the link is congested.

### 4.2 There is no way

The node MUST NOT send the datagram to any peer, and discards it. What the sender is told depends on whether
the node has the coordinate of the destination in its cache at that moment:

| In the cache | What it means | Signal |
| ------------ | ------------- | ------ |
| No | The node does not know where the destination is | `CoordsRequired` |
| Yes | It knows where the destination should be, but Section 2.2 gives no peer | `PathBroken` |

The second can have several reasons. The destination may be gone or have moved, or it may be below another
root, and no peer with that root has it in its filter.

The signal can be lost as well. If the node has no coordinate for the sender either, and the sender is not
its peer, it cannot send the signal, and the sender learns nothing. That is normal when the way has changed
in the middle of a session and leads over a node that has not carried it before. Delivery is not reliable,
and this is one way in which data is lost. It ends with the next message that carries the coordinates, often
only at the next rekey of the session (FRC-1501).

### 4.3 It is too large

If the frame with the datagram would be larger than the link MTU of the link to the chosen peer (FRC-1301),
the node does not send it, and does not split it. The sender is told with the signal `MtuExceeded`, which
contains that link MTU. The node does not have to look for another peer with a larger link MTU.

### 4.4 It cannot be sent

If it fails for another reason, for example because the link has just been lost or too much is waiting to be
sent, the datagram is lost, and nobody is told.

## 5. Conformance

Every FIPS version 1 implementation has to conform to this document. It is free in which of several peers it
takes (Section 2.2), how large its cache is and what it gives up first, how long it keeps an entry beyond
the 300 s, which hints it refuses within Section 3.3, and what more it deletes within Section 3.5.

## 6. Security considerations

**Hints can be false.** Anyone who can send a datagram through a node can give it a coordinate for any node
address. The traffic for that address then goes to a wrong part of the tree and is lost, or passes by
someone who wants to see it. They cannot read the content (FRC-1501). A false hint cannot break the rule
that every step goes closer, but nodes with different coordinates for the same destination can cause
circles. Each datagram in one ends with its `ttl`, but the next one goes the same way.

- At the two ends, a lookup helps, because its answer is signed. If the node protects fresh entries (Section
  3.3), no hint can replace the coordinate for 300 s but one from the destination itself, unless the node
  demotes or deletes the entry first (Sections 3.4 and 3.5). A node on the way can change the coordinate in
  the destination's message without being noticed, because what proves the message genuine does not cover it
  (FRC-1501).
- The nodes in between only have hints. A false one stays until the next one comes or the node forgets it. A
  node that keeps an entry as long as it is used keeps a false one just as long.

**Too many hints.** Someone who sends hints for many addresses can fill the cache and drive out the entries
of others, whose traffic then stops until their coordinates have been sent again. A node can limit how much
each peer may bring, and give up last the entries that are fresh or in use.

**Signals to a stranger.** The sender in a datagram is not proven. Someone can put another's node address
there, and that one gets the signals. FRC-1501 limits how many.

**Common mistakes:**

- Sending a datagram to a peer that is not closer, because its filter has the destination or because there
  is nobody better.
- Counting an entry as fresh for longer because it is used.
- Refusing the new coordinate that the other end of a session gives for itself because the entry is fresh.
- Forgetting an entry less than 300 s after it was last used.
- Keeping entries that lead through the node's own old place, or deleting entries although its coordinate
  has not changed.
- Measuring times with a clock that can be set.

## 7. Privacy considerations

**The nodes on the way** see who sends to whom, and can read the coordinates in the messages of a session. A
peer learns for what destinations it has been chosen.

**The cache can be probed.** The two signals of Section 4.2 differ, so anyone who sends a datagram through a
node can find out if it has the coordinate of a certain destination. If so, somebody has probably exchanged
traffic with that destination through this node a short time ago.

## 8. Registries

This document creates no registry, and assigns no values. It has no message of its own.

## 9. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1101, "Identity and Addressing Version 1", for the node address.
- FRC-1201, "FIPS Mesh Protocol Version 1", for the `SessionDatagram`.
- FRC-1401, "Spanning Tree Protocol Version 1", for coordinates, distances and the greedy tree step.
- FRC-1402, "Bloom Filter Reachability Version 1", for the filters.
- FRC-1403, "Mesh Lookup Version 1", for verified coordinates.
- FRC-1501, "FIPS Session Protocol Version 1", for hints and signals.

For context:

- FRC-1202, "Metrics Measurement Protocol Version 1", for the cost of a link.
- FRC-1301, "Transports Version 1", for the link MTU.

## Appendix A. Examples

This is the mesh of Section 1.1, where the coordinate of U is U, O, R. The node that chooses is P, with the
coordinate P, R. Its peers are R, O, S and T, and it has heard from all of them. X, Y, V and Q are further
nodes that are not in the drawing.

| Destination | In P's cache | Peers with the destination in their filter | P takes |
| ----------- | ------------ | ------------------------------------------ | ------- |
| O | Nothing | Any | O, which is a peer |
| U | U, O, R | R and O | R or O. Their distances are 2 and 1, that of P is 3 |
| U | U, O, R | R | R by its filter, or O by the tree step |
| U | U, O, R | None | O by the tree step |
| U | U, O, R | S | O by the tree step. S has the distance 4 |
| U | Nothing | R and O | Nobody: `CoordsRequired` |
| X | X, T, P, R | None | T by the tree step |
| X | X, Y, P, R, and Y is not a peer | Any | Nobody: `PathBroken`. No peer is closer than P |
| V | V, Q, with another root | O | Nobody: `PathBroken`. O has the root R |

If P had another peer, W, with the coordinate W, Q, then for V in the last row:

- if W has V in its filter, P has to send it to W, or to another such peer;
- if not, there is still no way. The tree step cannot be used, since P has another root.

What P has to delete when it changes its coordinate from P, R to P, O, R:

| Entry | |
| ----- | - |
| X, T, P, R | Has to go: from P on, it differs from the new coordinate |
| X, T, P, O, R | Stays, unless P chooses to delete it |
| U, O, R | Has to stay |
| V, Q | Stays, unless P chooses to delete it |
