---
FRC: "1403"
Title: Mesh Lookup Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

To send something to a distant node, a FIPS node has to know where in the tree that node is. If it does not
know, it asks the mesh. The question travels from neighbor to neighbor toward the node it is about, and that
node answers with its place in the tree and a signature that shows the answer is its own. This document
specifies the two messages, and what the nodes that ask, pass on and answer have to do.

## 1. Overview

In the spanning tree, every node but one, the *root*, has one of its neighbors as its parent (FRC-1401). The
*coordinate* of a node tells its place there: the list of node addresses from the node itself up to the
root. A *node address* is 16 bytes computed from a node's public key (FRC-1101). Forwarding needs the
coordinate of the destination to choose the next step (FRC-1404). A node remembers those of the nodes it has
dealt with, but at first it knows only a node address. A *lookup* turns the address into a coordinate.

There is no directory to ask. The mesh itself has the answer, since each node knows its own place, and since
each node has a *filter* from every neighbor, a short summary of who may be reached through it (FRC-1402).

### 1.1 How it goes

Three roles take part. The *origin* wants to know where a node is. The *target* is that node. The *transit
nodes* are those in between. Here S looks for O:

```text
             R                S asks P, since P's filter has O.
           /   \              P asks R, for the same reason.
          P     O             R asks O.
        /   \                 O answers R, R answers P, P answers S.
       S     T
```

1. The origin sends a `LookupRequest` to those of its neighbors in the tree whose filter contains the
   target.
2. Each of them does the same with its own neighbors, and so the request comes to the target. Every node on
   the way remembers for a short time who it got the request from.
3. The target signs its coordinate and sends it back in a `LookupResponse`, here called the *answer*. The
   answer goes back the way the request came, because each node gives it to the one it got the request from.
4. The origin checks the signature and remembers the coordinate.

A filter can be wrong and say yes to an address it does not have. Then a copy of the request goes one way in
vain, and stops where no filter has the target any more. A filter can also be out of date. If no neighbor in
the tree seems to lead to the target, a node that passes a request on tries its other neighbors. The origin
may do so too.

Nothing is guaranteed. A request or an answer can be lost, and nobody is told. The origin asks again if it
hears nothing.

### 1.2 Why the answer can be trusted

The answer passes through nodes that the origin does not know, and any of them could change it. So the
target signs it with its node key. The origin checks the signature with the public key it has for the
target.

The answer does not contain that key, and it cannot be computed from the node address. So a node can only
look up a node whose public key it already has. A lookup says where a node is, and not who it is. How a node
gets the public keys of others is outside this document. Someone who has typed in an npub has one, for
example (FRC-1101).

### 1.3 Terms

*Link*, *link MTU*, *peer* and *frame* are as in FRC-1201. A *neighbor* is a peer. *Coordinate* and *tree
peer*, which is a parent or a child, are as in FRC-1401. The *stored filter* of a peer, and what it means
that an address is in it, are as in FRC-1402. A peer *has the target* here if the target is in its stored
filter.

A lookup can take several *attempts*. Each is a request of its own, with a new number, the *request ID*.

All times are measured on a clock that only runs forward at a steady rate, as in FRC-1201. Requirement
words, data types and notation are as in FRC-0002.

## 2. The messages

Both are messages of the FIPS Mesh Protocol (FMP, FRC-1201), which encrypts everything on a link. They go
from one peer to the next, and each node that passes one on puts it into a new frame. The offsets count from
the type.

