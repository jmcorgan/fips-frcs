---
FRC: "1203"
Title: FIPS Multipath Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

Two neighboring FIPS nodes can often reach each other in more than one way: over a cable and over Wi-Fi, or
over the local network and the Internet. This document specifies how they use all of these for a single
link. They test each way with small messages, send over the best one, and change to another when it fails or
when a better one appears. The link stays up and keeps its keys, so nothing above it notices. A node does
not have to offer this, but if it does, it does it as described here.

## 1. Overview

A link of the FIPS Mesh Protocol (FMP, FRC-1201) belongs to one transport, such as UDP or Ethernet, and one
address on each side. When someone pulls the cable, the link is lost, even if Wi-Fi would still work: both
nodes wait until they have heard nothing for long enough, one of them dials again, and only then does
traffic go on. That can take half a minute.

With this extension a link can have several *paths*. A path is one way to the other node: a transport of
this node and an address of the other. All paths of a link carry the same encrypted frames under the same
keys, and the frames are numbered in one sequence. So a frame can go over any of them, and the receiver
decrypts it all the same.

```text
     node A                                              node B
  +-----------+         path 1: UDP over a cable      +-----------+
  |           |=======================================|           |
  |           |         path 2: UDP over Wi-Fi        |           |
  | one link  |=======================================| one link  |
  |           |         path 3: TCP over the Internet |           |
  |           |=======================================|           |
  +-----------+                                       +-----------+
```

**One path is in use at a time.** Each node chooses for itself over which path it sends, its *active path*.
The two can choose differently. The others stand by: the node keeps testing them, so that it knows which it
can change to. It changes without asking or telling the other node, since that one accepts frames on every
path.

**This is optional.** A node without it is a complete FIPS node. But one that has it has to do it as this
document says. It works only between two nodes that both have it. With any other neighbor the link has one
path, as FRC-1201 describes.

Sending over several paths *at the same time*, to add up their speeds, is not part of this document. Section
3.5 says what is set aside for it.

### 1.1 How it goes

There are three messages. A `PathProbe` asks "does this path work?". A `PathAck` answers it. A `PathClose`
says that a path is about to go. They are ordinary FMP messages in encrypted frames.

```text
      node A                                         node B
         | ====== the link, over Wi-Fi ===========>     |
         |                                              |
         | ------ PathProbe, over Wi-Fi ---------->     |   can you do this?
         | <----- PathAck, over Wi-Fi --------------    |   yes
         |                                              |
         | ------ PathProbe, over the cable ------>     |   does this work?
         | <----- PathAck, over the cable ----------    |   it does: A can use it
         | <----- PathProbe, over the cable --------    |   B tests it as well
         | ------ PathAck, over the cable -------->     |   B can use it too
         |                                              |
         | ====== the link, over the cable =======>     |   A has changed over
```

1. Two nodes set up a link in the usual way.
2. If one of them knows another address of the other, it asks on the link whether the other has this
   extension.
3. If it does, the node sends a probe to that address. An answer shows that the path works in both
   directions.
4. From then on it sends probes over every path from time to time. If several in a row go unanswered, the
   path counts as failed.
5. If that was the active path, the node changes at once to another that works. With common values that
   takes about a second.

### 1.2 Terms

| Term | Meaning |
| ---- | ------- |
| Path | One transport of this node and one address of the peer on it |
| Original path | The path on which the link was set up, or to which FRC-1201 last moved it (Section 9.2) |
| Active path | The path over which this node sends (Section 7) |
| Standby path | Any other path that is Live or Suspect |
| Candidate | A transport and an address at which the peer might be reached, not tested yet. (In FRC-1201 the word means a session) |
| Capable | The peer has this extension, as far as the node knows (Section 4) |
| Proven | The node has had an answer to one of its own probes on this path, at some time on this link. The original path is always proven, since the link was set up over it |
| Live, Suspect, Dead, Probing | The four states of a path (Section 6) |
| Path message | A `PathProbe`, a `PathAck` or a `PathClose` |

*Frame*, *counter*, *session*, *session index*, *peer*, *to dial*, *msg1* and *msg2* (the two messages of a
handshake), *heartbeat*, *rekey*, *redial*, *link MTU*, *stream transport* and *datagram transport* are as
in FRC-1201 and FRC-1301. Requirement words, data types and notation are as in FRC-0002. All times are
elapsed time, as in FRC-1201.

## 2. What is shared and what is not

What FRC-1201 has for a link still exists only once: the keys, the session indices, the counter that goes up
with each frame, the check for replayed frames, and the rekey. A frame that has arrived over one path is a
replay if it comes again over another.

For each path, each node keeps:

- its transport and the peer's current address on it;
- two *path identifiers*, one that it has chosen and one that the peer has chosen. By them a path is known
  again when an address has changed;
- its state, its last probes, and how long their answers took;
- how many frames and bytes have arrived on it;
- how many frames in a row on it could not be decrypted.

The two nodes need not have the same number of transports. A node can run one UDP transport on its cable and
another on its Wi-Fi (FRC-1301). To a neighbor with one UDP transport and one address it then has two paths.
The neighbor has two as well: both on its one transport, to the two addresses of the node.

