---
FRC: "1201"
Title: FIPS Mesh Protocol Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

FIPS nodes that are directly connected have a link, and the FIPS Mesh Protocol (FMP) is what they speak on
it. This document specifies version 1: how two neighbors prove to each other who they are and agree on keys,
what they send each other, how traffic for other nodes passes through, how they change keys, how they notice
that the other is gone, and how they end up with one link when both start one, or when one of them restarts.

## 1. Overview

FIPS is a mesh network: nodes connect to their neighbors and carry each other's traffic. A node is known by
its public key, and by the 16-byte *node address* computed from it (FRC-1101). Two nodes that are directly
connected have a *link*, and each is the other's *peer*.

FMP is the layer that makes a link out of whatever connects the two. Below it, a transport carries packets
over one medium, such as UDP or Bluetooth (FRC-1301), and promises very little: packets can get lost, arrive
out of order, or be sent by anyone. Above it are the protocols that make a mesh out of links.

```text
      sessions between     spanning tree, filters,
      two distant nodes    lookup, measurement
      --------------------------------------------
      FMP: encrypted links between neighbors
      --------------------------------------------
      transports: UDP, TCP, Tor, Nym, Ethernet, BLE
```

FMP does five things:

- **It sets up links.** Two nodes prove to each other that they hold their keys, and derive keys that only
  they know (Sections 4 and 7).
- **It protects everything on a link.** Every message is encrypted and authenticated (Section 5).
- **It carries messages** for the protocols above it, and says which message belongs to whom (Section 6).
- **It keeps links healthy.** It notices when a peer is gone (Section 8) and changes keys on a running link
  (Section 9).
- **It keeps one link to each peer**, whoever dialed whom and however often (Sections 10 and 11).

### 1.1 The life of a link

One node has the public key of another, and an address where it can be reached. It *dials*: it sends a first
message, *msg1*. The other answers with *msg2*. These two messages are the *handshake*. After it, each side
knows who the other is, and both have the same two keys, one for each direction.

```text
      initiator                      responder
          |                              |
          | ----------- msg1 ----------> |  learns who is calling
          | <---------- msg2 ----------- |
          |                              |
          | <========= frames =========> |  encrypted, until the link ends
          | ----------- msg1 ----------> |  new keys, from time to time
          | <---------- msg2 ----------- |
          | <========= frames =========> |
```

The one that sent msg1 is the *initiator* of that handshake, the other the *responder*. Once the link is up
they are equals.

From then on everything on the link is in encrypted *frames*. Each side sends at least a small one every ten
seconds, so that the other knows it is still there. From time to time one of them starts another handshake
on the running link to replace the keys, which is a *rekey*. The link ends when one side says goodbye, or
when it hears nothing for a while.

### 1.2 What travels on a link

There are two kinds of messages. Some are for the peer itself: the sender's place in the spanning tree, a
filter that says who can be reached through the sender, a measurement report, a heartbeat. They go one hop
and no further. The messages of a lookup are the exception: each node on their way passes them on in a frame
of its own (FRC-1403).

The other kind is traffic between two nodes that may be far apart. It is in a `SessionDatagram`, which says
where it comes from and where it is going, and each node on the way passes it on over its next link. The
content is encrypted from one end to the other by a protocol above FMP (FRC-1501), and FMP encrypts it once
more on each link. A node in the middle takes off the link's encryption, reads the addresses, and puts on
that of the next link. It cannot read what is encrypted end to end, and someone who watches a link cannot
even see the addresses.

### 1.3 Terms

| Term | Meaning |
| ---- | ------- |
| Packet | What a transport carries for FMP: a msg1, a msg2 or a frame. FRC-1301 calls all three frames |
| Frame | An encrypted packet on a link that is set up |
| Session | The keys and counters that one handshake gives. A link has one current session, and during a rekey a second one. The sessions between distant nodes (FRC-1501) are called *end-to-end sessions* here |
| Session index | A number that says which session a packet belongs to (Section 5.2) |
| Attempt | One try at a handshake: a msg1, its resends, and the msg2 that answers it |
| Startup epoch | A random value a node makes when it starts, by which others notice that it has restarted (Section 4.5) |
| To install a peer | To set up the link to it. From then on it is a peer |
| To drop a peer | To end the link and forget everything about it (Section 8.2) |
| Datagram transport, stream transport | The two kinds of transport (FRC-1301). A stream transport has connections |

In this document, *the identity* in a handshake is the node address of the public key it carries. Two
handshakes are with the same peer if these are equal in all 16 bytes. Wherever two node addresses are
compared to see which is *smaller*, they are compared byte by byte, first byte first.

Requirement words, data types and notation are as in FRC-0002.

## 2. Rules for every link

- **Everything is encrypted.** There is no unencrypted frame, and a node that cannot complete a handshake
  has no link.
- **Every transport is the same.** A packet looks the same and means the same on all of them. What differs
  is how a receiver finds the end of a packet (Section 3.1), and that a stream transport has a connection
  that can close.
- **One message in one frame.** A node MUST NOT put more than one message in a frame. FMP does not split
  messages. A message whose frame would be larger than the link MTU, the largest that the transport carries
  (FRC-1301), is not sent.
- **Time is elapsed time.** Every time in this document is measured on a clock that only runs forward at a
  steady rate. When someone sets the clock of the machine, none of them gets shorter or longer.

**What a stranger can do.** Anyone who can reach a node can send it packets. Some of them the node acts on
before it knows who sent them, or without ever knowing: a frame that does not decrypt, a msg1 or msg2 that
does not, and the first bytes of any packet, which are not encrypted. Such a packet proves nothing, so:

1. it MUST NOT end or change anything that is set up: a peer, its address, a session or its index;
2. it MUST NOT make the node store more and more without a limit.

So a node never drops a peer because frames fail to decrypt, no matter how many. If the two really have
different keys, they hear nothing from each other, and that ends the link (Section 8.2).

There are two exceptions. On a stream transport, a packet whose length makes no sense closes the connection,
because the receiver can no longer tell where the next one starts (Section 3.1). And a node that can use
several paths for one link may stop using one of them when many frames on it fail (Section 2.1). It keeps
the link.

A msg1 that does decrypt is something else. Whoever made it held the secret key it claims, or this node's
own. But it can be an old one that somebody recorded and now sends again, a *replay*, because nothing in it
comes from the responder. Much of Section 10 is there for that reason.

### 2.1 Links with several paths

In this document a link has one path: one transport and one address on each side. An optional extension,
FRC-1203, lets two nodes use several paths for one link, such as a cable and Wi-Fi. A node that uses it
takes from there how a path is chosen and given up, which address counts as the peer's, and on which path a
rekey is answered. Where this document says something about the
link's address, that is for a link with one path. A node with the extension now and then sends its peers a
message to ask whether they have it too. A node without it ignores such messages (Section 6.1), and the link
then has one path.

## 3. Packets

Every packet starts with the same four bytes, which are not encrypted:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  |ver+pha| flags |  payload_len  |
      +-------+-------+---------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `ver+phase` | 0 | `u8` | The version in the high four bits, `0x0` for version 1. The phase in the low four |
| `flags` | 1 | `u8` | Flags of a frame (Section 5.4). Zero in a msg1 or msg2 |
| `payload_len` | 2 | `u16le` | A length, see below |

The *phase* is the kind of packet:

| Phase | Packet | `payload_len` | Length of the packet |
| ----- | ------ | ------------- | -------------------- |
| `0x0` | Frame | The number of bytes that are encrypted, without the tag | `payload_len + 32` |
| `0x1` | msg1 | 110 | 114 |
| `0x2` | msg2 | 65 | 69 |

In a handshake packet `payload_len` counts everything after the first four bytes. In a
frame it leaves out the other 12 bytes of the header and the 16 bytes of the tag.

A receiver MUST discard a msg1 or msg2 whose flags are not zero.

### 3.1 Where a packet ends

**On a datagram transport** each datagram is one packet. The receiver MUST check that the length is right,
and MUST silently discard the packet if:

- it is shorter than 4 bytes, or its phase is not in the table;
- it is a msg1 or msg2, and its length or `payload_len` is not the one in the table;
- it is a frame shorter than 32 bytes, or its `payload_len` is not its length less 32.

**On a stream transport** packets follow each other with nothing between them, and `payload_len` is the only
way to find the next. On Bluetooth the first packet comes after the key exchange that opens the channel
(FRC-1301). The receiver reads four bytes, and MUST check them before it reads more:

| Phase | `payload_len` | Bytes that follow |
| ----- | ------------- | ----------------- |
| `0x0` | At most 65503 | `payload_len + 28` |
| `0x1` | 110 | 110 |
| `0x2` | 65 | 65 |

It MUST close the connection if the version is not `0x0`, the phase is not in the table, or `payload_len` is
not allowed. It cannot skip such a packet, because it does not know how long it is. Only whoever is at the
other end, or can already tamper with the connection, can cause this.

The limit of 65503 makes the largest frame 65535 bytes. On Bluetooth the limit is lower: the largest message
this node asked for on the channel, less 32 (FRC-1301). A frame larger than the node's own link MTU is not a
reason to close a connection on the other stream transports, since the peer may have a larger one. The node
accepts it like any other.

A stream receiver that has found the whole packet treats it like any other receiver. A msg1 with flags, for
example, is discarded, and the connection stays open.

### 3.2 Other versions

A node MUST NOT treat a packet with another version as version 1. On a datagram transport it MUST discard it
silently, and no link changes. On a stream transport it closes the connection, as above. The version is not
encrypted, so anyone can send any value. If that could end a link, a single forged datagram would be enough.

## 4. The handshake

### 4.1 How it works

The handshake follows the Noise Protocol Framework [NOISE], in the pattern that Noise calls IK. Each side
has two keypairs: its node key, which Noise calls the static key, and an *ephemeral* one, made for this
handshake and thrown away afterwards. The two sides combine them in several Diffie-Hellman exchanges, and
mix the results into the keys that protect the link. That proves both identities, with the gap that Section
14.2 describes. And because the ephemeral keys are gone afterwards, someone who steals a node key later
cannot decrypt the frames that were recorded.

The initiator has to know the responder's public key before it starts. It encrypts its own key to it, so
that someone listening learns neither. The responder learns from msg1 who is calling, and can refuse before
it answers. The price is that msg1 contains nothing from the responder. It can be recorded and sent again,
and the responder cannot tell.