### 2.1 LookupRequest

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x30  |                       :
      +-------+    request_id (8)     :
      :       +-------+-------+-------+
   8  :       |                       :
      +-------+      target (16)      :
      :       +-------+-------+-------+
  24  :       |                       :
      +-------+      origin (16)      :
      :       +-------+-------+-------+
  40  :       |  ttl  |    min_mtu    |
      +-------+-------+---------------+
  44  |     count     |               :
      +---------------+               :
      :      origin_coords (16 each)  :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x30` |
| `request_id` | 1 | `u64le` | A random number for this attempt (Section 3.1) |
| `target` | 9 | `bytes[16]` | The node address that is looked up |
| `origin` | 25 | `bytes[16]` | The node address of the origin |
| `ttl` | 41 | `u8` | How many more times the request may be passed on |
| `min_mtu` | 42 | `u16le` | `0` |
| `count` | 44 | `u16le` | The number of addresses that follow, at least 1 |
| `origin_coords` | 46 | `bytes[16 * count]` | The coordinate of the origin |

`count` and `origin_coords` together are a coordinate in the short form of FRC-1401.

**Three fields have no use in version 1**: `origin`, `min_mtu` and `origin_coords`. The origin MUST fill
them in as the table says. A receiver MUST NOT act on what they say, apart from the check of the length
below. `origin` is not signed, and anybody can write any address there.

A receiver MUST discard a request, without an answer, if `count` is 0 or if it is shorter than
`46 + 16 * count` bytes. Bytes after that are ignored, and are not passed on.

### 2.2 LookupResponse

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x31  |                       :
      +-------+    request_id (8)     :
      :       +-------+-------+-------+
   8  :       |                       :
      +-------+      target (16)      :
      :       +-------+-------+-------+
  24  :       |    path_mtu   | count :
      +-------+---------------+-------+
  28  : count |                       :
      +-------+                       :
      :      target_coords (16 each)  :
      +-------------------------------+
      :        signature (64)         :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x31` |
| `request_id` | 1 | `u64le` | As in the request |
| `target` | 9 | `bytes[16]` | As in the request, the node address of the target |
| `path_mtu` | 25 | `u16le` | The path MTU of the way back so far (Section 6) |
| `count` | 27 | `u16le` | The number of addresses that follow, at least 1 |
| `target_coords` | 29 | `bytes[16 * count]` | The coordinate of the target |
| `signature` | 29 + 16 * `count` | `bytes[64]` | Section 2.3 |

A receiver MUST discard an answer, without a reply, if `count` is 0 or if it is shorter than
`93 + 16 * count` bytes. Bytes after that are ignored, and are not passed on.

### 2.3 The signature

The target signs these bytes:

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `request_id` | 0 | `u64le` | As in the message |
| `target` | 8 | `bytes[16]` | As in the message |
| `count` | 24 | `u16le` | As in the message |
| `target_coords` | 26 | `bytes[16 * count]` | As in the message |

The signature is a BIP340 signature over the SHA-256 of these bytes, made with the node key as FRC-1101
specifies.

- The request ID ties the answer to one attempt. An old answer that somebody has recorded is of no use for
  another lookup, since the origin chooses a new random number each time.
- `path_mtu` is not signed, because every node on the way back may have to change it.
- The length, `26 + 16 * count`, and the target's own address at offset 8 keep such a signature from being
  taken for any other that the node key makes (FRC-1101).

### 2.4 When a link cannot carry it

FMP does not split messages. It adds 36 bytes to each, and the frame has to fit the link MTU (FRC-1301):

| Link MTU | Longest coordinate in a request | In an answer |
| -------- | ------------------------------- | ------------ |
| 256, the smallest allowed | 10 addresses | 7 |
| 1,071 | 61 | 58 |
| 1,280 | 74 | 71 |

A message that is too long for a link is not sent there, and nobody is told. To the origin it looks as if it
had been lost. No other peer is tried instead. So one narrow link on the way that the filters show can be
enough, and then the target is not found however often the origin asks. Where a node can send less than
1,071 bytes to a peer, the peer gets no filter from it (FRC-1402), and so sends it no requests. The node can
still ask the peer, if the other direction is wider.

## 3. Asking

### 3.1 Sending a request

A node starts a lookup when it needs the coordinate of a node and has none, or when it or another node finds
no way there (FRC-1404, FRC-1501). It should not start one for a node whose public key it does not have,
since it could not check the answer.

For each attempt, the origin:

1. MUST choose a new `request_id` at random, so that nobody can guess it;
2. sets `target`, its own node address as `origin`, its own coordinate as it is now, and a `ttl`;
3. sends the request to tree peers that have the target. If there are none, it MAY send it to other peers
   that have it. It SHOULD NOT send it to anyone else. A child that the node treats as a peer that is not a
   tree peer (FRC-1402, Section 5.3) counts among the other peers here.

It should send to all of these peers. If it sends only to some, it should take others the next time, since a
filter can be wrong. Those that do not have the target are not asked, because a filter does not miss an
address that was put in, and every copy makes work for more nodes.