## 3. Messages

The three messages are messages of FMP. Each is the whole content of one frame of the link, under the
current session. Offsets are counted from the message type. All numbers are little-endian.

### 3.1 PathProbe

It asks whether a path works, and MUST be sent on the path it is about.

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | type  |       probe_id        |
      +-------+-------+-------+-------+
   4  |(cont.)| flags |    path_id    |
      +-------+-------+-------+-------+
   8  |    (cont.)    | caps  |       |
      +-------+-------+-------+       +
      :  extension, then padding      :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x52` |
| `probe_id` | 1 | `u32le` | Which probe on this path it is |
| `flags` | 5 | `u8` | Flags (Section 3.4) |
| `path_id` | 6 | `u32le` | The sender's own identifier for the path. Never 0 |
| `caps` | 10 | `u8` | Zero (Section 3.5) |
| `extension` | 11 | | Only if the flag `EXT` is set (Section 3.6) |
| `padding` | | | Zeros |

A `PathProbe` MUST be at least 27 bytes long, padding included. This is the length of the shortest
`PathAck`, so an answer never has to be longer than the question. A node MUST NOT answer a shorter one, and
MUST ignore it, except that one of 11 bytes or more shows that the peer is capable (Section 4).

- **`path_id`** MUST be chosen at random, and MUST differ from those of the node's other paths to the same
  peer. It stays the same as long as the node has the path. A node MUST discard a `PathProbe` or `PathAck`
  with a `path_id` of 0.
- **`probe_id`** MUST start at a random value on each path, and go up by one with each probe on that path.
  After the highest value comes 0.

### 3.2 PathAck

It answers one `PathProbe`, and goes back the way the probe came (Section 5.3).

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | type  |       probe_id        |
      +-------+-------+-------+-------+
   4  |(cont.)| flags |    path_id    |
      +-------+-------+-------+-------+
   8  |    (cont.)    | echo_path_id  |
      +-------+-------+-------+-------+
  12  |    (cont.)    | caps  |  rx_  |
      +-------+-------+-------+-------+
  16  |    time_us (cont.)    |  rx_  |
      +-------+-------+-------+-------+
  20  |    frames (cont.)     |  rx_  |
      +-------+-------+-------+-------+
  24  |    bytes (cont.)      |       |
      +-------+-------+-------+       +
      :  extension, then padding      :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x53` |
| `probe_id` | 1 | `u32le` | Copied from the probe |
| `flags` | 5 | `u8` | Flags (Section 3.4), for how the node that answers uses this path |
| `path_id` | 6 | `u32le` | The answering node's own identifier for the path. Never 0 |
| `echo_path_id` | 10 | `u32le` | The `path_id` of the probe |
| `caps` | 14 | `u8` | Zero (Section 3.5) |
| `rx_time_us` | 15 | `u32le` | When the probe arrived, in microseconds, on a clock of the answering node that only runs forward |
| `rx_frames` | 19 | `u32le` | How many frames of the link have arrived on this path, this probe included |
| `rx_bytes` | 23 | `u32le` | How many bytes these frames had together |
| `extension` | 27 | | Only if the flag `EXT` is set (Section 3.6) |
| `padding` | | | Zeros |

- **Its length.** A `PathAck` MUST NOT be longer than the probe it answers, and its frame MUST NOT be larger
  than the link MTU of the transport it goes out on. The node MUST pad it to the largest length that both
  allow. A long probe thus gets a long answer, and shows that long frames get through both ways.
- **The three measurements.** A node MUST fill them in, although nothing in this document depends on them.
  With them the other node can see how much of what it sends over a path arrives, and which of two paths
  takes longer. The time may be taken a little later than the arrival, when the node gets to read the probe.
  `rx_time_us` MUST come from the same clock for all paths to a peer. The counts are of frames that were
  decrypted and were no replays, under any session of the link, and a frame counts with its whole length,
  from the first byte of its header to the last of its tag. They go on through a rekey. All three start
  anywhere and wrap around, so only the difference between two answers on the same path means something, or,
  for the time, on two paths.

### 3.3 PathClose