The node key MUST be used directly, as FRC-1101 requires. Every public key in a handshake is in the
33-byte compressed form, and `dh(s, P)` is the function given there.

### 4.2 The calculation

This is Noise with some differences, and an implementation of standard Noise does not work with it. The name
of the handshake is these 36 ASCII bytes, although Noise itself does not define the curve secp256k1:

```text
Noise_IK_secp256k1_ChaChaPoly_SHA256
```

Three operations are used. `ck` is a 32-byte value that both sides carry along and that collects all
secrets. `k` is a 32-byte key.

- **`mix(x)`** sets `ck` to the first 32 bytes, and `k` to the last 32 bytes, of the 64-byte output of HKDF
  [RFC5869] with SHA-256, salt `ck`, input `x` and empty info.
- **`seal(p)`** is `p` encrypted with ChaCha20-Poly1305 [RFC8439] under `k`, with no additional data. The
  nonce is 12 zero bytes. That is safe because a `mix` comes before every `seal`, so that each has a key of
  its own. The result is 16 bytes longer than `p`: the ciphertext and then the tag.
- **`split()`** gives the keys of the link: `k_1` is the first 32 bytes, and `k_2` the last 32, of the
  output of the same HKDF with salt `ck` and empty input.

`s_i` and `e_i` are the static and ephemeral keys of the initiator, `s_r` and `e_r` those of the responder.
As the first argument of `dh` the secret key is meant, elsewhere the public one. Both sides start with
`ck = SHA-256(name)`, and then:

| Step | Initiator | Responder | In the packet |
| ---- | --------- | --------- | ------------- |
| msg1 | | | `e_i` |
| | `mix(dh(e_i, s_r))` | `mix(dh(s_r, e_i))` | |
| | | | `seal(s_i)`, 49 bytes |
| | `mix(dh(s_i, s_r))` | `mix(dh(s_r, s_i))` | |
| | | | `seal(epoch_i)`, 24 bytes |
| msg2 | | | `e_r` |
| | `mix(dh(e_i, e_r))` | `mix(dh(e_r, e_i))` | |
| | `mix(dh(e_i, s_r))` | `mix(dh(s_r, e_i))` | |
| | | | `seal(epoch_r)`, 24 bytes |
| End | `split()` | `split()` | |

`epoch_i` and `epoch_r` are the startup epochs (Section 4.5). An implementation MUST arrive at the same
bytes and keys as this calculation, by any method. The encrypted static key can differ in one way: its first
byte may be `0x02` or `0x03`, as FRC-1101 allows, and a receiver accepts both.

**The differences from standard Noise:**

- The second `mix` of msg2 repeats a value from msg1, where Noise has `dh` of the initiator's static key and
  the responder's ephemeral key. Section 14.2 says what that costs. It cannot be changed without changing
  what nodes send.
- Noise keeps a hash of everything sent so far and passes it to the encryption as additional data. Here
  there is no additional data, and nothing depends on that hash. That is why it does not appear above. The
  handshake still fails if a key is replaced or an encrypted part is changed, because `ck` collects every
  secret. Not protected are the first four bytes, the indices, and the first byte of an ephemeral key, which
  `dh` ignores.
- `dh` hashes its result (FRC-1101).

The handshake of end-to-end sessions (FRC-1501) is made of the same operations, with another name and
another order.

### 4.3 msg1

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x01  | 0x00  |      110      |
      +-------+-------+---------------+
   4  |          sender_idx           |
      +-------------------------------+
   8  :      ephemeral (33 bytes)     :
      +-------------------------------+
  41  :  encrypted static (49 bytes)  :
      +-------------------------------+
  90  :  encrypted epoch (24 bytes)   :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| prefix | 0 | `bytes[4]` | `01006e00` (Section 3) |
| `sender_idx` | 4 | `u32le` | The session index the initiator has chosen for itself (Section 5.2) |
| `ephemeral` | 8 | `bytes[33]` | `e_i` |
| `static` | 41 | `bytes[49]` | `seal(s_i)` |
| `epoch` | 90 | `bytes[24]` | `seal(epoch_i)` |

The responder MUST check the ephemeral key as FRC-1101 specifies before it computes the first `dh`, and the
static key before the second. If a key fails or something does not decrypt, it MUST silently discard the
msg1, and nothing is stored or sent for it. Section 7.3 has the one case in which it answers without
looking.

What a responder does with a msg1 that decrypts is in Sections 7.2 and 10.

### 4.4 msg2

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x02  | 0x00  |      65       |
      +-------+-------+---------------+
   4  |          sender_idx           |
      +-------------------------------+
   8  |         receiver_idx          |
      +-------------------------------+
  12  :      ephemeral (33 bytes)     :
      +-------------------------------+
  45  :  encrypted epoch (24 bytes)   :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| prefix | 0 | `bytes[4]` | `02004100` (Section 3) |
| `sender_idx` | 4 | `u32le` | The session index the responder has chosen for itself |
| `receiver_idx` | 8 | `u32le` | The `sender_idx` of the msg1 it answers |
| `ephemeral` | 12 | `bytes[33]` | `e_r` |
| `epoch` | 45 | `bytes[24]` | `seal(epoch_r)` |

The initiator finds the attempt by `receiver_idx`. For a new link the msg2 also has to arrive on the
transport on which the msg1 was sent. For a rekey (Section 9) it can arrive on any. It MUST silently discard
a msg2 that belongs to no attempt, such as a late copy for one that is already complete.

It MUST check the ephemeral key before using it. If the key fails, or the epoch does not decrypt, it MUST
discard the msg2 and go on waiting as if the msg2 had never come: with the same state, the same resends and
the same deadline. Anyone who has seen the msg1 can send a false msg2, and that must not end the attempt.

A msg2 that does decrypt was made by the node that was dialed. No one else can compute `dh(e_i, s_r)`.

**Every attempt has its own ephemeral keys.** Within one attempt, a resent msg1 or msg2 is the same as the
first, byte for byte. For a new attempt, each side MUST make a new ephemeral key, and MUST NOT use one again
from an earlier attempt or a session. This holds for a rekey as well.

### 4.5 The startup epoch

When a node restarts, it has lost all its sessions, but it still has its node key, if it keeps one. Its
peers do not notice: to them it is the same node, only silent. So each node makes 8 random bytes when it
starts, its *startup epoch*, and sends them, encrypted, in every handshake. If a peer's epoch is not the one
it had before, the peer has restarted, and everything it knew about the old link is gone.

A node MUST make a new epoch each time its process starts, in such a way that the same one practically never
comes up again, and MUST keep it for as long as the process runs. Each side remembers the epoch of the
other. Sections 9.6, 10.3 and 11.2 say what happens when it changes.

## 5. Frames

### 5.1 Layout

A frame is one encrypted message:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x00  | flags |  payload_len  |
      +-------+-------+---------------+
   4  |         receiver_idx          |
      +-------------------------------+
   8  |            counter            |
      |                               |
      +-------------------------------+
  16  :          ciphertext           :
      +-------------------------------+
      :        tag (16 bytes)         :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `ver+phase` | 0 | `u8` | `0x00` |
| `flags` | 1 | `u8` | Section 5.4 |
| `payload_len` | 2 | `u16le` | Length of `ciphertext` |
| `receiver_idx` | 4 | `u32le` | The index that the receiver has chosen for this session |
| `counter` | 8 | `u64le` | The number of this frame |
| `ciphertext` | 16 | `bytes[payload_len]` | The encrypted message |
| `tag` | 16 + `payload_len` | `bytes[16]` | The authentication tag |

It is encrypted with ChaCha20-Poly1305. The first 16 bytes of the frame are the additional data, so that a
frame in which any of them was changed does not decrypt. The nonce is 4 zero bytes followed by `counter` as
a `u64le`.

**There is one key for each direction.** What the initiator of the handshake sends MUST be encrypted with
`k_1`, and what the responder sends with `k_2`.

**The counter** starts at 0 in each direction of each session. The sender MUST raise it by at least 1 with
every frame, and it normally goes up by exactly 1. It MUST NOT use a counter twice with the same key: that
would let others forge frames and learn something about what is in them. The last value, `2^64 - 1`, MUST
NOT be used. A session that comes close to it is replaced by a rekey or ended.

### 5.2 Session indices

A node may have hundreds of peers. To find the right key for a packet without trying them all, it gives each
session a number, its *session index*, and tells the other side in the handshake, as the `sender_idx`. The
other side then writes that number in every frame it sends on the session, as the `receiver_idx`. Each side
chooses its own, so a session has two.

- A node MUST NOT use one index for two sessions or attempts at one time, no matter with which peers and on
  which transports.
- Each handshake, a rekey included, gets a new index. How a node chooses one, and when it uses one again, is
  its own choice. Zero is an index like any other.
- The receiver finds the session by `receiver_idx` alone, whatever transport or address the frame came from.
  It MUST silently discard a frame whose index it does not have.

### 5.3 Replayed frames

A frame that somebody recorded decrypts again when it is sent a second time. So a receiver remembers which
counters it has seen. Because frames can arrive out of order, it does this with a sliding window [RFC6479]:
the highest counter so far, and for a number of counters below it, whether each has been seen.

- It MUST silently discard a frame whose counter it has seen, or whose counter is too old for the window.
- It MUST NOT mark a counter as seen before the frame has decrypted. Otherwise a forged frame with a high
  counter would shut out the real ones.
- It MUST also discard a frame with the counter `2^64 - 1`.
- Each session has its own window, and starts with an empty one, in which 0 has not been seen.

The size of the window is the node's own choice. A larger one accepts more disorder.

### 5.4 Flags

| Bit | Name | Meaning |
| --- | ---- | ------- |
| 0 (`0x01`) | `KEY_EPOCH` | Changes when the session does |
| 1 (`0x02`) | `CE` | There was congestion on the way |
| 2 (`0x04`) | `SP` | Used to measure the round trip |
| 3 to 7 | | Not assigned |

A sender MUST send every unassigned bit as 0, and a receiver MUST ignore it and accept the frame. New
flags can be added that way.