If there is nobody to send the first attempt to, the lookup has failed at once. If that happens with a later
one, it is left out, and the origin goes on waiting, since an earlier one may still be answered.

**The `ttl`** is the origin's choice. A request with a `ttl` of `t` gets no further than `t + 1` hops. It
has to be large enough for the mesh, and need not be tight, since the filters already keep the request from
going everywhere. The `ttl` is there to stop what goes in circles. 64 is common.

**The origin remembers** the request IDs of its latest attempts and what they were for, until the lookup is
over. By these it knows an answer that is for itself (Section 4.4), and its own request, if that comes back
to it. It MUST NOT decide that by the field `origin`.

### 3.2 Asking again

If no valid answer comes, the origin can try again. How often, and how long it waits, is its own choice. An
answer to an earlier attempt is as good as one to the last, as long as the origin still remembers that
request ID.

It should wait clearly longer than 2 s before it asks again. The first node on the way passes on only one
request in 2 s for the same target from the same peer (Section 4.3), and an attempt that comes sooner is
mostly in vain. Exactly 2 s is not enough, because the second request may be faster on its way than the
first. Four attempts are common, with a wait of 3 s after each of the first three and 6 s after the last. A
second lookup for a target while one is running is like an attempt that comes too soon. Whoever needs the
coordinate can wait for the first.

If many nodes look for the same target at once, only one request every 2 s gets on where their ways meet.
More attempts, and waits with a random part, help then.

When the last wait is over, the lookup has failed. What happens then with the data that waited for it is the
node's own choice (FRC-1501, FRC-1701).

### 3.3 Checking the answer

When an answer to one of its attempts arrives, the origin:

1. finds the public key it has for `target`. It MUST compare all 16 bytes of the node address, since with
   fewer it is easier to pass off one node as another (FRC-1101);
2. checks the signature with this key, over the values in the answer itself (Section 2.3).

If it has no such key, or the signature is not valid, it MUST NOT use anything from the answer. It discards
it and goes on waiting, because the real one may still come.

If the signature is valid, the lookup is over. The coordinate goes to where forwarding looks for it
(FRC-1404), and those who waited for it are told (FRC-1501). Answers to the other attempts are then no
longer wanted.

**What the signature does not show** is that the coordinate is true. The target may be mistaken, or lie. The
origin does not check the coordinate any further, neither whether the first address is that of the target
nor whether the last is its own root. Only the target can sign, and by a false coordinate it only leads its
own traffic astray.

## 4. Passing on

### 4.1 What a node remembers

For each new request that reaches it, a node records:

- the request ID and the target;
- the peer it came from, which is the way back for the answer;
- the peers it was passed on to, if any;
- which answers have been passed back for it (Section 4.4).

It MUST keep a record for at least 10 s after the request arrived, so that the answer finds its way and the
same request is not passed on twice. After that it can remove it at any time. The records need not survive a
restart. If they are lost, some origin has to ask again.

**When there is no room.** A node may limit how many records it has, in all and for each peer. Only when
such a limit is reached MAY it remove one before its 10 s are over. It SHOULD do that to make room for a new
request rather than refuse the new one. Otherwise a peer that sends requests without end could keep the node
from hearing any others, even those for itself. And it SHOULD take the old record from a peer that has many,
so that the one who sends too much pays for it, and not the others. If the answer for a removed record still
comes, it is lost. If the request comes again, it is treated as new.

**When peers come and go.** FMP reports it (FRC-1201), but nothing has to be done here. An answer for a peer
that is gone is lost, and the record goes when its time is over.

### 4.2 When a request arrives

A node goes through these steps. To *discard* means that nothing is sent.

1. If the message does not have the form of Section 2.1, it MUST discard it.
2. If it has a record with this request ID, it MUST discard the request if the target is the same, and
   SHOULD discard it if not.
3. If it is one of its own requests, for the same target, that has come back (Section 3.1), it MAY discard
   it. If it does not, it treats it like any other.
4. Otherwise it records the request (Section 4.1).
5. If `target` is its own node address, in all 16 bytes, it answers (Section 5), whatever the `ttl` is, and
   does not pass the request on.