It says that a path is about to go, or has just gone. Section 8 says when it is sent.

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x54` |
| `path_id` | 1 | `u32le` | The identifier that the **receiver** has chosen for the path |
| `reason` | 5 | `u8` | Why, from the table below |
| `flags` | 6 | `u8` | Zero. Ignored by the receiver |

| Reason | Name | Meaning |
| ------ | ---- | ------- |
| 0 | Unspecified | |
| 1 | Gone | The sender's end of the path no longer exists: its transport, its network interface or just this connection |
| 2 | Carrier lost | The cable is out, or the radio has lost its network |
| 3 | Operator | Whoever runs the node, or its configuration, wants it so |

The receiver does the same for all reasons, and MUST treat one it does not know as 0.

### 3.4 Flags

The flags of a `PathProbe` and a `PathAck` are:

| Flag | Name | Meaning |
| ---- | ---- | ------- |
| `0x01` | `ACTIVE` | This is the sender's active path |
| `0x02` | `EXT` | An extension follows the fixed part (Section 3.6) |

A node MUST set `ACTIVE` in what it sends on its active path, and MUST clear it on all others. It is
information for the other node, which can use it, for example, to test that path more often. The receiver
MUST NOT take it as proof of anything, and MUST NOT rely on only one path having it, since in the experiment
of Section 3.5 several do.

### 3.5 What is set aside

`caps` is for things that a node can offer on top of this document. There are none yet, so a node that
follows only this document MUST send it as zero. The bit `0x01` is kept for an experiment with sending over
several paths at the same time. It takes effect only if both nodes set it. A node that leaves it zero never
gets such traffic, but could receive it, since it accepts frames on every path.

### 3.6 Extensions

A later document can add fields to a `PathProbe` or `PathAck`. They are in one block after the fixed part:

```text
+----------------+--------------------------------+
| ext_len u16le  |  entries (ext_len bytes)       |
+----------------+--------------------------------+

each entry:
+----------------+----------------+---------------+
| tlv_type u16le | tlv_len u16le  | tlv_len bytes |
+----------------+----------------+---------------+
```

The highest bit of `tlv_type`, `0x8000`, tells a receiver that does not know the type to discard the whole
message. The other 15 bits are the type. There are no types yet, so a node that follows only this document
MUST NOT set `EXT`. But it has to cope with it:

- It MUST discard the message without an answer if the block does not fit in the message, if an entry does
  not fit in the block, or if there is an entry with the bit `0x8000` whose type it does not know.
- It MUST skip an entry without that bit if it does not know the type.

If an answer with an extension would be longer than Section 3.2 allows, the extension is left out.

### 3.7 Reading a message

A node MUST NOT act on a path message before its frame has been decrypted and found not to be a replay. It
then MUST discard one that is shorter than its fixed part: 11 bytes for a `PathProbe`, 27 for a `PathAck`, 7
for a `PathClose`. It MUST ignore the content of the padding, flags and `caps` bits it does not know, and
anything after the 7 bytes of a `PathClose`.

## 4. Does the peer have this extension?

The handshake of version 1 has no room to say so. So a node asks: it sends a `PathProbe` on the original
path. A peer with the extension answers. A peer without it decrypts the frame, does not know the message
type, and ignores it (FRC-1201).

- **When.** A node MUST NOT ask while it has no candidate for this peer that it is allowed to use (Section
  5.1). Without one there is nothing to gain.
- **How.** The probe MUST be exactly 27 bytes long, and goes over the original path.
- **How often.** At first a node MUST NOT send more than three. If none is answered, it MUST treat the peer
  as not capable. It MAY ask again from time to time, as long as it has a candidate: at the earliest 30 s
  after the last of the three, then after twice as long each time, up to 600 s, and from then on no more
  often than that. The first three may have been lost, or the peer may have been out of range.

A peer without the extension thus gets at most twelve small extra frames on a link in the first hour, and
six an hour after that.

**A peer is capable** from the moment a path message from it arrives, whether the node asked or not, and
even if the answer comes late. One that the node has to discard by Section 3 does not count. It stays
capable until the link ends or starts again as in Section 9.2. A new link to the same peer starts with
nothing known.

As long as the peer is not capable, a node MUST NOT send it any path message but these questions, and MUST
NOT send any frame of the link on another transport than that of the original path. Some nodes in use today
would not even try to decrypt such a frame.

**Switched off.** If a node has the extension but its configuration switches it off, it MUST NOT send path
messages and MUST discard those it gets. To the peer it is a node without the extension. It still finds a
rekey by its msg2 as in Section 9.3, and treats frames that cannot be decrypted as in Section 9.4.

## 5. Adding a path

### 5.1 Which paths are allowed

A node learns possible addresses of a peer in many ways: from its configuration, from local discovery
(FRC-1301), from Nostr (FRC-1601), or because a frame of the peer came from there. Each is only a candidate.
Many of these sources can be forged, so nothing is sent there but probes until one has been answered. The
link itself is never changed by them.

- **Anonymity.** Tor and Nym hide where a node is. If a link over Tor got a second path over UDP, the peer
  would learn the address that Tor was there to hide. So all paths of a link MUST belong to one of these
  groups: Tor, Nym, or all other transports. The original path decides which. This holds for paths that the
  node tests and for those the peer tests. If a later document adds a transport and says that it hides where
  a node is, that transport is a group of its own. Any other new one belongs to the last group.
- **A transport the node would not dial on.** A node MUST NOT test a candidate on a transport on which it
  would not dial this peer. One setting does not count here: that nodes *newly found* on a transport are not
  dialed. The peer is already known, and a probe is not a dial.
- **A transport on which the node would refuse the peer.** A node MUST NOT let a probe from the peer create
  a path on a transport on which it would refuse a msg1 from it.
- **Bluetooth.** A node MUST NOT have more than one path to a peer on one Bluetooth transport. Two channels
  between the same devices are not two ways (FRC-1301).

A node may set itself more limits, for example only local addresses. These rules are about adding paths. The
original path is allowed whatever they say.

### 5.2 Testing one

If the peer is capable, the node can send a `PathProbe` to the candidate, on its transport, with a new
`path_id`. On a stream transport it opens a connection first. A handshake is not needed.

An answer proves the path in both directions. The node finds the probe it belongs to by the pair of
`echo_path_id` and `probe_id`, and not by the way the answer came. It then:

- takes the path as Live;
- notes how long the answer took;
- notes the `path_id` in it as the peer's identifier for this path.

It MUST NOT take the peer's identifier from an answer to which it has no such probe.

Whether a node makes these probes longer than 27 bytes is its own choice. A path can carry small frames and
lose large ones, and a long probe would show that. But the other side may have a smaller link MTU. The long
probe may then be lost, although the path is good. So a node that gets no answer to long probes should try
short ones.

### 5.3 Answering

When a `PathProbe` arrives, the node MUST find out which path it is about, in this order:

1. **The path on this transport for which the peer uses this `path_id`.** If the probe comes from a new
   address, the peer has moved, and the path moves there. If another of the node's paths on this transport
   has that address, or the link has only its original path (Section 9.4), the path stays where it is, but
   the probe is still about it. If Section 5.1 does not allow the path at the new address, which cannot
   happen to the original path, the probe is about no path.
2. **The path on this transport to the address the probe came from.** The node notes the `path_id` as the
   peer's.
3. **A new path**, on this transport and to this address, if Section 5.1 allows it and there is room
   (Section 5.4).

It then MUST answer on the transport the probe came in on, and to the address it came from. If no path was
found or made, or Section 3 forbids an answer, it MUST NOT answer.

The peer has now shown that *its* probes get through, but not that this node's do. So the node MUST test a
new path itself, and MUST NOT send anything on it but path messages until one of its own probes has been
answered. So whoever catches the probe for a new path and sends it on from elsewhere gets an answer to it,
but no traffic.

If a node has two addresses of the peer, and to the peer both probes seem to come from the same place, the
peer has only one path where the node has two. It answers both with the same identifier. If the node closes
one of the two, the peer's path is Dead, and the next probe on the other brings it back.

### 5.4 How many

A node chooses how many paths it has to one peer, and how many of them on one transport. The reference
implementation allows eight and four. The node MUST NOT have two paths to a peer with the same transport and
address.

If there is no room for a new path, the node MUST give up one that is Dead, so that old addresses do not
keep out the one at which the peer is now. It chooses which, but MUST NOT give up its active path, nor,
while no path is Live, the only Dead path that is proven. Only if there is none to give up, there is no new
path.

## 6. Watching a path

### 6.1 States

Every path of a link is in one of four states. Each node decides them for itself, from the answers to its
*own* probes. The original path starts as Live and any other as Probing.

| State | Meaning |
| ----- | ------- |
| Probing | Being tested. Until it is proven, nothing goes over it but path messages |
| Live | It works |
| Suspect | It worked until just now, but answers are missing |
| Dead | It does not work, and is used only if there is nothing better (Section 7.2). The node keeps it for a while, in case it comes back |

```text
   candidate, or a probe of the peer
               |
               v           answer            no answers, loss reported
          +---------+ ----------------> +------+ ------------> +---------+
          | Probing |                   | Live |               | Suspect |
          +---------+                   +------+ <------------ +---------+
            |     ^                      |    ^     answer         |
            |     | found again,         |    |                    |
 no answers |     | probe of the peer    |    | answer, if         | no answers,
            v     |   PathClose, garbage v    | proven             v PathClose, garbage
          +--------------------------------------------------------------+
          |                             Dead                             |
          +--------------------------------------------------------------+
                                         |
                                         v  too long, room needed
                                     forgotten  (from any state if the transport goes)