**`KEY_EPOCH`**, or the *K-bit*, has one value for a whole session. It normally changes with each rekey,
which helps people who examine the traffic, for example to find a fault. A receiver does not go by it
(Section 9.4). The bit has nothing to do with the startup epoch. Section 9.4 says how it is set.

**`CE`** means *congestion experienced*. It is for `SessionDatagram`s only, and works as it does in IP. A
node that finds its next link congested can mark the frame, and the mark then travels on to the destination:

- A node that forwards a `SessionDatagram` MUST set `CE` if it was set on the frame in which the datagram
  arrived.
- It MAY set it if its own next link is congested. When that is so is its own choice.
- It MUST NOT set it on any other frame, nor on a datagram that it sends as the first node.
- The destination passes the mark on with the datagram (FRC-1501). Otherwise a receiver does nothing about
  it except count it (FRC-1202).

**`SP`**, the *spin bit*, belongs to the measurement protocol (FRC-1202). How it is set is the sender's
choice, and a receiver MAY ignore it.

### 5.5 Inside a frame

What a frame decrypts to starts with five bytes:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  |           timestamp           |
      +-------+-----------------------+
   4  | type  :         body          :
      +-------+-----------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `timestamp` | 0 | `u32le` | Milliseconds since the sender began to use this session, modulo `2^32` |
| `type` | 4 | `u8` | The message type (Section 6.1) |
| `body` | 5 | `bytes[rest]` | The message |

The timestamp serves to measure the link (FRC-1202), for which only differences count. FMP does not check
it. It counts from the moment the sender installed the peer, or changed over to the session in a rekey. If
the sender moved the link to the session of another dial (Section 11.1), it goes on counting from the start
of the session it had.

The smallest frame with a message is thus 37 bytes long. A frame that decrypts to less than five bytes holds
no message. The receiver MUST NOT act on it as one. Whether such a frame counts in the rules of Sections 8
to 11 is its own choice.

## 6. Messages

### 6.1 Message types

| Type | Message | For | Specified in |
| ---- | ------- | --- | ------------ |
| `0x00` | `SessionDatagram` | Traffic between two nodes | Section 6.2 |
| `0x01`, `0x02` | `SenderReport`, `ReceiverReport` | Measuring the link | FRC-1202 |
| `0x10` | `TreeAnnounce` | The spanning tree, by which the mesh finds its way | FRC-1401 |
| `0x20` | `FilterAnnounce` | Who can be reached through whom | FRC-1402 |
| `0x30`, `0x31` | `LookupRequest`, `LookupResponse` | Where in the tree a node is | FRC-1403 |
| `0x50` | `Disconnect` | Ending a link | Section 6.4 |
| `0x51` | `Heartbeat` | "Still here" | Section 8.1 |
| `0x52` to `0x54` | `PathProbe`, `PathAck`, `PathClose` | Links with several paths (Section 2.1) | FRC-1203 |

FMP hands each message to the protocol it belongs to. What the message says and what follows from it is
specified there.

**A type a node does not know.** The frame counts like any other: it is a sign of life, and it can change
the peer's address. The receiver MUST then discard the message, MUST NOT answer it, and the link stays as it
is. That way messages can be added without harm to older nodes.

### 6.2 SessionDatagram

A `SessionDatagram` is the envelope in which traffic crosses the mesh. The offsets count from the message
type:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x00  |  ttl  |   path_mtu    |
      +-------+-------+---------------+
   4  :       src_addr (16 bytes)     :
      +-------------------------------+
  20  :       dest_addr (16 bytes)    :
      +-------------------------------+
  36  :            payload            :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x00` |
| `ttl` | 1 | `u8` | How many hops it may still take, this one included |
| `path_mtu` | 2 | `u16le` | The largest frame the path so far can carry (Section 6.3) |
| `src_addr` | 4 | `bytes[16]` | Node address of the node that sent it |
| `dest_addr` | 20 | `bytes[16]` | Node address of the node it is for |
| `payload` | 36 | `bytes[rest]` | The content (FRC-1501) |

A receiver MUST silently discard one that is too short to hold everything before the payload.

**Is it for me?** A node MUST take a datagram as its own if `dest_addr` is its own node address, in all 16
bytes, and only then. It checks this first, before the `ttl`, so a datagram that has arrived is never lost
for lack of hops. It passes it to FRC-1501 with `src_addr`, `path_mtu`, whether the frame had `CE`, and the
peer it came from.

**Passing it on.** Otherwise the node forwards it:

1. It MUST lower `ttl` by 1, and MUST silently discard the datagram if that gives 0 or `ttl` was already 0.
   This ends datagrams that go in circles. The first value is the choice of the node that sends the
   datagram. It has to be large enough for the mesh, since nobody is told when it is used up. 64 is common.
2. FRC-1404 says which peer is next, and what happens if there is none.
3. It MUST lower `path_mtu` if the next link carries less (Section 6.3), and carry over `CE` (Section 5.4).
4. It MUST NOT split the datagram. If the frame would be larger than the link MTU it is not sent, and the
   sender is told (FRC-1404, FRC-1501).

FMP does not look at the content. Other parts of a node on the way read what is not encrypted end to end,
and learn from it where nodes are in the tree (FRC-1501). When a node cannot forward a datagram, it tells
the sender with a *signal*, in the cases that FRC-1404 names. That is a `SessionDatagram` too, and its
`src_addr` is the node that sends the signal.

### 6.3 The path MTU

Different links carry frames of different sizes, and only the sender can make its packets smaller. So every
datagram collects, as it travels, the size of the narrowest link it has crossed. That is the *path MTU*. The
destination tells the sender (FRC-1501).

**How it is counted.** A path MTU is the length of a whole frame, from the first byte of its header to the
last of its tag, just as the link MTU of FRC-1301. Nothing is subtracted for headers or encryption, and
bytes that a transport adds are not counted. Every path MTU that FIPS nodes send each other MUST be counted
this way. The value is also in lookup answers (FRC-1403) and in two messages of FRC-1501.

**How it is collected.** `0xFFFF` means "not known yet". Everyone who adds a link takes the smaller of the
value so far and the link MTU of that link. It is always the link the datagram is *sent on*, never the one
it came in on.

- The first node MUST start with the link MTU of the link on which it sends the datagram. In a signal it MAY
  write `0xFFFF` instead, since nobody uses the value there.
- A node that forwards a datagram MUST include its next link, whatever the datagram is.
- If a node has found out by trying that a link carries less than its link MTU says, as it can on a link
  with several paths (Section 2.1), it may take that smaller size.
- A node that does not know the link MTU leaves the value as it is, or writes `0xFFFF` if it is the first.

The value is only advice. A node MUST NOT discard a datagram because of it. Whether a datagram fits on the
next link depends on its own length and the link MTU, and not on the smaller size a node may have found out.

### 6.4 Disconnect

A node that ends a link says so, so that the other side does not have to wait until it notices.

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x50` |
| `reason` | 1 | `u8` | Why, from the table below |

| Reason | Name | Meaning |
| ------ | ---- | ------- |
| `0x00` | Shutdown | The node is stopping |
| `0x01` | Restart | The node is stopping and expects to be back soon |
| `0x02` | ProtocolError | The peer does something the node cannot work with |
| `0x03` | TransportFailure | The transport no longer works |
| `0x04` | ResourceExhaustion | The node has no room |
| `0x05` | SecurityViolation | Not used by this document |
| `0x06` | ConfigurationChange | The configuration, or whoever runs the node, ended the link |
| `0x07` | Timeout | Not used by this document |
| `0xFF` | Other | |

A node SHOULD send a `Disconnect` before it ends a link on purpose, such as when it stops or no longer wants
the peer. It sends none when the link is dead (Section 8.2), when the peer has restarted, and when one of
two links to the same peer goes (Sections 10 and 11). It then has nobody to tell, or the peer already knows.

A node that receives one in a frame that decrypts, under any session of the peer, MUST drop the peer at
once. The reason is for people who read a log. The receiver MUST treat one it does not know as Other, and
does the same for all. It MUST ignore anything after `reason`, and MUST discard a `Disconnect` without one.

## 7. Setting up a link

### 7.1 Dialing

A node can dial another if it has its public key and an address. The key comes from the configuration, from
local discovery (FRC-1301) or from Nostr, a public network of message relays (FRC-1601). Whether and when a
node dials is its own choice, and so is whether it tries again later. It SHOULD NOT dial a peer whose link
still works.

Before it sends anything, the node MUST check the key as FRC-1101 specifies, and decide whether it wants
this peer (Section 7.2). Then it sends msg1.

**Resending.** Packets get lost, so the initiator MUST send the same msg1 again, byte for byte, until it has
the answer or gives up. When, and how often, is its own choice, with one recommendation: at least one resend
SHOULD go out more than 2.5 s after the first msg1, and the resends SHOULD be spread over the whole attempt.
A responder sometimes waits that long before it answers (Section 10.5), and an initiator that has stopped by
then gets nothing. A common schedule is to send again after about 1, 3, 7 and 15 s, and to give up after 30
s.

When the initiator gives up, it forgets the attempt.

**Nodes found with mDNS.** mDNS is one way to find nodes on the local network (FRC-1301). An announcement
can name any address, not only that of its sender. Someone could use that to make nodes send msg1 to a
machine that has nothing to do with FIPS. So a node MUST NOT have more than 2 attempts at a time to one IP
address that it has from mDNS, and MUST NOT send more than 6 msg1 in one such attempt, the first included.
Attempts to nodes it is configured to dial do not count.

### 7.2 Answering

A node that receives a msg1 goes through these questions. Only the later ones depend on who is calling,
because it knows that only after it has decrypted the msg1. If it does not want the link it says nothing, so
that the other side cannot tell a refusal from a lost packet. On a stream transport it MAY close the
connection of a msg1 it refuses, if no link uses it.

**Is there room to look at it?** Decrypting a msg1 is work, and anyone can send one. A node may limit how
many it looks at, and silently discards the rest. The limits are its own choice. To the initiator such a
msg1 looks lost, and it sends it again.

**Does this transport accept links?** A node can be set to accept none on a transport, and only to dial
(FRC-1301). It then MUST silently discard a msg1 from an address it does not know. It has to let through a
msg1 from an address it *knows*, or its own links could not be rekeyed. These are:

- the current address of a peer, and the address at which the link to it was set up;
- the address of a handshake in progress, such as one the node is dialing;
- on a link with several paths, the address of a path that is proven to work.