6. If `ttl` is 0, it MUST discard the request.
7. It determines the peers to which the request can go:
   - the tree peers that have the target;
   - if there is no such tree peer, the other peers that have it;
   - in both cases without the peer the request came from.

   A child that the node treats as a peer that is not a tree peer (FRC-1402, Section 5.3) counts among the
   other peers here.

   If nobody is left, it discards the request.
8. If it has passed on another request for this target from this peer in the last 2 s, it SHOULD discard
   this one (Section 4.3).
9. It lowers `ttl` by 1, SHOULD send the request to all peers of step 7, and SHOULD NOT send it to anyone
   else. Everything but the `ttl` MUST stay as it is.

A request that is discarded in steps 6 to 8 has been recorded all the same.

**Tree peers first.** The tree has only one way to each node. While the filters are right, a request that
stays in the tree goes straight to its target. The other peers are a way out where no tree peer has the
target, for example because a filter is out of date. They do not help against a filter that has it wrongly.
If a node fails, lookups through it fail until its neighbors have dropped it.

If the only tree peer that has the target is the one that sent the request, the tree leads back to where it
came from, and the node discards it. It does not turn to the others. Their filters contain nearly the whole
mesh, so nearly all of them would get it.

**The target may be a peer.** Then nothing is different. The filter that a node sends always contains the
node itself (FRC-1402), so it gets the request like any other.

### 4.3 Not too often

Someone who asks for the same target again and again, each time with a new request ID, would cause work at
every node on the way. So a node SHOULD NOT pass on two requests for the same target from the same peer
within 2 s.

The other side of this is that an honest request can be refused, because it is a second attempt, or because
two origins want the same target and their requests come through the same peer. So a node MUST NOT refuse a
request for this reason unless it has passed one on, for this target and from this peer, less than 2 s
before. In particular:

- A request that was refused does not start the 2 s again.
- A request for which there was nobody to send it to does not count.
- One that the node has tried to send to at least one peer counts, even if that failed. The node cannot tell
  in general whether a request has arrived.
- What counts is the peer that the request came from, and not the field `origin` (Section 2.1).

A node may limit how much it remembers for this. When it is full, it SHOULD forget an older one, so that the
newest still count.

### 4.4 When an answer arrives

1. If the message does not have the form of Section 2.2, the node MUST discard it.
2. If the request ID is that of one of its own attempts, for this target, the answer is for the node itself
   (Section 3.3). It has to look for this first, and does not pass the answer back, even if it also has a
   record because the request has come back to it.
3. If it has a record with this request ID, it passes the answer back to the peer that the request came
   from. But it SHOULD discard the answer unless all of these are true:
   - `target` is that of the record;
   - the answer comes from a peer to which it passed the request on;
   - it does not remember having passed the same answer back before.
4. If it has no such record either, it MUST discard the answer.

Before it passes an answer back, it adds the next link to `path_mtu` (Section 6). Everything else MUST stay
as it is. It MUST NOT send the answer to any other peer, even if the way back is gone and it knows another
way to the origin. The nodes there have no record of the request, and would discard it.

A transit node does not check the signature, since it usually does not have the target's public key. It can
only see that the answer is for the right target and comes from a peer that was asked. And it passes each
answer back once, so that none goes in circles or is used to keep the origin busy. A false answer can still
get through. Therefore:

- **It does not stop after the first answer.** The false one may be first, and the real one would be lost.
  How many answers a node remembers is its own choice. When there are more, it SHOULD forget the oldest, and
  still pass on a new one.
- **Two answers are the same** only if their signatures are. To save room, a node may compare a hash of the
  signature, or a part of it. With 8 bytes, two different ones look alike by chance once in 2^64. To make a
  false answer look like the real one, somebody has to see the real one first. Only the nodes on its way
  back do in time, and they could just as well drop it.

## 5. Answering

When a request for the node itself has been recorded (Section 4.2), the target:

1. takes its coordinate as it is now, and signs it together with the request ID and its node address
   (Section 2.3). It MUST NOT sign for a `target` that is not its own node address;
2. puts the first value into `path_mtu` (Section 6);
3. sends the answer to the peer the request came from, and to nobody else.