```

| State | What happens | Then |
| ----- | ------------ | ---- |
| Probing | An answer arrives | Live |
| Probing | The last probe, the eighth at most, was not answered | Dead |
| Live | Several probes in a row are not answered. How many is the node's choice, for example three | Suspect |
| Live | The transport reports that the cable or network is gone, that the address cannot be reached, or that the connection is closed | Suspect |
| Suspect | An answer arrives | Live |
| Suspect | Many probes in a row are not answered. How many is the node's choice, for example ten | Dead |
| Live, Suspect | A `PathClose` for it arrives | Dead |
| Live, Suspect | The node gives it up because many frames in a row on it cannot be decrypted, as Section 9.4 allows | Dead |
| Dead | An answer arrives, and the path is proven | Live |
| Dead | A probe of the peer arrives on it, and Section 5.1 allows the path | Probing |
| Dead | The transport is back, a source or the operator names the address afresh, or local discovery finds the peer on the transport afresh (Section 6.4), and Section 5.1 allows the path | Probing |
| Dead | It has been so for too long, or its room is needed (Sections 5.4 and 6.4) | Forgotten |
| Any | The transport is taken down, or its network interface goes away | Forgotten |

- **On entering Probing** the node MUST send a probe, as soon as Section 6.3 allows it. It MUST NOT send
  more than eight while the path is Probing, whatever the occasion. If the path was Dead before, this count
  starts again, and so do the counts of missing answers.
- **On Live and Suspect paths** the node sends probes as often as it chooses. Every 200 ms is common on its
  own active path and on the peer's, and every second on a standby path.
- **A link with only one path** needs none as long as frames of the peer arrive. But if a capable peer has
  been silent for longer than a heartbeat interval, the node SHOULD send probes: the peer may have more
  paths, and then may learn a new address of this node only from a probe (Section 9.4). Until there is a
  second path, the node MAY ignore a loss that the transport reports, unless the transport was taken down.
- **On a Dead path** that is proven, the node SHOULD go on sending probes, with the gaps of Section 6.3, to
  notice when it works again, if Section 5.1 allows the path. On any other Dead path it MUST NOT send any.
- **If a connection is lost**, the node that opened it can open a new one. If it keeps closing, it should do
  so less and less often, even where Section 7.2 asks for a probe at once. The other should not, since
  nothing listens at the address it has. The first probe on the new connection moves the path.
- **Nothing else changes a state.** In particular, that frames of the peer still arrive does not make a path
  Live. It may be broken in one direction only, and then only the missing answers show it.

### 6.2 When an answer is missing

How long a node waits for an answer is its own choice. The reference implementation waits three times as
long as recent answers took, and at least 400 ms. While `SessionDatagram` messages still arrive on the path,
it waits up to 3 s, because a busy path also delays the answers.

**A late answer** is one that arrives when the node has stopped waiting for it, or when the path has become
Dead since the probe was sent. The node SHOULD note how long it took, if it still remembers the probe, and
wait longer on this path from then on. Otherwise a slow path would never become Live. Apart from this, and
from showing that the peer is capable (Section 4), a late answer MUST NOT have any effect: it could bring
back a path that has just been closed.

**Probes that do not count.** The questions of Section 4 do not count as missing if they are not answered,
and do not start the 60 s of Section 6.3. Neither do probes that a node sends only to find out how long a
frame the path can carry: a path is not broken because it is narrow. The node MAY ignore the answers to
these for everything else.

### 6.3 A path that has stopped answering

The address of a path that no longer answers may by now belong to somebody else, so the node has to slow
down its probes there.

A path *has stopped answering* when it becomes Dead, or, while it is Live or Suspect, when no answer has
come for 60 s, counted from the first probe sent since the last answer. From that moment:

- A node MUST leave at least these gaps before its probes: 1, 1, 2, 4, 8 and 16 s, and then always 30 s. The
  first is counted from that moment, and each other from the probe before. Waiting longer than required
  skips none of them.
- **If it was the active path** when it stopped answering or last became Suspect, the gaps MAY stay at 1 s
  until 30 s have passed since that first unanswered probe, or, if there was none, since the path stopped
  answering. Then they double. If a cable is out for only a few seconds, the node thus finds it again about
  a second after it is back.

An attempt to open a connection counts as a probe, and the probe that follows on it does not count again.
The gaps end only when an answer arrives that is not late, or when a probe of the peer makes the path
Probing again.

Three kinds of probes MAY be sent all the same, and do not count for the gaps:

- those of Section 7.2, when the node has no path left that works;
- one that a node sends because the peer has just cleared `ACTIVE` on this path, and so is evidently still
  there;
- the questions of Section 4.

### 6.4 When a path is forgotten

A node MUST forget a path:

- at once, when its transport is taken down or its network interface goes away;
- when it has been Dead for 600 s. While the link has no Live path at all, the node MAY keep a proven one
  longer, until there is one again.

It also forgets one when it needs the room (Section 5.4). If the path was never proven, a node MAY forget it
as soon as it is Dead and another is Live.

**A forgotten address is not tried again on a schedule.** Usually nobody has answered there for ten minutes,
or ever. The node MUST NOT send a probe there again until one of these happens:

- A source starts to name it, or starts again after it had stopped. One that keeps naming it, such as a
  beacon every few seconds, does not count. When a source has stopped is the node's choice, unless the
  source itself says that the address is gone.
- The transport is back, after it was taken down or had lost its interface, cable or network.
- Local discovery finds the peer on that transport afresh, even at another address.
- A frame of the peer that is no path message comes from there.
- Whoever runs the node asks for it.

If the peer sends a probe from there, the node treats it as in Section 5.3.

## 7. Sending

### 7.1 The active path

A node MUST send everything on its active path, except probes and their answers, which go on the path they
are about, a `PathClose` (Section 8), and the messages of a rekey (Section 9.3).

A node MAY change to another Live path at any time. It does not announce it. **How it compares paths is its
own choice.** The time an answer takes is a good measure, but it varies, and a node that always takes the
best of the moment changes all the time. The reference implementation normally waits until the other path
has been better for two seconds, by at least 30 percent on a measure of this time and of lost probes. If two
are about as good, it prefers a cable to Wi-Fi, and Wi-Fi to Bluetooth.

A node MUST accept frames of the link on all its paths, whatever its own active path is. That a frame
arrives on another path is no reason to change.

### 7.2 When the active path fails

- **If another path is Live**, the node MUST change to one. It MUST NOT stay on one that is not Live.
- **If none is Live**, the node keeps sending. It SHOULD do so on a Suspect path, if there is one, and
  otherwise it stays where it is. At the same time it MUST send a probe on every proven path that is Dead or
  Probing, at once, if Section 5.1 allows the path. The limit of eight for a Probing path applies. The first
  that answers is Live, and the node can use it.
- **If the active path is forgotten** and none is Live, the node MUST choose another of its proven paths: a
  Suspect one if there is one, otherwise the one that was Live most recently. It sends a probe on it at
  once, with the same two limits. If it has no proven path left, the link is dead (Section 9.1).

So a link has an active path for as long as it exists.

### 7.3 How large a frame can be

The link MTU of the link is that of the active path, and changes with it. A node MUST NOT send a frame on a
path if it is larger than the path's link MTU. If a node has found out with long probes that the path
carries less, it can take that smaller size for the field `path_mtu` of the datagrams it sends there
(FRC-1201).

A `FilterAnnounce`, which tells the peer who can be reached through this node, always takes a frame of 1,071
bytes (FRC-1402). As long as the active path is too narrow for it, the peer gets no new one and goes by the
last it has. A node may want to consider that when it chooses a path.

## 8. Closing a path

A node that knows that one of its paths is about to go, or has just gone, MAY say so with a `PathClose`. The
other side then does not have to wait until it notices. The message MUST go over another path that is Live.
It names the path by the *receiver's* identifier. If the sender does not want the path back, it sends no
more probes on it, since one would bring it back.

The receiver MUST mark the path Dead if it is Live or Suspect. If it does not know the identifier, it MUST
ignore the message. It is not final: a probe of the peer on that path, or an answer to one of this node's
own, brings it back.

A node that forgets a path but keeps the link MUST NOT close the path's connection if that is the peer's
active path as far as it can tell (Section 9.5). The peer may be sending on it.

## 9. The link

### 9.1 When the link ends

FRC-1201 has a node send at least a small frame, a heartbeat, every ten seconds or so, and drop a peer from
which it hears nothing for a certain time. Both are about the link and not about a path:

- The node MUST send its heartbeats on its active path. They are due when it has sent nothing else *there*.
  Probes on other paths do not replace them.
- It MUST NOT drop the peer as long as frames from it arrive on *any* path.
- When a transport goes away, it MUST NOT drop the peer for that reason if it still has a proven path on
  another.

### 9.2 Dials between neighbors

A node SHOULD NOT dial a capable peer while the link to it works. If it has another address of it, it tests
that instead.

A handshake never adds a path. If two nodes end up with two handshakes all the same, because they dialed
each other or one of them dialed again, FRC-1201 decides which stays. **If the link moves to another session
in this way, the paths start again.** The node MUST forget all of them. The transport and address to which
FRC-1201 moved the link are the new original path, or those of the active path if only the session changed.
Whether the peer is capable is open again, and the questions of Section 4 start from the beginning. The
addresses of the other paths are candidates again: Section 6.4 does not bar them. The other side does the
same, unless it was on that session already. If the peer is replaced by a new one, the link is new, and so
is everything in this document. A restart that shows in a rekey (FRC-1201) changes no path.

### 9.3 Rekey

A rekey of the link is as in FRC-1201. This is where its messages go:

- **The msg1**, and every resend of it, MUST go over the path that is active when it is sent.
- **On the link.** FRC-1201 accepts a rekey only from a msg1 that arrived *on the link*, or when the link is
  no longer *reachable*. With several paths, a msg1 arrived on the link if it came over any proven path. The
  link is reachable if the active path is on a datagram transport, or its connection is open. Any other msg1
  is treated as FRC-1201 says, and adds no path.
- **The msg2** to a msg1 that came over a proven path MUST go back the same way: on the same transport, to
  the same address. Any other goes where FRC-1201 says.
- **When the msg2 arrives**, the node MUST find the rekey by the session index in it, whatever transport and
  address it came from. It may have changed its path meanwhile. FRC-1201 lets it look only at those on the
  link when it has seen too many false ones.

Changing the active path does not end a rekey. If the path fails on which the msg2 was coming, the msg1 is
resent on the new one.

### 9.4 Frames that arrive

**Which link.** As on every link, the session index alone says which link a frame belongs to, whatever
transport it came over (FRC-1201). This is what lets a link have several paths.

**Which path.** It is the one on that transport whose address the frame came from. A frame from anywhere
else belongs to no path. If it can be decrypted and is not a replay, the node handles it like any other. It
creates no path. But on a datagram transport the node SHOULD take the address as a candidate and test it at
once, if Section 5.1 allows it. That is how it finds a peer again whose address has changed and that has
only one path left, since such a peer may send no probes. On a stream transport it should not open a
connection to an address it knows only in this way, since usually nothing listens there.

**Where the peer is now.** By FRC-1201 a node sends to the address from which the last good frame came. This
holds whenever the original path is the only one, for frames that arrive on its transport. A path message
moves nothing there. On any other link a node MUST NOT change the address of a path for anything but these,
and only if they arrive on its transport:

- a `PathProbe`, as step 1 of Section 5.3 says;
- a `PathAck` that belongs to one of its probes on this path and is not late, unless another path on this
  transport already has the address.

An ordinary frame that someone catches and sends on from elsewhere thus cannot pull the traffic to it. If
the address of the peer changes on its own, as with an address translator, the node follows with the peer's
next probe, or by testing the new address. A path message can be the first to show that the peer is capable.
If the node then begins to test a candidate, the link counts as one with several paths from that message on,
the message itself included.

**Frames that cannot be decrypted.** The session index can be read by anyone who watches a path, and anyone
can send garbage with it. A node counts such frames separately for each path, in a row: a good frame on the
path sets the count back to zero, and a replay does not count. A path on which only garbage arrives is of no
use while another works. After a number that it chooses, the node MAY mark the path Dead. The reference
implementation does it after 20. These limits apply to every link of the node, also to peers without the
extension:

- It MUST count them only on proven paths.
- It MUST NOT mark a path Dead for this unless another path is Live or Suspect.
- It MUST NOT drop the link for this.

Garbage can thus take paths out of use, but never the last one. If the only other path is Suspect, traffic
can be lost until the answer to the next probe brings the path back.

### 9.5 Measurements

The reports of FRC-1202 are about the link as a whole, with one count for all paths. Which frames have been
lost comes out right, whatever way they came. But two paths take different times, and a mix of both would
give false values. So on a link with several paths:

- **The peer's active path**, as far as a node can tell, is the one on which the last message came that was
  neither a `SessionDatagram` nor a path message. A `SessionDatagram` does not count, because in the
  experiment of Section 3.5 it can come over any path.
- A node MUST take its jitter only from frames that come over that path.
- The timestamp it sends back in a `ReceiverReport` MUST be from a frame that came over that path.

A probe that gets lost on a standby path leaves a gap in the count, and looks like a lost frame of the link.
One on a slow path can arrive after later frames. Both are few, and it is the price for knowing that the
path works.

## 10. Conformance

Multipath is optional. An implementation of FIPS version 1 conforms without it. One that has it MUST do what
this document requires, and MUST still conform to FRC-1201 with every peer that does not have it. Sections
9.1 to 9.4 say where a node with several paths does something else than FRC-1201 says for one.

## 11. Security considerations

**Only the two nodes can add a path.** It takes a probe and an answer, both encrypted with the keys of the
link. Local discovery can be forged, and so can the address in a packet, but all that comes of it is a
candidate.

**Someone in between.** An attacker can catch a probe and send it on from their own address, before the
original arrives. If it is the probe for a new path, the receiver answers and tests that address. To get any
further, the attacker has to pass on real frames in both directions, and is then no more than another piece
of cable. If the probe is for a path that exists, the path moves to the attacker, and what is sent on it
goes there. The attacker cannot read or change it, but can throw it away. Then answers are missing, and the
node changes to another path, and the first probe that arrives from the real address before its copy moves
the path back. Someone who is faster every time can hold a path, and if no other works, the link ends.
FRC-1201 has the same weakness on a link with one path.

**Garbage** with a copied session index can take a path out of use as long as another one works (Section
9.4). An attacker who can send to a node on one path can thus leave the link with only its other paths. They
cannot end it.

**A probe is no tool for floods.** It is never answered with more bytes than it has, nor if it is not from
the peer. A forged candidate can make a node send up to eight probes to a stranger's address, and then none
until the address is named afresh (Section 6.4).

**Preventing the extension.** Someone who can stop frames on the original path can keep a node from learning
that its peer is capable. The link then has one path, as without this document. They would have to do it for
as long as the link lasts.

**A slow path beside a fast one.** FRC-1201 has a node discard frames that are too far behind the newest it
has seen, as possible replays. If one path carries a lot of traffic, a probe that takes much longer on
another may arrive too late for that. The slow path then looks broken although it works. A node probes it
again at once when the fast one fails (Section 7.2), but the change may take longer. After ten minutes it is
forgotten. The other way round it costs traffic: a probe on a fast standby path arrives before frames sent
earlier on a slower active one, and those that are too far behind are discarded. Changing to the faster path
helps, or allowing frames to be further behind.

**Common mistakes:**

- Changing an address or a state before the frame has been decrypted and checked for a replay.
- Moving a path because of an ordinary frame.
- Taking the way an answer came as the sign of which probe it belongs to.
- Sending traffic on a new path because the *peer's* probe arrived on it.
- Counting garbage from addresses that are no proven path, or for the link as a whole.
- Padding an answer beyond the length of the probe.
- Starting `probe_id` at the same value on every path.
- Keeping a separate counter or replay check for each path.

## 12. Privacy considerations

**Those who watch two paths** can see that they belong together. The session index and the counter are not
encrypted. The index is the same on both, and the counter is one sequence. They learn that the same two
nodes can be reached in both ways.

**Tor and Nym** are kept apart from everything else, and from each other, for this reason too (Section 5.1).

**A probe shows that somebody is there**, as a dial does. Those who watch the candidate address see it.
Probes go only to peers that have the extension, and only where the node would dial.

**The peer** learns at which addresses and over which transports the node can be reached, how long each
takes, and how much of its traffic arrives on each. The reason in a `PathClose` tells it a little about what
happens on the node. A node that does not want that can send 0.

## 13. Registries

This document defines three of the FMP message types (FRC-1201), and creates four registries. The registry
page has their current content and the rules that apply to all of them. The policy is FRC Required where
nothing else is said.

### 13.1 FMP message types

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x52` | `PathProbe` | Section 3.1 |
| `0x53` | `PathAck` | Section 3.2 |
| `0x54` | `PathClose` | Section 3.3 |