The node need not count an address that the link has moved away from. An address can be forged. So a msg1
that got through only because its address is known MUST, once decrypted, turn out to be from the peer that
belongs to that address, or from the node that was dialed there. If it is from another, or if the node does
not know who belongs there, it MUST be silently discarded. If two are possible, such as a peer and a dial to
another node at the same address, the node MAY accept only the more recent.

**Does it decrypt?** See Section 4.3.

**Do I want this peer?** A node can refuse particular peers, for example by a list. It decides by the key in
the handshake, or by its node address, all 16 bytes. If it goes by the address, two keys with the same
address count as one peer (FRC-1101). The responder decides before it answers, and a refusal MUST be silent.
A rekey of a running link is not asked this again. A node that no longer wants a peer MAY end the link at
any time.

**Is there room for another peer?** A node may limit how many peers it has. If it is full, it MUST silently
discard a msg1 from a node that is not yet its peer. It keeps the peers it has.

**Is it known for trouble?** Some patterns cost a node a lot, and because of them it MAY refuse for a while
to set up a link with a node. How often is too often, and for how long, is its own choice.

- *Links on which nothing ever comes.* Someone who replays an old msg1 gets the node to set up a link that
  nobody uses. A node may stop answering an identity after several such links. Several of them from the same
  msg1 should count as one, and so should those from one dial to several addresses, up to a limit. Otherwise
  a single recorded msg1, sent often enough, would shut out the real node.
- *A link that keeps moving.* If one identity dials again and again, and each time replaces the link it has
  (Section 10.3), something is wrong. There may be two nodes with the same key, or a peer that goes back and
  forth between two transports. A node may then end the link with a `Disconnect` and refuse that identity
  for a time, even if it restarts. The reference implementation refuses it for 30 minutes at first. It does
  so at the fourth redial in a row, if after each one end-to-end traffic arrived that could not be
  decrypted, or at the sixth, if each came over another transport than the one before. Redials more than ten
  minutes apart do not count together. Such traffic proves nothing about the peer, since anyone can send it
  in the peer's name (FRC-1501), so an honest peer that moves often can be refused because of it. A node can
  make that harder if it counts only what came over the link with the peer. An implementer has to know this
  can happen, to understand a peer that suddenly no longer answers.

**Is it a peer already?** If so, or if the node still holds a candidate from this msg1 (Section 10.3),
Section 10 says what to do. If not, the responder MUST answer: it chooses a session index, sends msg2 to the
address the msg1 came from, and installs the peer. This is also so if it is dialing the same node at that
moment.

### 7.3 When msg2 cannot be sent

A responder has the link once it has sent its msg2. It MUST NOT send one by itself, only in answer to a
msg1, and it answers a resent msg1 with the msg2 it already sent (Section 10.2).

Sending can fail, for example because the connection has closed. The responder then has not installed the
peer. As long as it keeps the handshake, it MUST answer any msg1 from that address that it looks at with the
msg2 it has ready, without decrypting the msg1. This is harmless, since only whoever made the first msg1 can
use that msg2. When it has been sent, the responder MUST install the peer. It does not install the peer if
by then it has a link to it in another way, or has no room left. In the second case the initiator has a link
on which it never hears anything, and gives it up after a while.

A responder that never manages to send the msg2 MUST give up the handshake at some point, because until then
nobody can set up a link from that address. It MAY do so at once if it cannot expect the sending to work
later. If the msg1 comes again after that, it is a new one, with a new answer.

### 7.4 When msg2 arrives

The initiator now has the link. Before it installs the peer, it asks two of the questions again, since the
answers may have changed: whether it wants this peer, and, if this is not a peer yet, whether it has room.
If not, it MUST NOT install the peer or send anything more, and if it refuses the peer it MUST close a
connection it had opened for this. The responder then has a link on which it never hears anything.

If the node already has a link to that peer, Section 11 says which one stays.

**Where the peer is.** For the initiator, the peer's address is the one the msg2 came from, and for the
responder, the one the msg1 came from. From then on it can change (Section 8.3).

## 8. Keeping a link

### 8.1 Heartbeats

A `Heartbeat` (type `0x51`) has no content: the type is the whole message, and the frame is 37 bytes long. A
receiver MUST ignore anything after the type.

A node MUST send one on a link when it has sent nothing else there for one heartbeat interval, and MAY send
more. The interval SHOULD be at most 10 s, give or take the second or so that a timer can be late. It is the
sender's choice, but the peer gives up on a link after 30 s of silence or more, and does not say after how
many. A node that sends less often risks losing its links.

**The first frame of a session.** When a node starts to send with a new session, it SHOULD send a frame
within about a second, a `Heartbeat` if it has nothing else. That is so when it installs a peer or a
candidate, when it moves to another handshake (Section 11.1), and when it changes over in a rekey (Section
9.4). The peer waits for it: only a frame shows that the session is in use (Sections 10.3 to 10.5).

### 8.2 Noticing that a peer is gone

A node MUST consider a link dead, and drop the peer, when no frame from it has decrypted for a certain time.
How long is its own choice, but MUST NOT be less than 30 s. A frame counts if it decrypts under the current
session or, during a rekey, the previous one. If none has arrived since the current session began, the time
runs from there.

Dropping a peer means that the node forgets everything about the link: its sessions, their indices and any
rekey. It sends no `Disconnect`. A dial of its own that is still open goes on, and so does a candidate
(Section 10.3).

- While a rekey that the node itself has started is waiting for its msg2, it MAY wait until that is over.
- When a transport reports that it can reach nobody any more, as when its interface has gone, the node MAY
  drop the peers on it at once. That sending one frame has failed is not such a report.

### 8.3 Where the peer is

A phone goes from one network to another, or an address translator gives a node a new port. Neither should
end a link, since what makes it is the keys and not the address. So a node MUST send to the address from
which the most recent good frame came. A frame is good for this if it:

- decrypts under any session of that peer and is not a replay (Section 5.3), and
- arrived on the transport the link is on.

This is where it sends everything for that peer: frames, its own rekey msg1, and answers to the peer's
rekey.

A node MUST NOT change the address of a peer for anything else: not for a frame that does not decrypt or
that came over another transport, and not for a handshake packet. The exceptions are the msg1 or msg2 with
which a peer is installed, or with which it moves to another link (Sections 10 and 11).

If the link is on a stream transport and the connection is gone, the node that dialed it MAY open a new one
to the address it dialed, if that is still the peer's address.

## 9. Rekey

A key should not be used forever. The longer it is used, the more is lost if it becomes known. A *rekey*
replaces both keys of a running link through a new handshake, with new ephemeral keys, while traffic goes
on. Either side can start one, and it gives both directions new keys. The peers remain who they are.

### 9.1 How it goes

```text
      initiator                              responder
          | ------------- msg1 -------------> |
          | <------------ msg2 -------------- |  has the new session,
          |                                   |  does not send with it yet
          |  changes over                     |
          | ===== frame, new session =======> |  it decrypts: changes over
          | <==== frame, new session ======== |
```

Both sides have to change from the old session to the new one, and at no moment may one send what the other
cannot decrypt. So the initiator goes first. When it sends the first frame with the new session, it knows
that the responder has it. For the responder, that frame is the proof that the initiator has it too. Around
the change both keep the old session a little longer, for frames that are still on their way.

While a session is ready but not in use it is *pending*. After the change, the one that was in use is the
*previous* session.

### 9.2 Starting one

When a node starts a rekey, and whether it ever does, is its own choice. It only has to leave the peer time.
The peer accepts a rekey only on a link that is at least 30 s old, and whose current session is old enough,
which can take up to 30 s as well (Section 10.1). An earlier msg1 looks to the peer like a new dial. As long
as the link works it is refused, and only the attempt is lost.

The msg1 of a rekey is an ordinary one, with a new session index. It is encrypted to the public key that the
node has for the peer, and goes to the peer's current address, on the transport of the link. It is resent as
in Section 7.1. Nothing in it says that it is a rekey.

- The node MUST end an attempt that has not succeeded within 31 s of its first msg1. The peer relies on this
  when it decides how long to keep its side.
- When the msg2 arrives, the new session is pending (Section 9.4).
- Anyone who has seen the msg1 can send false msg2, and each costs the node a calculation. After as many as
  it chooses, the node MAY look only at those that arrive on the link (Section 10.1), for the rest of the
  attempt.
- If the peer moves to another link while a rekey waits for its msg2 (Sections 10 and 11), the attempt ends.

### 9.3 Answering one

A node MUST answer its peer's rekey (Section 10.2 says how it recognizes one), even if it never starts any
itself.

It chooses a new session index, sends the msg2 (Section 10.6 says where to), and holds the new session as
pending. It MUST NOT send with it before a frame from the peer has decrypted under it.

If no such frame comes, the responder MUST discard the pending session at some point, but not within 120 s.
The peer may still be about to use it: its attempt can take 31 s, its change 1 s more, and its first frames
can be lost for as long as it takes to notice a dead link. If the responder had discarded the session by
then, each side would send what the other cannot decrypt. It SHOULD NOT keep it much longer than 120 s
either, because until then it answers no other rekey of that peer. It discards it earlier only when the link
ends or the peer moves to another link.

If it cannot send the msg2, it sends it when the msg1 comes again. It MAY instead forget the whole rekey,
and that msg1 is then a new one.

### 9.4 The change

- The initiator MUST change over within 1 s of the msg2, by itself.
- Whoever has a pending session, initiator or responder, MUST change over when a frame from the peer
  decrypts under it. For a responder this is the only way.

To change over means: the pending session becomes the current one, and the node sends only with it. The one
that was current becomes the previous one. A previous session that is still there from an earlier rekey is
discarded.

A frame belongs to the session its `receiver_idx` names, and the node tries no other. It MUST NOT change
over because the K-bit looks different. When rekeys follow each other closely, that can belong to another
session than the pending one, and the two sides would end up with different keys.

**The K-bit of a session** is set once and for all:

- 0 for the first session of a link, on both sides.
- For a rekey, the initiator looks at the last frame from the peer that decrypted under the session in use
  when it arrived, and takes the opposite of its bit. If there was none, it takes the opposite of its own.
  The new bit then differs from the peer's, whatever came before.