The same request can reach the target by several ways. It answers the first one only, since it then has a
record of it. Each new attempt of the origin gets an answer of its own.

**Not without limit.** Each answer costs a signature, and others decide when. A target MAY leave requests
unanswered if a peer sends too many. How it decides that is its own choice.

## 6. The path MTU

The answer also brings back the size of the narrowest link that it has crossed, counted as in FRC-1201. Its
way is the one from the target to the origin:

- The target MUST start with `0xFFFF`, which means "not known yet".
- Each node that sends the answer over a link, the target included, MUST first take the smaller of the value
  so far and the link MTU of that link. If it has found out that the link carries less, it may take that
  smaller size. If it does not know the link MTU, it leaves the value as it is.
- The origin adds nothing when it receives the answer.

The origin can use the value as a first guess of how large its frames to the target can be. It is no more
than that. Traffic to the target may take another way, a link can carry less in one direction than in the
other, and the value is not signed, so any node on the way may have changed it. The messages of a session
later bring the right one (FRC-1501).

## 7. Conformance

Every FIPS version 1 implementation has to conform to this document, in all three roles. Much is left to it:
when it starts a lookup, how often it asks again and how long it waits, the `ttl`, how much it remembers
beyond what Section 4.1 demands, and whether it limits its answers.

## 8. Security considerations

**What the signature gives.** Nobody but the target can make an answer that the origin accepts, and an old
answer is of no use for a later lookup. The signature is as good as the public key the origin has for the
target.

**What it does not cover.** A node on the way can change `path_mtu`, and everything in a request. Most of
that has no effect, since the fields are not used. A changed `ttl` lets the request die early or go further.
A changed request ID makes another request of it. For a changed target, see below.

**A node on the way can stop a lookup.** It can drop the request or the answer. It can also do more. The
first copy of a request that reaches a node decides where the answer goes, and later ones are discarded. So
a node that gets a request can quickly send it to its other peers, ahead of the real one. The answer then
comes back through it, and it can drop it. Or it sends the same request ID with another target, and all it
reaches first discard the real request. A new attempt has a new request ID, but the same can be done again.
This is known as a *rushing attack* [RUSHING]. In version 1 nothing prevents it.

**One node can block lookups for a target.** Say it asks its peer P for the target every 2 s, and P passes
each request on to Q. Q sees only that they come from P, whoever asked. So it has nearly always passed one
on less than 2 s ago, and refuses the requests of all others for this target that come through P. Asking
again does not help them. This is the price of the limit, without which one node could cause any amount of
work. Honest nodes that want the same target at the same moment get in each other's way too (Section 3.2).

**A flood of requests** for many targets costs the sender its own records at the first node (Section 4.1).
Further on, all requests come from the same peer, and the records of others can be removed before their
answers come. Room for many records helps.

**Work for the origin.** Every node that has seen the request can send false answers to it, and each costs
the origin the check of a signature, until the lookup is over. The origin may limit that.

**Work for the target** is limited only by the target itself (Section 5). If it counts for each peer how
many answers it has signed, a peer should not be able to start again from zero by setting up the link anew.

**Common mistakes:**

- Recognizing one's own request by the field `origin`.
- Looking for a record first when an answer arrives, and passing back an answer that was for the node
  itself.
- Finding the public key of the target by fewer than all 16 bytes of its address.
- Checking the signature over what was asked, and not over what is in the answer.
- Including `path_mtu` in the signed bytes.
- Refusing new requests when there is no more room for records.
- Taking the path MTU in an answer for that of the way to the target.

## 9. Privacy considerations

**A request can be read by every node it reaches**, and those are more than the nodes on the way to the
target. Each learns who is looking for whom, and where in the tree the origin is. Someone who knows the
public keys of the two recognizes them by their node addresses. Two attempts have different request IDs, but
the origin and the target show that they belong together.

**An answer can be read by every node on the way back.** They learn where the target is, and have its
signature as evidence. The path MTU can hint at the kind of link behind them.

**Someone who listens on a link** cannot read either message. Their length depends only on the depth of the
origin or the target in the tree, and may show that it is a lookup.

## 10. Registries

This document creates no registry. The types `0x30` and `0x31` are in the registry of FMP message types
(FRC-1201), and the signature is in that of the uses of the node key (FRC-1101).