### 13.2 Path flags

- **What the values identify**: a bit in `flags` of a `PathProbe` or `PathAck` (`u8`).
- **Unknown values**: the receiver ignores the bit, so flags can be added.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x01` | `ACTIVE` | Section 3.4 |
| `0x02` | `EXT` | Section 3.4 |

### 13.3 Path capabilities

- **What the values identify**: something a node offers beyond this document, as a bit in `caps` of a
  `PathProbe` or `PathAck` (`u8`). It takes effect only if both nodes set it.
- **Unknown values**: the receiver ignores the bit.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x01` | Reserved, for sending over several paths at the same time | Section 3.5 |

### 13.4 Path close reasons

- **What the values identify**: why a path is closed, in `reason` of a `PathClose` (`u8`).
- **Policy**: FRC Required up to 239, Experimental Use from 240.
- **Unknown values**: the receiver treats them as 0.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| 0 | Unspecified | Section 3.3 |
| 1 | Gone | Section 3.3 |
| 2 | Carrier lost | Section 3.3 |
| 3 | Operator | Section 3.3 |

### 13.5 Path extension types

- **What the values identify**: what an entry in an extension contains, in the lower 15 bits of `tlv_type`
  (`u16le`, Section 3.6).
- **Policy**: `0x0000` Reserved, `0x0001` to `0x6FFF` FRC Required, `0x7000` to `0x7FFF` Experimental Use.
- **Unknown values**: the receiver skips the entry, or discards the message if the bit `0x8000` is set.
- **First entries**: none.