- The responder takes the bit of the frame that made it change over.
- If the peer has restarted (Section 9.6), it is 0.

### 9.5 The previous session

After the change, a node MUST still accept frames under the previous session, except after a restart
(Section 9.6), since they may have been on their way. They count as a sign of life and can change the peer's
address. It MUST keep that session until a frame from the peer has decrypted under the new one. For a
responder that is so from the start, since that is what made it change. For an initiator it takes a while:
until the responder has got a frame of the new session, it sends with the old one. How long a node keeps the
previous session after that is its own choice.

If the initiator hears nothing under the new session, it MAY discard the previous one all the same, but not
within 120 s of the change. It can discard it earlier when the link ends, when the peer moves to another
link, or when it changes over again.

### 9.6 When the peer has restarted

A peer that has restarted does not know the link any more. A rekey msg1 is to it the msg1 of a stranger, and
it answers and sets up a new link. The initiator sees another startup epoch in the msg2. It MUST go on with
the rekey and keep the link, because the peer already uses the new session. It then:

- remembers the new epoch;
- changes over within 1 s, or as soon as a frame from the peer decrypts, which can come at once;
- discards the previous session when it changes over. What still comes under it is from before the restart,
  and would bring back what the peer has forgotten;
- reports the peer as restarted when it changes over, not before (Section 12), so that what is sent because
  of that report is sent under the new session;
- counts the age of the link from that moment, as for a new link.

### 9.7 When both start at once

Both sides may send a msg1 before they have seen the other's. If both were answered, there would be two new
sessions. So a node that is waiting for its own msg2 when the peer's rekey arrives MUST compare the two node
addresses:

- the node with the smaller one goes on with its own rekey and silently discards the peer's msg1;
- the node with the larger one gives up its own and answers the peer's.

Both then arrive at the rekey of the smaller one.

## 10. A msg1 from a peer

### 10.1 What it can mean

When a msg1 comes from a node that is already a peer, it can be:

- the start of a rekey;
- a resend, because the answer got lost;
- a new dial from a peer that has restarted;
- a new dial from a peer that has lost the link but not restarted, or whose address has changed;
- a dial that crossed one of this node's own;
- a replay of an old msg1 by somebody else.

Nothing in it says which. The node goes by what it knows: the epoch, where the msg1 came from, how old the
link is, and whether it still hears from the peer. Often it can only be sure once a frame arrives. The rules
of this section follow from three aims: a peer that has lost its link gets back in, nobody can end a link
that works by sending an old msg1, and both sides end up with the same session.

Some terms are needed for that:

- **Heard from.** The node has *heard from* the peer on this link if a frame from it has decrypted, or if
  the link was set up by a handshake that this node started, since only the peer can have made the msg2. It
  remains so for as long as the link lasts. If the peer dialed and has sent nothing yet, the msg1 may have
  been a replay.
- **On the link.** A msg1 arrived *on the link* if it came over the transport of the link, either from the
  peer's current address or from the one at which the link was set up. The second does not count if the node
  has set up another link there since, or is doing so. (On a link with several paths, any proven path
  counts.) Otherwise it arrived *off the link*.
- **Reachable.** The link is *reachable* if it is on a datagram transport, or if its connection is still
  open.
- **Old enough.** The link is *old enough* for a rekey if it was installed at least 30 s ago and its current
  session began at least a certain time ago. The node chooses that time, between 10 and 30 s. On a younger
  link a msg1 can still be a dial that crossed, and its sender would never use a session it was given as a
  rekey. A session that the node changed to because dials crossed counts from the start of the one before.
- **Candidate.** A session that comes from answering a msg1 that may be a replay. The node holds it beside
  the link until a frame shows that the msg1 was real (Section 10.3).

### 10.2 What to do

The responder has decrypted the msg1, and it passed the questions of Section 7.2. It MUST then take the
first of these steps that applies. *Discard* always means silently, with no answer of any kind.

1. **It is the msg1 of the candidate** that this node holds for the peer, or a copy of it. If it is the same
   byte for byte and comes from the same address, send the same msg2 again. Otherwise discard it.
2. **The startup epoch is not the one the node has for the peer.** The peer says it has restarted, and the
   msg1 is a *restart*. If Section 10.4 allows it, answer it as a candidate. Otherwise discard it.
3. **It is the msg1 with which the link was set up**, byte for byte, and the link is not old enough for a
   rekey. The answer was lost. Send the same msg2 again.
4. **It is the msg1 of a rekey** that the node has answered and whose session is still pending, byte for
   byte, and it arrived on the link, or the link is not reachable. Send the same msg2 again.
5. **It is a copy** of a msg1 that the node remembers (Section 10.7). Discard it.
6. **The link is not old enough for a rekey.** It is a new dial.
   - If it arrived off the link and the node has heard from the peer, it is a *redial*. The node MAY answer
     it as a candidate, or discard it.
   - Any other is a *replacement*, and a redial may be treated as one too. The peer seems to have lost the
     link. If Section 10.4 allows it, drop the peer at once, and answer the msg1 as that of a new peer.
     Otherwise discard it.
7. **The link is old enough.**
   - If the msg1 arrived off the link, and the link is reachable, the node MUST NOT answer it as a rekey. If
     the node has heard from the peer it is a *redial*, which it MAY answer as a candidate. Otherwise it
     MUST discard it.
   - If the node has a pending session with the peer, from its own rekey or the peer's, discard the msg1.
   - If the node waits for the msg2 of its own rekey, Section 9.7 decides.
   - Otherwise it is the peer's rekey. Answer it (Section 9.3).

Before a replacement, a rekey, a redial or a restart is answered, Section 10.5 may tell the node to wait.

A msg1 with the known epoch and node address, but another public key than the one the link was set up with,
MAY be discarded. Only someone who has made two such keys on purpose can send it (FRC-1101).

**Why a rekey has to arrive on the link.** A msg1 from elsewhere may be a dial. The peer then waits for an
answer at that address, not on the link, and would never use a session that this node holds as pending. If
the connection of the link has closed, though, the peer cannot send on it any more, and a msg1 over a new
connection is accepted.

**Why a pending session is not given up for a new msg1.** The node does not know whether the peer has read
the msg2 it was sent. If it has, it changes over to that session, and this node has to have it.

### 10.3 Candidates

A msg1 proves who made it, but not that it is new. So when it could cost a link that works, the node answers
it without giving anything up. It sends a msg2 to the address the msg1 came from, and holds the session that
results beside the link, as a *candidate*. The link stays as it is and is used as before. Only someone who
has the ephemeral key of that msg1 can send a frame under the candidate, and someone who replays it does
not.

**When a frame arrives** that names the candidate's session index and decrypts under it, the msg1 was real,
and the node installs the candidate, with the address the msg1 came from. Then it handles the frame. Until
then, and as long as it has the link, the node MUST NOT install the candidate or change anything on the link
because of it. Section 11.3 has one exception.

- *After a restart*, the peer has lost everything. The node MUST drop the old link and everything that
  belongs to it, and install the candidate as a new peer.
- *After a redial*, the peer is the same as before. The candidate takes the place of the link, and the rest
  of what the node knows about the peer stays, except that it may start measuring the link afresh
  (FRC-1202). Section 11.3 says what happens if the redial crossed a dial of this node.

No `Disconnect` is sent for the old link. If it had a connection, the node MAY close it or leave it open,
and the peer MUST NOT rely on either.

**A redial that did not move.** The redial may have come over another transport than that of the link, while
the frame that proves it arrives on the link. The peer then took the new session but stayed where it was.
The node SHOULD then keep the link and its address, and change only to the new session, as in Section 11.1.
It closes the candidate's connection if nothing else uses it. For Sections 9 and 10.4 this counts as a move
to another link, and as a replacement that was accepted.

**Other rules for candidates:**

- A node MUST NOT hold more than one for a peer. If another msg1 calls for one, the node either discards
  that msg1 or gives up the candidate it has.
- A candidate stays when the link beside it is replaced or its peer turns out to have restarted, except in
  Section 11.3.
- If the peer is lost in the meantime, there is no link left to protect. The candidate is then installed as
  a new peer with its first frame, or already when its msg2 is next sent, if the node has room for a peer.
  If not, it is given up. Step 1 of Section 10.2 still applies to its msg1. If the node itself ends the link
  on purpose, it gives up the candidate as well.
- The node MAY ask again whether it wants this peer when the frame arrives, and give up the candidate
  without a word if it does not.
- The node MUST give up a candidate that no frame proves. When is its own choice, but it SHOULD NOT be
  within 30 s of when the node first answered the msg1, unless another rule here has it given up. The peer
  may already use the session, and its first frame may have been lost.
- The node MAY refuse a restart or redial, to limit what replays can cost it or how often a link can move.
  It might do so when a certain number came within 15 s, or right after the last one was accepted. The peer
  is then answered at a later resend or dial.

### 10.4 When a link may be given up

A replacement ends the link at once, on the strength of a msg1 that may be a replay. A restart does not, but
costs an answer. The node MAY refuse both, and in two cases it MUST. In one it MUST NOT.

| The peer | The node |
| -------- | -------- |
| Not heard from, and the link is less than 1 s old | MUST refuse for now, and SHOULD put a replacement off (Section 10.5) |
| Heard from, and its last frame came less than 15 s ago. If none came, the link is less than 15 s old | MUST refuse |
| Silent for at least 15 s, counted from the start of the link if no frame came, and no restart, redial or replacement of it accepted in the last 15 s | MUST NOT refuse for a reason of this section |
| Anything else | Its own choice |

- *The first row* is for a node that dials two addresses at once. Its second msg1 arrives just after the
  first has been answered, and before it could send a frame.
- *The second row* protects a link that works. A healthy peer sends at least a heartbeat every 10 s or so,
  and as long as it does, no replay can end the link.
- *The third row* lets a peer back in that has really lost the link. It has stopped sending on it, so after
  15 s the way is free. The node may still discard a copy of a replacement it has refused (Section 10.7),
  wait as in Section 10.5, refuse a candidate as in Section 10.3, or refuse the peer for the reasons of
  Section 7.2.

A redial is not subject to this table, since it ends nothing before it is proven. For the third row, a
restart or redial counts as accepted when its candidate is installed, and a replacement when the link is
dropped for it.