## 11. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1101, "Identity and Addressing Version 1", for node addresses and signatures.
- FRC-1201, "FIPS Mesh Protocol Version 1".
- FRC-1401, "Spanning Tree Protocol Version 1", for coordinates and tree peers.
- FRC-1402, "Bloom Filter Reachability Version 1", for the filters.

For context:

- FRC-1301, "Transports Version 1", for the link MTU.
- FRC-1404, "Mesh Forwarding Version 1".
- FRC-1501, "FIPS Session Protocol Version 1".
- FRC-1701, "IPv6 over FIPS Version 1".
- [BIP340] "Schnorr Signatures for secp256k1", Bitcoin Improvement Proposal 340.
- [RUSHING] Hu, Y.-C., Perrig, A. and D. Johnson, "Rushing Attacks and Defense in Wireless Ad Hoc Network
  Routing Protocols", ACM Workshop on Wireless Security, 2003.

## Appendix A. Test vectors

### A.1 Nodes and values

The letters are not those of Section 1.1. The keys of the target and the origin are those of the first two
test vectors of BIP340.

| Quantity | Value |
| -------- | ----- |
| Secret key of the target | `0000000000000000000000000000000000000000000000000000000000000003` |
| Its public key | `f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` |
| Its node address, T | `7c79f3071e28344e8153bf6c73c294eb` |
| Secret key of the origin | `b7e151628aed2a6abf7158809cf4f3c762e7160f38b4da56a784d9045190cfef` |
| Its public key | `dff1d77f2a671c5f36183726db2341be58feae1da2deced843240f7b502ba659` |
| Its node address, O | `4fbdbf30768ac87343fc0ebf5a5ed37c` |
| The target's parent, P | `22222222222222222222222222222222` |
| The root, R | `33333333333333333333333333333333` |
| `request_id` | `0x0102030405060708` |

The coordinate of the origin is O, R, and that of the target is T, P, R. The addresses of P and R are made
up, and do not obey the rule that the root is the smallest node.

### A.2 The request

The `ttl` is 64. The request is 78 bytes long:

`3008070605040302017c79f3071e28344e8153bf6c73c294eb4fbdbf30768ac87343fc0ebf5a5ed37c40000002004fbdbf30768ac87343fc0ebf5a5ed37c33333333333333333333333333333333`

A transit node passes it on with a `ttl` of 63. Byte 41 is then `3f`, and everything else is the same.

### A.3 The signature

It is made with 32 zero bytes as the random input that BIP340 allows, so that it can be reproduced. Any
valid signature is as good.

| Quantity | Value |
| -------- | ----- |
| The signed bytes, 74 of them | `08070605040302017c79f3071e28344e8153bf6c73c294eb03007c79f3071e28344e8153bf6c73c294eb2222222222222222222222222222222233333333333333333333333333333333` |
| Their SHA-256 | `3e9d0e6b4a1131b03b6ef3725a46022608211aa2857f411b9cd5254a920c929e` |
| Signature | `835ab83d679b8143e106c698e6a7cf66228141075bdfd9df877d246959d91621cc0dbdb8552039a00cb6f84639ee14263c4ffde03d3d558211c13a64b8d252d0` |

### A.4 The answer

The target sends the answer over a link with a link MTU of 1280. It is 141 bytes long:

`3108070605040302017c79f3071e28344e8153bf6c73c294eb000503007c79f3071e28344e8153bf6c73c294eb2222222222222222222222222222222233333333333333333333333333333333835ab83d679b8143e106c698e6a7cf66228141075bdfd9df877d246959d91621cc0dbdb8552039a00cb6f84639ee14263c4ffde03d3d558211c13a64b8d252d0`

Bytes 25 and 26 hold `path_mtu`, here `0005`. Only they change on the way, and the signature stays valid:

| Next link | Bytes 25 and 26 |
| --------- | --------------- |
| Link MTU 1500 | `0005`, as before |
| Link MTU 1200 | `b004` |

### A.5 Messages that are discarded

- The request of A.2 without its last byte, or with a `count` of 0.
- The answer of A.4 without its last byte, or with a `count` of 0.

The request of A.2 with `aabbccdd` added at the end is accepted, and is passed on without these four bytes.