## 14. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1201, "FIPS Mesh Protocol Version 1".
- FRC-1202, "Metrics Measurement Protocol Version 1".
- FRC-1301, "Transports Version 1".

For context:

- FRC-1402, "Bloom Filter Reachability Version 1".
- FRC-1601, "Nostr Rendezvous Version 1".

## Appendix A. Values

Fixed values are the same for every node. The others limit what a node may choose for itself.

| What | Value | Kind | Section |
| ---- | ----- | ---- | ------- |
| Shortest `PathProbe` | 27 bytes | fixed | 3.1 |
| Questions at first whether the peer has the extension | 3 | at most | 4 |
| Wait before each question after these | 30 s, doubling up to 600 s | at least | 4 |
| Probes on a path while it is Probing | 8 | at most | 6.1 |
| Time without an answer until a path has stopped answering | 60 s | at most | 6.3 |
| Gaps before the probes on such a path | 1, 1, 2, 4, 8, 16, then always 30 s | at least | 6.3 |
| How long the gaps may stay 1 s on a path that was active | 30 s | at most | 6.3 |
| How long a Dead path is kept, unless it is proven and no path is Live | 600 s | at most | 6.4 |

## Appendix B. Test vectors

These are the messages alone, without the frame around them. A frame adds 36 bytes: 16 of header, 4 of
timestamp and 16 of tag (FRC-1201).