### 10.5 Two msg1 close together

A peer that dials two addresses at once, or that restarts and then dials, sends two msg1 in a short time.
The node has answered one, and now reads the other. It cannot know whether the peer got the first answer. If
it did and uses that session, answering the second msg1 takes it away. If it did not, because nothing gets
back to that address, the second msg1 is the only way in. Time tells: a peer that got the answer soon sends
a frame.

So a node SHOULD *put off* a msg1 in these cases:

| The node has | And reads |
| ------------ | --------- |
| Installed the peer less than 1 s ago, and not heard from it | A replacement |
| Set up a candidate less than 2.5 s ago, and still holds it | A replacement, a rekey, or another restart or redial |
| Answered a rekey less than 2.5 s ago, and the session is still pending | A redial |

To put a msg1 off is to discard it but remember it. When it is resent at least 2.5 s after the node first
put it off, the node goes through Section 10.2 again as if it saw it for the first time, without step 5 and
without putting it off again. Earlier resends are discarded. In the first case only a resend from the same
address counts. All this comes before Section 9.7: a rekey of the node's own goes on meanwhile.

If the peer has meanwhile shown which answer it got, the msg1 is an ordinary copy and is discarded. It has
shown it in the first case when the node has heard from it, in the second when the candidate is installed,
and in the third when the pending session is in use. A restart or redial that was put off in the second case
MAY instead be treated as new.

- The 2.5 s are counted from when this msg1 was first put off, not from the other answer. Someone with
  several recorded msg1 could otherwise keep the other answer young and the real peer out.
- While the candidate it holds is less than 1 s old, a node MAY discard a restart or redial without putting
  it off.
- How many msg1 a node remembers in this way is its own choice, and so is how long, but it should be as long
  as an attempt can last.

The 2.5 s are chosen to fit the usual resends, at about 1 and 3 s. The first comes too early to tell
anything. At the second, a peer that got the answer has long sent something, unless the way there and back
takes more than three seconds.

### 10.6 Where the answer goes

| Answer to | Is sent |
| --------- | ------- |
| A new peer, a replacement, a restart, a redial | To the address the msg1 came from |
| A rekey, or a resend of the msg1 that set up the link | On the link, to the peer's current address |

The second row is a MUST. A replayed msg1 can come from anywhere, and the answer must not go there. In the
first row there is no other way: the peer may no longer be reachable on the link, or there is none yet.
There is one exception to the second row. If the connection of the link is gone, the node MAY send the
answer on the connection on which the msg1 came, if that is on the same transport.

### 10.7 What to remember

To recognize a msg1 that it has answered, a node MUST keep it, with the msg2, for each of these:

- the msg1 with which the peer set up the link, for as long as the link lasts;
- the msg1 of a rekey, for as long as the session it gave is pending;
- the msg1 of a candidate, for as long as the node holds it.

A node MAY remember others from its peers that it has answered or refused, so that it can discard copies of
them. Which, and for how long, is its own choice. It recognizes a copy by the last 32 bytes of the ephemeral
key, at offset 9. Everything before them can be changed, and the msg1 still decrypts (Section 4.2). The
price is that a peer whose msg1 was refused gets no answer to its resends either. Its next attempt has a new
ephemeral key.

## 11. When both sides dial

Two nodes that find each other at the same moment both dial. Each answers the other, and there are two
handshakes where there should be one link. Two would split the traffic, and the protocols above would keep
everything about that neighbor twice. Both sides have to choose the same one, without asking each other.

### 11.1 Which one stays

The case arises when a dial of a node completes, with a msg2, and the node already has a link to that peer
from another handshake. If the msg2 has the epoch it knows, the node MUST choose:

- **The peer dialed the link it has.** The dials crossed. The node with the smaller node address keeps its
  own handshake, and the node with the larger keeps the peer's. Both thus keep the one that the smaller node
  started.
- **This node dialed the link it has**, too. It has dialed twice. It takes the one that has just completed,
  whatever the addresses, because by answering the peer has already moved to it, or will with this node's
  next frame.

A node that keeps its new handshake moves the peer there:

- the session, the indices, the transport and the address of the peer become those of the new handshake;
- the old session is discarded, with any pending or previous one;
- the new session takes over the K-bit of the old one, and its time goes on (Section 5.5). The age of the
  link goes on as well.
- For Section 10, the link was now set up at the address the node dialed. The msg1 with which the peer had
  set up the old one, and the answer to it, are still remembered as those of the link.

The handshake that is not kept is dropped, together with its connection if no other link uses that. The node
MUST NOT send a `Disconnect` for it. The peer drops the same one.

Often this case does not arise at all. If one handshake completes before the other node's msg1 arrives, that
msg1 comes from a peer whose link works, and Section 10.4 refuses it. If it came off the link, it is a
redial and may be answered as a candidate. The peer then chooses by the rule above.

**When a link no longer counts as dialed by this node.** The second case above rests on who set up the link.
Two events change that, and from then on the peer counts as the one who did:

- the node changed the link to the session of a peer's redial that did not move (Section 10.3);
- the peer started a rekey over a new connection, because that of the link had closed, and the node has
  changed over to it.

### 11.2 When the msg2 shows a restart

If the msg2 of the dial has another epoch than the one the node knows, the peer has restarted, and the link
the node has is worthless. It MUST drop it and install the peer from its new handshake, whatever the
addresses. If it also holds a candidate for the restarted peer, see below.

### 11.3 A candidate that crosses

A node can hold a candidate (Section 10.3) and at the same time dial that peer itself. The msg1 of the
candidate and its own then cross, although there is an old link as well. Here too, the handshake of the node
with the smaller address stays.

**A redial.** Two nodes that have a link may both dial again, and each may answer the other with a
candidate. If each then moves to its own dial when the msg2 arrives (Section 11.1), each would move to the
other's at the first frame. They would have swapped, and again have different sessions. So the two have
crossed if the node already held the candidate when it moved the peer to its own dial. They have also
crossed if it answered the redial after the move, before any frame from the peer had arrived, and soon
enough that the peer could still hold a candidate for this node's dial. The recommended limit is 30 s after
the move. When a frame then proves the candidate:

- the node with the smaller address MUST keep its own dial and drop the candidate;
- the node with the larger installs the candidate.

**A restart.** Suppose the node holds a candidate for a restarted peer and has sent its msg2, and its own
dial completes with a msg2 that has the same new epoch:

- the node with the smaller address keeps its own dial, as in Section 11.2, and drops the candidate, at the
  latest when a frame arrives under it;
- the node with the larger drops its own dial and installs the candidate at once, without waiting for a
  frame. The msg2 has shown that the peer has restarted.

This is the one case in which a candidate takes the place of a link without a frame. If the epochs differ,
or the candidate's msg2 was never sent, Section 11.2 applies.

### 11.4 Paths opened through NAT

Nodes behind address translators can open a path to each other with the help of Nostr (FRC-1601). When a
node gets such a path while it is dialing that same peer, it SHOULD dial over the new path too, since it
cannot know whether its other attempt will succeed. If its address is the smaller, it MAY give up the other
attempt. If it is the larger, it goes on with both. Section 11.1 says which handshake stays.

### 11.5 When the two sides do not agree

These rules decide on what each side has seen. When a message is very late, the two may have seen different
things and end up with different sessions, or with the same session at different addresses. For example:

- A node dials a peer twice. The second msg1 arrives more than 1 s after the peer set up the link from the
  first, and the peer, which has heard nothing yet, takes it as a replacement. But the node reads the answer
  to the second dial before that to the first.
- The dials of two nodes cross, and one msg1 is on its way for 15 s or more after the last frame. The
  smaller node takes it as a replacement, while the larger keeps the session it has.
- A peer restarts. A rekey msg1 for its old link reaches it more than 1 s after it has set up a new one, on
  which it has heard nothing, and takes it as a replacement. The sender is no longer waiting for an answer.
- A node dials over two transports. It takes the second session but stays at the first address, and its
  first frames are all lost. The peer has the node at the second address, but the node then closes that
  connection.
- A peer restarts while its last msg2 from before is still on its way. The node has already set up a link
  with the restarted peer. The old msg2 has another epoch, and the node takes that for a restart.
- The way there and back takes more than about 3 s, or two answers are lost. A msg1 that was put off is then
  answered (Section 10.5), although the peer did get the first answer, only late.
- A restarted peer has already given up its dial when the larger node installs the candidate for it (Section
  11.3).
- Both nodes dial at the same time although they still have a link, and it is old enough for a rekey. Each
  takes the msg1 of the other for a rekey, and may then move to its own dial.

In all of these, at least one side no longer hears the other. It drops the peer after its time (Section
8.2), and the next dial sets things right. An implementation does not have to prevent them.

Two processes that run with the same node key have the same node address, and none of these rules can choose
between them. A node SHOULD NOT dial its own node address, or answer a msg1 that carries it.

## 12. What FMP tells the protocols above it

The protocols that FMP carries have to know when a peer comes and goes. A new peer has to be told this
node's place in the tree, for example, and what a lost peer has said is no longer true. FMP reports these
events for each peer:

| Event | When | What it means |
| ----- | ---- | ------------- |
| Established | A peer was installed | It knows nothing yet |
| Lost | A peer was dropped | What it said is void |
| Restarted | A rekey showed that the peer has restarted (Section 9.6) | It has forgotten everything, but the link is there |
| Switched | One of two handshakes was dropped, or a redial replaced the link or its session (Sections 10.3 and 11) | The last messages may not have arrived, and a peer that had lost its side of the link may have lost what it was told |

- Any other restart, and a replacement, is reported as lost and then established.
- A rekey is not reported. The peer stays the same, and only the keys change. But either node may have lost
  the link without the other knowing, and set it up again in a way that looks like a rekey. So the protocols
  above have to treat every completed rekey as a moment at which the peer may have forgotten what it was
  told, whichever of the two began it (FRC-1401, FRC-1402).
- Dropping a candidate is not reported either. The link stays as it is.

What each protocol does then is specified there (FRC-1202, FRC-1401, FRC-1402, FRC-1403, FRC-1501). FMP also
gives the measurement protocol the counter, the timestamp and the flags of each frame of the current
session. In a rekey a part of the measurement starts anew (FRC-1202).

## 13. Conformance

Every FIPS version 1 implementation has to conform to this document, all of it, on every transport it has.

Much is left to each node, and the text says where: whom it dials and accepts, its limits, its timers within
the bounds given, whether it starts rekeys, whether it answers a redial as a candidate or discards it.
Nobody may rely on another node choosing the same. Answering a rekey is not a choice.

Appendix A lists the values that bind every node.

## 14. Security considerations

### 14.1 What the encryption gives

Someone who listens on a link learns nothing from the frames but what Section 15 lists. A frame that was
changed, repeated or made up is discarded. If the keys of one session become known, only that session can be
read, since each rekey makes new ones from new ephemeral keys. A link on which nobody ever starts a rekey
keeps its keys for as long as it lasts.

Someone who watches the link, and whose copy of a packet arrives before the packet itself, can disturb it,
though not read or forge anything:

- If they send on a frame from their own address, it is a good frame, and the node sends to them until the
  next one arrives from the real address (Section 8.3).
- If they send on a msg2 with another `sender_idx`, which nothing protects (Section 4.2), the initiator
  takes it, and from then on writes an index that the responder does not have. The responder hears nothing
  more, and the link ends. That can happen in a rekey as well.

This protection is for one hop. Every node on the way decrypts a `SessionDatagram` and can change what FMP
reads in it. It can set or remove `CE`, or write any `path_mtu`. It could also just drop the datagram.
FRC-1501 protects the content, and says what a sender does with a path MTU that may be false.

### 14.2 A stolen node key

Whoever has the secret key of a node can pose as that node to everyone. In version 1 they can also do the
reverse: link to that node and pose as anyone else. All the secrets that should prove who the initiator is
can be computed from the responder's secret key as well. Standard Noise mixes in one more that would prevent
this, and version 1 does not have it (Section 4.2). So the responder knows this: whoever made this msg1 has
the secret key it claims, or mine. The remedy is to give a node whose key may have been stolen a new one.

### 14.3 Replayed msg1

Anyone who has recorded a msg1 can send it again, from any address, at any time. It decrypts, but whoever
sends it cannot go on, since they do not have the ephemeral key. A copy of a msg1 that the node remembers
from a peer it has (Section 10.7) changes nothing. What any other can achieve depends on what the responder
has. More than one row can apply:

| The peer it names | What the replay does |
| ----------------- | -------------------- |
| Is not a peer | Sets up a link on which nothing ever comes. It takes up room until it is dead, and the node sends a msg2 and its first messages to the address the replay came from. The refusal of Section 7.2 does not stop someone who sends the same one again and again. If it is a copy of the msg1 the peer is sending now, and arrives first, the peer's own is answered at the wrong address, and that dial fails. A dial of the node itself can fail too: if it was already on its way, and the node has the larger address, it keeps the replayed handshake and drops its own |
| Has set up a link, but not yet sent anything | Can replace that link after 1 s. If it comes just before the peer's own msg1, that one is put off, and answered at a resend about 3 s later. Several recorded msg1 can hold a peer up longer, and lead to a refusal as in Section 7.2 |
| Is a peer, and the link works | Nothing to the link. It can make a candidate, and draws a msg2 for each copy |
| Is a peer that has been silent for 15 s or more | Can replace the link, if that is not old enough for a rekey and the node does not answer the replay as a candidate |
| Is a peer, and the link is old enough for a rekey | If the replay seems to come from the peer's address, or comes over a new connection when that of the link is gone, it is answered as a rekey. The peer never uses that session. Until the node discards it, after 120 s or a little more, it answers no real rekey. Traffic goes on under the old keys |

While a candidate is there because of a replay, a real restart or redial may have to wait for a later resend
or dial. So may a rekey or a replacement that comes within 2.5 s after it.

In one case a candidate that comes from a replay takes the place of a link. A peer has restarted, somebody
has recorded its new msg1 and sends it from elsewhere, and this node, which has the larger address,
completes its own dial to the peer just then. The candidate is then installed without a frame (Section
11.3), with the address of the replay. Something similar can happen to a link that the peer has set up and
not yet used, which a msg1 can replace directly. The link then carries nothing until the next dial or until
it is dead. No key becomes known.

### 14.4 Floods

- Decrypting a msg1 costs the node two Diffie-Hellman calculations, before it knows who sent it. That is why
  it can limit how many it looks at (Section 7.2). Real ones have to compete with the flood, so a node does
  well to have a separate limit for msg1 from addresses it knows.
- A msg1 decrypts only if whoever made it knew the node's public key. Any other gets no answer, with one
  exception: a msg2 that could not be sent before (Section 7.3). It does not depend on the msg1 that draws
  it, so it tells nothing about the key.
- A msg2 is smaller than the msg1 it answers, so by itself it does not make a flood larger. But someone who
  replays a msg1 from a forged address also has the first messages of a new link sent there, which together
  are more than the msg1. The limits of Section 7.2 and the time after which a link is dead bound that.
- Anyone can make many keys and set up a link with each, if the node accepts strangers. Only the limit on
  the number of peers helps.
- A forged address can make a msg1 look like one from a peer. That gets it past the question whether the
  transport accepts links, and no further, because it then has to name that peer.

### 14.5 Common mistakes

- Using a Noise library as it is. It adds the hash as additional data, and has the other calculation in msg2
  (Section 4.2).
- Counting the header and the tag in the `payload_len` of a frame (Section 3).
- Discarding a frame because of a flag that is not assigned (Section 5.4).
- Marking a counter as seen before the frame has decrypted (Section 5.3).
- Dropping a peer because many frames did not decrypt (Section 2).
- Answering a rekey, or a resend of the msg1 that set up the link, at the address it came from (Section
  10.6).
- Answering a msg1 that did not come on the link as a rekey (Section 10.2).
- Installing a candidate, or dropping the link for it, before a frame has arrived under it (Section 10.3).
- Changing over to a new session because the K-bit changed (Section 9.4).
- Measuring times with a clock that can be set. If it jumps forward, a link that works looks silent, and a
  replay can replace it.
- Subtracting something from a path MTU, or taking the link a datagram came from instead of the one it goes
  to (Section 6.3).

## 15. Privacy considerations

**Someone who listens on a link** sees that two addresses exchange frames, how many, how large and when.
They see the session indices, the counters and the flags, and can follow a session, notice a rekey, and
measure the round trip with the spin bit. A heartbeat can be recognized by its length. They do not see who
the two nodes are, because the node keys are never sent unencrypted. Only someone who later steals the
responder's key can read in a recorded msg1 who dialed. Bluetooth is different: there, the transport itself
shows both keys (FRC-1301).

**Someone who tries to reach a node** and has neither its public key nor a recorded msg1 to it gets no
answer from FMP. On a datagram transport they do not learn that a node is there. Someone who knows the key
and is accepted learns that this node is at this address.

**A refusal is silent**, so the one who was refused is not told that, or why. On a stream transport the way
the connection is closed, and when, can still hint at it.

**The peer** learns the node's public key, its startup epoch, and so when it has restarted, how long the
current session has been in use, and the reason in a `Disconnect`.

**The nodes on the way** see the node addresses of both ends of every datagram they forward, and the path
MTU, which can tell something about the links before them: 1,497 bytes suggests an Ethernet. FRC-1501 says
what else they can read.

## 16. Registries

This document creates four registries. The registry page has their current content and the rules that apply
to all of them. The policy of each is FRC Required.

### 16.1 FMP message types

- **What the values identify**: the message in a frame, by the `type` byte (`u8`, Section 5.5).
- **Unknown values**: the receiver discards the message and keeps the link (Section 6.1), so types can be
  added.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x00` | `SessionDatagram` | Section 6.2 |
| `0x01` | `SenderReport` | FRC-1202 |
| `0x02` | `ReceiverReport` | FRC-1202 |
| `0x10` | `TreeAnnounce` | FRC-1401 |
| `0x20` | `FilterAnnounce` | FRC-1402 |
| `0x30` | `LookupRequest` | FRC-1403 |
| `0x31` | `LookupResponse` | FRC-1403 |
| `0x50` | `Disconnect` | Section 6.4 |
| `0x51` | `Heartbeat` | Section 8.1 |
| `0x52` | `PathProbe` | FRC-1203 |
| `0x53` | `PathAck` | FRC-1203 |
| `0x54` | `PathClose` | FRC-1203 |

### 16.2 FMP frame flags

- **What the values identify**: a bit in the `flags` byte of a frame (bits 0 to 7 of a `u8`, Section 5.4).
- **Unknown values**: the receiver ignores the bit, so flags can be added.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| Bit 0 | `KEY_EPOCH` | Sections 5.4 and 9.4 |
| Bit 1 | `CE` | Section 5.4 |
| Bit 2 | `SP` | Section 5.4, FRC-1202 |

### 16.3 FMP disconnect reasons

- **What the values identify**: why a link was ended, in the `reason` byte of a `Disconnect` (`u8`, Section
  6.4).
- **Unknown values**: the receiver treats the reason as Other, so reasons can be added.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x00` | Shutdown | Section 6.4 |
| `0x01` | Restart | Section 6.4 |
| `0x02` | ProtocolError | Section 6.4 |
| `0x03` | TransportFailure | Section 6.4 |
| `0x04` | ResourceExhaustion | Section 6.4 |
| `0x05` | SecurityViolation | Section 6.4 |
| `0x06` | ConfigurationChange | Section 6.4 |
| `0x07` | Timeout | Section 6.4 |
| `0xFF` | Other | Section 6.4 |

### 16.4 FMP versions and phases

- **What the values identify**: the version and the kind of a packet, in the high and the low four bits of
  its first byte (Section 3).
- **Unknown values**: the packet is discarded, and on a stream transport the connection is closed. A new
  phase or version therefore does not work with nodes that do not know it.
- A new pair of values must not make a packet on UDP start with one of the reserved UDP prefixes (FRC-1301).
  They begin with `0x4E`, which would be version 4, phase `0xE`.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| Version `0x0` | FMP version 1 | Section 3 |
| Phase `0x0` | Frame | Section 5 |
| Phase `0x1` | msg1 | Section 4.3 |
| Phase `0x2` | msg2 | Section 4.4 |