**A `PathProbe`** of the shortest length on the active path, with `probe_id` `0x11223344` and `path_id`
`0xA1B2C3D4`. 27 bytes, in a frame of 63:

```text
52 44332211 01 d4c3b2a1 00 00000000000000000000000000000000
```

**The `PathAck`** to it, on a path that is not the answering node's active one. Its own `path_id` is
`0x55667788`, `rx_time_us` is `0x01020304`, `rx_frames` is 256 and `rx_bytes` is `0xDEADBEEF`. 27 bytes, in
a frame of 63:

```text
53 44332211 00 88776655 d4c3b2a1 00 04030201 00010000 efbeadde
```

**A `PathClose`** by which the node that sent the answer closes this path because the cable is out. It names
the path as the other node does. 7 bytes, in a frame of 43:

```text
54 d4c3b2a1 02 00
```

**Messages that get no answer:**

| Message | Why |
| ------- | --- |
| The probe above without its last byte | Shorter than 27 bytes |
| The probe above with `path_id` 0 | No path has this identifier |
| `52 44332211 02 d4c3b2a1 00 2000`, then 14 zeros | The extension should have 32 bytes, but there are only 14 |
| `52 44332211 02 d4c3b2a1 00 0400 01800000`, then 10 zeros | The entry has type 1, unknown, and the bit `0x8000` |

If the entry in the last row had the type `0x0001` without the bit, the probe would be answered.