## 17. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1101, "Identity and Addressing Version 1", for the keys, their checks and `dh`.
- FRC-1301, "Transports Version 1".
- [FIPS180-4] "Secure Hash Standard (SHS)", FIPS PUB 180-4, for SHA-256.
- [RFC5869] "HMAC-based Extract-and-Expand Key Derivation Function (HKDF)", RFC 5869.
- [RFC8439] "ChaCha20 and Poly1305 for IETF Protocols", RFC 8439.

For context:

- FRC-1202, "Metrics Measurement Protocol Version 1".
- FRC-1203, "FIPS Multipath Version 1", for links with several paths.
- FRC-1401, "Spanning Tree Protocol Version 1".
- FRC-1402, "Bloom Filter Reachability Version 1".
- FRC-1403, "Mesh Lookup Version 1".
- FRC-1404, "Mesh Forwarding Version 1".
- FRC-1501, "FIPS Session Protocol Version 1".
- FRC-1601, "Nostr Rendezvous Version 1".
- [BIP340] "Schnorr Signatures for secp256k1", Bitcoin Improvement Proposal 340, for two keys in Appendix B.
- [NOISE] "The Noise Protocol Framework", Revision 34.
- [RFC6479] "IPsec Anti-Replay Algorithm without Bit Shifting", RFC 6479.

## Appendix A. Values

Fixed values are the same for every node. A bound limits what a node may choose for itself.

| Value | What it is | Kind |
| ----- | ---------- | ---- |
| 114, 69 bytes | Length of msg1 and msg2 (Section 3) | Fixed |
| 65503 bytes | Largest `payload_len` of a frame on a stream (Section 3.1) | Fixed |
| `0xFFFF` | Path MTU not known yet (Section 6.3) | Fixed |
| 2 attempts, 6 msg1 | Most to one IP address from mDNS, and in one such attempt, for nodes that are not configured (Section 7.1) | Bound |
| 10 s | Longest time between heartbeats (Section 8.1) | Bound, recommended |
| 30 s | Least silence after which a link is dead (Section 8.2) | Bound |
| 31 s | Longest attempt at a rekey (Section 9.2) | Bound |
| 1 s | Longest time until the initiator of a rekey changes over (Section 9.4) | Bound |
| 120 s | Least time the responder keeps a pending session (Section 9.3) | Bound |
| 120 s | Least time the initiator keeps the previous session if it hears nothing under the new one (Section 9.5) | Bound |
| 30 s | Age of a link from which a msg1 can be a rekey (Section 10.1) | Fixed |
| 10 to 30 s | Age of the current session from which a msg1 can be a rekey (Section 10.1) | Bound |
| 1 s | Least age of a link not heard from before a restart or replacement is allowed (Section 10.4) | Bound |
| 15 s | Least silence before a link heard from is given up, and most time a restart or replacement is refused (Section 10.4) | Bound |
| 2.5 s | How long a msg1 is put off (Section 10.5) | Bound, recommended |
| 30 s | How long after a move a redial can still have crossed it (Section 11.3) | Bound, recommended |
| 30 s | Least time a candidate is kept that no frame has proved (Section 10.3) | Bound, recommended |

## Appendix B. Test vectors

With these an implementation can check the calculation of Section 4.2, the layout of msg1 and msg2, and the
frame with its encryption. The ephemeral keys are small numbers, so that the results are easy to reproduce.
A real one is random and used once. Secret keys are written with the most significant byte first.

### B.1 The same in both

| Quantity | Value |
| -------- | ----- |
| Secret key of `e_i` | `0000000000000000000000000000000000000000000000000000000000000007` |
| `e_i` | `025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bc` |
| Secret key of `e_r` | `0000000000000000000000000000000000000000000000000000000000000008` |
| `e_r` | `022f01e5e15cca351daff3843fb70f3c2f0a1bdd05e5af888a67784ef3e10a2a01` |
| `epoch_i` | `0102030405060708` |
| `epoch_r` | `1112131415161718` |
| `sender_idx` of msg1 | `0x11223344`, sent as `44332211` |
| `sender_idx` of msg2 | `0x55667788`, sent as `88776655` |
| `ck` at the start | `15bea16f93969bcae868e128bcbdc110b1d88a5306b367632171a9aaaad3f533` |

After the handshake three frames are sent:

1. From the initiator, a `Heartbeat` with timestamp 100 ms and counter 0. It is `6400000051` before
   encryption.
2. From the initiator, a `SessionDatagram` that it forwards, with `CE` set, timestamp 250 ms and counter 1.
   Its `ttl` is 63, `path_mtu` 1280, `src_addr` sixteen bytes `aa`, `dest_addr` sixteen bytes `bb`, and the
   payload `deadbeef`. These are 44 bytes before encryption:
   `fa000000003f0005aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaabbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbdeadbeef`.
3. From the responder, a `Heartbeat` with timestamp 0 and counter 0, which is `0000000051`.

| Frame | Header | Nonce |
| ----- | ------ | ----- |
| 1 | `00000500887766550000000000000000` | `000000000000000000000000` |
| 2 | `00022c00887766550100000000000000` | `000000000100000000000000` |
| 3 | `00000500443322110000000000000000` | `000000000000000000000000` |

### B.2 First handshake

The initiator has the key of test vector 1 of [BIP340]. The Y coordinate of the responder's key is odd.

| Quantity | Value |
| -------- | ----- |
| Secret key of `s_i` | `b7e151628aed2a6abf7158809cf4f3c762e7160f38b4da56a784d9045190cfef` |
| `s_i` | `02dff1d77f2a671c5f36183726db2341be58feae1da2deced843240f7b502ba659` |
| Secret key of `s_r` | `0000000000000000000000000000000000000000000000000000000000000006` |
| `s_r` | `03fff97bd5755eeea420453a14355235d382f6472f8568a18b2f057a1460297556` |
| `dh(e_i, s_r)` | `0dd2f8b5d4441096df93d37f92c279305a2a314696540f64af8087b51e00a1a5` |
| `dh(s_i, s_r)` | `9145a694d5311bf62ef50137a7357d16202812d4ac00e41784cd5862f88f912d` |
| `dh(e_i, e_r)` | `8c6c3d07f159b066522a2174fc6862d753faa2a8cc2d7dde10e1c50dbabef504` |
| `ck` after msg1 | `b51660f149fc28f3491db31ff470626ceac9b343fe8847402e41e4b05a96392c` |
| `ck` after msg2 | `4748f13d5cdbe0740136cbb6f54a51355abe4e0afece3011d44368f4bdf58fc4` |
| `k_1` | `79ad81069396a8911d23e34cf35b7b8c03621e9dc0b070fcc37a77093395460d` |
| `k_2` | `89321aa92eef1e6803289bc417b1697bed8dd3448134585606cfa9a71906b884` |
| msg1 | `01006e0044332211025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bcec1de19e71784c2e73c23950b542e7df253f619d816bc8bb480ac2f1f0994754f4565fb59f8f1e034cf487fae83c161c93acce0deb261f333a65e09998726fac59a372b0257a52e0e6` |
| msg2 | `020041008877665544332211022f01e5e15cca351daff3843fb70f3c2f0a1bdd05e5af888a67784ef3e10a2a01ec2d66bbe89f9078fa97677963dcc6b088833e602c454143` |
| Frame 1 | `00000500887766550000000000000000c2c59506b903b42efa37a1bdb471c9d424af25183a` |
| Frame 2 | `00022c008877665501000000000000008123041a61ad78b9bc86539a81ce434efb15c76702e3c0092b91d8c0f9e313484f6b924eec69c373421a72ccff2dafbf8b8d7033814cea29089a3218` |
| Frame 3 | `000005004433221100000000000000005f31ad353b801cbb073f8182b7304716fbf61c437e` |

### B.3 Second handshake

The Y coordinate of the initiator's key is odd, and the encrypted static key in msg1 starts with `0x03`. The
responder has the key of test vector 0 of [BIP340].

| Quantity | Value |
| -------- | ----- |
| Secret key of `s_i` | `0000000000000000000000000000000000000000000000000000000000000006` |
| `s_i` | `03fff97bd5755eeea420453a14355235d382f6472f8568a18b2f057a1460297556` |
| Secret key of `s_r` | `0000000000000000000000000000000000000000000000000000000000000003` |
| `s_r` | `02f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` |
| `dh(e_i, s_r)` | `cebfe05522b886256698f6c54848aacc3aa4ac681325402d6efab78105f6a833` |
| `dh(s_i, s_r)` | `947f47975827b2202a03e9f9897de6128d37dee6fcafcfb1e20fbf2842a12f08` |
| `dh(e_i, e_r)` | `8c6c3d07f159b066522a2174fc6862d753faa2a8cc2d7dde10e1c50dbabef504` |
| `ck` after msg1 | `322731351aa59d6ee448f2c767514e33f25ffae55a2ce17ee041d75f4015fe82` |
| `ck` after msg2 | `83bf61c21934828efa424c908f5866aee95e79be094d82ada32b10888a15021a` |
| `k_1` | `9348231f56af50229bb877e91b0b34b0c4a6e71b1165372881a2d634e0e31b95` |
| `k_2` | `9e2f0420173f1e410e840500bdf0a26b8917954e2773700f0c649ffc5c234a1b` |
| msg1 | `01006e0044332211025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bc16f806bd5f9d5c6d78b8ecd2d3a618b9cea9d97d09d64da6329e618063e05fcfcfc39707fe81f8fb8aef7c9b76ae2e0269bfeb44318f38e9e5fefca6d73be75afd173cf3e780336e88` |
| msg2 | `020041008877665544332211022f01e5e15cca351daff3843fb70f3c2f0a1bdd05e5af888a67784ef3e10a2a015259b6f600b4581506956604db724f974c013b188e6a9425` |
| Frame 1 | `000005008877665500000000000000006e49afa859bac46371c89ca85813774fccc1240e88` |
| Frame 2 | `00022c008877665501000000000000006603aa9fb1c4c3bbb823a050c88d1f09a337e8107ff8c063e19b6528a0869176a8c2862ca06afddd2859f1eb3a93fc64e408f79b1a77d98318f910c1` |
| Frame 3 | `000005004433221100000000000000001531fa9186e29f8fb8ad550068886303d23c5d75a3` |

A sender may also write the other first byte in the encrypted static key. The msg1 then differs in the 49
bytes from offset 41, and everything else stays the same.
