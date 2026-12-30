---
FRC: "1501"
Title: FIPS Session Protocol Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

The FIPS Session Protocol (FSP) protects what two nodes send each other across the mesh. The two set up a
*session*, in which everything is encrypted from one end to the other, so that the nodes in between can pass
it on but not read it. This document specifies how a session is set up, how its keys are changed while it is
in use, how it ends, and how data finds its service at the other end. It also specifies what the two ends
and the nodes in between tell each other so that the way is found.

## 1. Overview

Each link of the mesh is encrypted by the FIPS Mesh Protocol (FMP, FRC-1201). But every node on the way
decrypts what comes over one link and encrypts it again for the next, so it could read everything. A session
is a second layer of encryption inside, and only its two ends have the keys:

```text
      A ------------ P ------------ R ------------ B
      |==== link ====|==== link ====|==== link ====|     each hop, FRC-1201
      |............... session ....................|     end to end, this document
```

The two ends know each other by their node keys (FRC-1101). It makes no difference whether they are
neighbors or far apart.

### 1.1 The life of a session

1. A has data for B, and has B's public key. If it does not know where B is in the spanning tree of the mesh
   (FRC-1401), it looks it up (FRC-1403).
2. A and B exchange three messages, the *handshake*: `SessionSetup`, `SessionAck` and `SessionMsg3`. Each
   then knows for certain who the other is, and they have common keys.
3. They send each other encrypted messages. Data goes from *port* to port, so that many services can share
   one session.
4. Every two minutes or so they make new keys by another handshake, a *rekey*, while the data goes on
   (Section 7).
5. If no data has been sent for a while, each end forgets the session. Nothing is sent to end it.

A session has two ends and no more, and there is only one between two nodes.

### 1.2 What the nodes in between do

They pass the messages on, each to a neighbor that is closer in the tree to the destination (FRC-1404). For
that they need to know where the two ends are. So the first messages of a session contain the *coordinates*
of both ends, unencrypted, and every node on the way remembers them (Section 10). If a node cannot pass a
message on, it sends a *signal* back to say why (Section 11).

### 1.3 Terms

| Term | Meaning |
| ---- | ------- |
| Peer | The other end of a session. In FRC-1201 it is the other end of a link. Where that is meant, this document says *neighbor* |
| Datagram | A `SessionDatagram` (FRC-1201), the envelope of every message here. It has the node addresses of its sender and its destination |
| Coordinate | The place of a node in the tree (FRC-1401): the node addresses from the node up to the root |
| Cache | The coordinate cache (FRC-1404), where a node remembers the coordinates of others. *Hint* (a coordinate that nothing proves), *verified*, *fresh*, *to remove* and *to demote* an entry are defined there |
| Keys | One set of keys from one handshake: a key for each direction, with a counter and a replay window |
| Initiator, responder | The node that sends the `SessionSetup`, and the one that answers |
| Attempt | A handshake that the node has started itself and that has not been answered yet. After that it is *unconfirmed* (Section 6.1) |
| Candidate | A handshake that the peer has started and the node has answered, but that is not complete |
| To establish a session | To complete its first handshake |
| Smaller, larger node | Of the two ends, the one with the smaller or larger node address, compared byte by byte, first byte first |

*To decrypt* a message always means that its tag was right as well. A message that does not decrypt proves
nothing.

All times are measured on a clock that only runs forward at a steady rate, as in FRC-1201. A time is over at
the moment it runs out, even if the node checks only now and then. Requirement words, data types and
notation are as in FRC-0002.

## 2. Rules for every session

- **One session for each peer.** A node MUST NOT have more than one session with a node address. It finds
  the session of a message by the `src_addr` of the datagram. The message itself has no number for it.
- **Everything is encrypted.** A node MUST NOT send data in any other way than in an encrypted message
  (Section 5). Only its first 12 bytes and its coordinates, the handshake and the signals can be read on the
  way.
- **The node key is the static key.** The two ends are known by their node keys and nothing else. A node
  MUST find the public key of a peer by all 16 bytes of its node address (FRC-1101).
- **What proves nothing changes nothing.** A message that does not decrypt, or whose unencrypted part breaks
  a rule of its form, MUST be silently discarded, and the session with all its times MUST stay as it was.
  The same goes for a message that does not fit the state of the session, such as a `SessionAck` that nobody
  waits for. Anyone can send a datagram with any `src_addr`. So a node MUST NOT end a session because
  messages do not decrypt, no matter how many. If the keys of the two ends really do not match any more, the
  rekey of Section 8.2 repairs it, since such messages do not count as hearing from the peer.
- **No answer to a stranger.** A node MUST NOT answer an encrypted message for a session that it does not
  have, or data for a port that nobody uses. The sender notices by itself (Section 8).

## 3. Messages

### 3.1 The first four bytes

Every message is the payload of a datagram and starts with four bytes that are not encrypted:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  |ver+pha| flags |  payload_len  |
      +-------+-------+---------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `ver+phase` | 0 | `u8` | The version in the high four bits, `0x0` for version 1. The phase in the low four |
| `flags` | 1 | `u8` | See below |
| `payload_len` | 2 | `u16le` | A length, see below |

The phase, and one flag, say what the message is:

| Phase | Message | Flags allowed | `payload_len` |
| ----- | ------- | ------------- | ------------- |
| `0x0`, `U` is 0 | Encrypted message (Section 5) | `CP`, `K` | The length before encryption, without the tag |
| `0x0`, `U` is 1 | Signal (Section 11) | `U` | The number of bytes after the first four |
| `0x1` | `SessionSetup` (Section 4.3) | None | The same |
| `0x2` | `SessionAck` (Section 4.4) | None | The same |
| `0x3` | `SessionMsg3` (Section 4.5) | None | The same |

| Bit | Name | Meaning |
| --- | ---- | ------- |
| 0 (`0x01`) | `CP` | The message contains coordinates (Section 5.1) |
| 1 (`0x02`) | `K` | Changes when the keys do (Section 7.8) |
| 2 (`0x04`) | `U` | The message is a signal |

A sender MUST set all other bits to 0. The node that a message is for MUST silently discard it if:

- it is shorter than four bytes, or its phase is not in the table;
- it has a flag that its row does not allow. Only `CP` and `K` in a signal MAY be ignored instead;
- `payload_len` is not what the row says;
- it is an encrypted message and the version is not `0x0`;
- it does not have the form given in its section. For a handshake message or a signal, that includes more
  bytes than the form has.

In a handshake message or a signal, it MAY ignore the version and go by the phase alone. A node on the way
does not have to check any of this.

### 3.2 Coordinates in a message

A coordinate is always in the short form of FRC-1401: a `count` (`u16le`), and then that many node
addresses, from the node itself up to the root. Where a coordinate is required, a `count` of 0 is an error.

## 4. The handshake

### 4.1 How it works

The handshake follows the Noise Protocol Framework [NOISE], in the pattern that Noise calls XK. Each side
has its node key, called the *static* key, and an *ephemeral* key, made for this handshake and thrown away
afterward. The two combine them in three Diffie-Hellman exchanges:

- The initiator has to know the responder's public key. It is never sent.
- The only key in the first message is an ephemeral one. So it does not prove who is calling.
- The answer can only be made by the responder, which proves who it is.
- The third message contains the initiator's public key, encrypted. That, and a third exchange, prove who
  the initiator is.

Nobody on the way learns either key from the handshake. And someone who steals a node key later cannot
decrypt what was recorded, since the ephemeral keys are gone. The price is a third message, and that the
responder has to answer before it knows whom.

**New keys every time.** Each side MUST make a new ephemeral key for each new handshake, also for a rekey,
and MUST NOT use it for another. The same message sent again contains the same one.

**Checking keys.** A node MUST check every public key in a handshake as FRC-1101 specifies before it uses
it, the encrypted one after decrypting it. It MUST check the public key of the peer before it sends the
first message. If a key in a message fails, the message counts as one that does not decrypt.

### 4.2 The calculation

It is made of the operations of FRC-1201. The name of the handshake is these 36 ASCII bytes:

```text
Noise_XK_secp256k1_ChaChaPoly_SHA256
```

`ck` is a 32-byte value that both sides carry along and that collects all secrets. `k` is a 32-byte key.

- **`dh(s, P)`** is the function of FRC-1101.
- **`mix(x)`** sets `ck` to the first 32 bytes, and `k` to the last 32 bytes, of the 64-byte output of HKDF
  [RFC5869] with SHA-256, salt `ck`, input `x` and empty info.
- **`seal(p)`** is `p` encrypted with ChaCha20-Poly1305 [RFC8439] under `k`, with no additional data. The
  result is 16 bytes longer, the ciphertext and then the tag. The nonce is four zero bytes and a number as a
  `u64le`: 0 for the first `seal` after a `mix`, and 1 for the second. In the link handshake there never is
  a second. Here there is one.
- **`split()`** gives the keys of the session: `k_1` is the first 32 bytes, and `k_2` the last 32, of the
  output of the same HKDF with salt `ck` and empty input.

`s_i` and `e_i` are the static and ephemeral keys of the initiator, `s_r` and `e_r` those of the responder.
As the first argument of `dh` the secret key is meant, elsewhere the public one, in the 33-byte compressed
form. Both sides start with `ck = SHA-256(name)`, and then:

| Message | Initiator | Responder | In the message |
| ------- | --------- | --------- | -------------- |
| `SessionSetup` | | | `e_i`, 33 bytes |
| | `mix(dh(e_i, s_r))` | `mix(dh(s_r, e_i))` | |
| `SessionAck` | | | `e_r`, 33 bytes |
| | `mix(dh(e_i, e_r))` | `mix(dh(e_r, e_i))` | |
| | | | `seal(epoch_r)`, 24 bytes, number 0 |
| `SessionMsg3` | | | `seal(s_i)`, 49 bytes, number 1 |
| | `mix(dh(s_i, e_r))` | `mix(dh(e_r, s_i))` | |
| | | | `seal(epoch_i)`, 24 bytes, number 0 |
| End | `split()` | `split()` | |

The initiator encrypts with `k_1` and the responder with `k_2`. `epoch_i` and `epoch_r` are the startup
epochs (Section 4.6). An implementation MUST arrive at the same bytes and keys, by any method. The encrypted
static key can differ in one way: its first byte may be `0x02` or `0x03`, as FRC-1101 allows, and a receiver
MUST take both as the same key.

As in FRC-1201, the hash that standard Noise keeps of everything sent is left out, because nothing that is
sent and no key depends on it. The first message of standard Noise has 16 bytes more at its end, the tag of
an empty content. This one does not.

### 4.3 SessionSetup

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x01  | 0x00  |  payload_len  |
      +-------+-------+---------------+
   4  | 0x00  |  src_coords           :
      +-------+-----------------------+
      :  dest_coords                  :
      +---------------+---------------+
      |      33       |  ephemeral    :
      +---------------+---------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `ver+phase`, `flags`, `payload_len` | 0 | | Section 3.1 |
| `setup_flags` | 4 | `u8` | `0`. The receiver MUST discard the message if it is not |
| `src_coords` | 5 | coordinate | That of the sender, required |
| `dest_coords` | | coordinate | That of the destination, required. Section 6.1 says what to do if it is not known |
| `noise_len` | | `u16le` | 33 |
| `ephemeral` | | `bytes[33]` | `e_i` |

With coordinates of `n` and `m` addresses it is `44 + 16 * (n + m)` bytes long.

### 4.4 SessionAck

It has the form of the `SessionSetup`, with the phase `0x2` and another end:

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `ver+phase`, `flags`, `payload_len` | 0 | | Section 3.1 |
| `ack_flags` | 4 | `u8` | `0`. The receiver MUST discard the message if it is not |
| `src_coords` | 5 | coordinate | That of the responder, required |
| `dest_coords` | | coordinate | The `src_coords` of the `SessionSetup` |
| `noise_len` | | `u16le` | 57 |
| `ephemeral` | | `bytes[33]` | `e_r` |
| `epoch` | | `bytes[24]` | `seal(epoch_r)` |

It is `68 + 16 * (n + m)` bytes long.

### 4.5 SessionMsg3

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `ver+phase`, `flags`, `payload_len` | 0 | | Section 3.1. `payload_len` is 76 |
| `msg3_flags` | 4 | `u8` | `0`. The receiver MUST discard the message if it is not |
| `noise_len` | 5 | `u16le` | 73 |
| `static` | 7 | `bytes[49]` | `seal(s_i)` |
| `epoch` | 56 | `bytes[24]` | `seal(epoch_i)` |

It is 80 bytes long and has no coordinates.

### 4.6 The startup epoch

The *startup epoch* is the 8-byte random value that a node makes each time it starts (FRC-1201). A node that
has restarted has lost its sessions, and the other end cannot see that. So each side MUST send its epoch in
every handshake. It SHOULD remember that of the peer from each handshake that completes, and compare it with
the next. If it is another one, the peer has restarted, and Section 8.1 applies.

## 5. Encrypted messages

### 5.1 Layout

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x00  | flags |  payload_len  |
      +-------+-------+---------------+
   4  :          counter (8)          :
      +-------------------------------+
  12  :  coordinates, if CP is 1      :
      +-------------------------------+
      :  encrypted content            :
      +-------------------------------+
      :  tag (16)                     :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `ver+phase`, `flags`, `payload_len` | 0 | | Section 3.1 |
| `counter` | 4 | `u64le` | The number of the message under these keys |
| `src_coords`, `dest_coords` | 12 | two coordinates | Only if `CP` is 1: that of the sender and that of the destination |
| content and tag | | `bytes[payload_len + 16]` | Encrypted, Section 5.3 |

A sender that sets `CP` MUST write both coordinates with at least one address each. A receiver takes a
`count` of 0 as "none".

The content is encrypted with ChaCha20-Poly1305 under the sender's key of Section 4.2. The first 12 bytes of
the message are the additional data. The nonce is four zero bytes and then the `counter` as in the message.
The coordinates are neither encrypted nor protected. Any node on the way can change them without being
noticed.

### 5.2 The counter

- It starts at 0 for each new set of keys, and goes up by one with each message. A sender MUST NOT use a
  value twice under one key, and MUST NOT use `2^64 - 1`.
- A receiver keeps a replay window for each set of keys, as FRC-1201 describes for a link. It MUST discard a
  message whose counter it has seen, or whose counter is too old for the window or is `2^64 - 1`. It MUST
  NOT mark a counter as seen before the message has decrypted under these keys, or a false message could
  keep out the real one with the same counter.

The size of the window is the node's own choice.

### 5.3 Inside a message

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  |           timestamp           |
      +-------+-------+---------------+
   4  | type  |iflags |  body         :
      +-------+-------+---------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `timestamp` | 0 | `u32le` | Milliseconds since the start of these keys (Section 7.8). It starts again at 0 after about 49.7 days |
| `type` | 4 | `u8` | The message type |
| `inner_flags` | 5 | `u8` | Bit 0 is the spin bit, `SP`. How it is set is the sender's choice (FRC-1202). All others are 0 |
| `body` | 6 | `bytes[rest]` | By the type |

| Type | Message | Body |
| ---- | ------- | ---- |
| `0x10` | `Data` | Section 5.4 |
| `0x11`, `0x12` | `SenderReport`, `ReceiverReport` | Measuring the way, FRC-1202 |
| `0x13` | `PathMtuNotification` | Section 12.2 |
| `0x14` | `CoordsWarmup` | Empty. It is sent for its coordinates, and as a sign during a rekey (Sections 7 and 10.2) |

The first six bytes are the *inner header*. It is valid if it is complete and no other inner flag is set. A
receiver MUST discard a message whose inner header is not valid, and one of a type that it does not know.
Each of these has decrypted all the same. It counts as a sign of the peer wherever this document speaks of
hearing from the peer, and for the keys (Section 7). One with an unknown type also counts for the
measurements (FRC-1202), and its coordinates and path MTU are used, so new types can be added. From one with
an inner header that is not valid, nothing is used.

### 5.4 Data and ports

A *port* is a number that says which service data is for, or comes from:

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `src_port` | 0 | `u16le` | The port of the service that sends |
| `dst_port` | 2 | `u16le` | The port of the service that the data is for |
| `data` | 4 | `bytes[rest]` | Belongs to the service |

The node hands the data to the service that uses `dst_port`, with `src_port`, to which an answer goes, and
the public key of the peer. For IPv6 it also passes on whether the datagram arrived with the congestion mark
`CE` (FRC-1201). If the body is shorter than four bytes, or no service uses the port, the node MUST silently
discard the message.

| Ports | For |
| ----- | --- |
| 0 to 255 | Protocols |
| 256 to 1023 | Standard services of FIPS, such as IPv6 on port 256 (FRC-1701) |
| 1024 to 49151 | Services with a fixed port that others know |
| 49152 to 65535 | Free for each node to give out, for example to a service that starts a conversation |

A node MUST NOT give a port below 1024 to a service other than the one it is assigned to (Section 16.6). A
receiver does not check the source port against this table.

Data is not repeated, put in order, or acknowledged. A service that needs that has to see to it.

## 6. Setting up a session

### 6.1 Starting

A node starts a session when it has data for a node with which it has none, or only a candidate, and no
attempt is under way. It needs the public key of that node and a next step toward it, that is, a neighbor to
send to (FRC-1404). If it has the key but no next step, it looks the node up first (FRC-1403). Without the
key it cannot start, and a lookup does not bring it. It comes from whoever names the destination, for
example by its npub (FRC-1101), or from an earlier session. What waits for the session is kept until it is
established. How much a node keeps, and for how long, is its own choice.

It sends a `SessionSetup`. As `dest_coords` it writes the coordinate that it has in its cache. If it has
none, it writes what the destination has announced, if that is a neighbor (FRC-1401), and otherwise its own,
since the field cannot be empty.

When a `SessionAck` arrives that decrypts, only the node with the right key can have made it. The initiator
then sends the `SessionMsg3`. The session is established, and it can send. It takes the responder's
coordinate as a hint (Section 10.3). If the `SessionAck` does not decrypt, the initiator MUST go on waiting
for the real one.

The initiator does not know yet if its `SessionMsg3` has arrived. Until a message from the peer decrypts
under the keys of this handshake, it is called *unconfirmed*. That also ends when the node stops waiting for
one (Sections 6.5 and 7.7).

### 6.2 Answering

A `SessionSetup` proves nothing. Anyone can make one and write any address as the sender. So the responder
answers it, but nothing else changes. It keeps the handshake as a *candidate*, with the `SessionSetup` and
the `SessionAck` that it has sent, under the `src_addr` of the datagram.

- It discards a candidate after a time of its choice, but MUST keep it for at least 40 s after the
  `SessionSetup` first arrived, unless this document says that it goes earlier. The last `SessionMsg3` that
  the initiator sends can come more than 31 s after the `SessionAck`.
- If the same `SessionSetup` comes again while the node has its candidate, recognized by its ephemeral key,
  it MUST NOT make a new answer. It sends the same `SessionAck` again, with the `src_coords` that have just
  come as `dest_coords`. It never sends one again by itself.
- A candidate MUST NOT end the node's own attempt, or hold it up for longer than the 5 s of Section 6.4.
- A node may have several candidates for one peer, since a false one must not keep out the real one. How
  many, and how many from one neighbor, is its own choice. If there is no room, it discards the new
  `SessionSetup`. As long as the session is not established, it SHOULD instead make room by giving up an old
  one from the neighbor that has sent the most, but not one younger than 5 s or the only one from its
  neighbor. So one neighbor cannot push out what has come over other links.

**Limits.** Each `SessionSetup` costs an ephemeral key, two Diffie-Hellman calculations and an answer. A
node SHOULD limit how many candidates it has in all, and how many `SessionSetup` it takes in a given time.
It SHOULD count that for each neighbor over whose link they came, and not by the `src_addr`, which anyone
can choose. One that is refused gets no answer. What strangers have used up of such a limit MUST NOT keep
the node from starting sessions of its own, or from rekeys with peers that it has a session with.

### 6.3 When the SessionMsg3 arrives

The node tries it with each candidate that it has for the peer, the newest first. If it decrypts with none,
the node MUST discard it and keep them all as they were.

If it decrypts with one, the node now knows who the initiator is. It MUST check that:

- the node address of this public key is the `src_addr` under which it keeps the candidate, in all 16 bytes;
- if it has started an attempt of its own, or already has a session with this peer, the key is the one that
  it has for the peer. Only the X coordinate counts.

If not, it MUST discard the candidate. Someone has proven a key of their own, but claimed the address of
another.

**Does it want this peer?** A node MAY refuse particular peers, for example by a list. It decides by the
public key that the `SessionMsg3` has just proven, or by its node address, all 16 bytes. It can only decide
now, since nothing before this message says who the initiator is. A node that refuses MUST discard the
candidate and send nothing: no `CoordsWarmup`, and no answer to a probe. To the initiator that is the same
as a `SessionMsg3` that was lost (Section 6.5). If the node has a session with this peer, it ends it as well
(Section 9).

If the checks pass and the node wants the peer, and Section 6.4 does not say otherwise, the node *takes* the
candidate. If the session was not established, it is now. The candidates whose `SessionSetup` came before
that one's are discarded. The node MUST at once send a `CoordsWarmup`, which confirms the handshake to the
initiator, and SHOULD answer probes as in Section 7.5, since to the initiator it may be a rekey.

Encrypted messages that arrive before the `SessionMsg3` cannot be decrypted, and are lost.

### 6.4 When both start at once

Both ends may start before either has heard from the other. Two sessions would come of it. The two nodes
have to agree on one, without asking each other, and without being misled by a false `SessionSetup`. That is
why nothing is decided when it arrives, but only when a `SessionMsg3` proves who the other is. The same
rules hold when both start a rekey.

**When a `SessionSetup` arrives** while the node has an attempt or an unconfirmed handshake of its own, it
answers it as in Section 6.2. There are two exceptions, both for the smaller node. It MUST silently discard
one with a new ephemeral key:

- for a time after it has started the first handshake itself, about 5 s, as long as that is not complete;
- while its own handshake is unconfirmed, also in a rekey. The peer would rely on an answer that this node
  will not stand by.

The larger node, for its part, sends no `SessionSetup` again in the first 5 s of its own first handshake
while it has a candidate. In most cases only one handshake is then left.

**When a `SessionMsg3` has passed the checks of Section 6.3**, the node MUST decide like this:

| Its own handshake | Smaller node | Larger node |
| ----------------- | ------------ | ----------- |
| Not answered yet | Gives it up and takes the candidate | The same |
| Unconfirmed | Keeps its own and discards the candidate | Gives up its own and takes the candidate |

So both arrive at the same handshake: that of the smaller node if both are complete, and otherwise the one
that is. If its own is not answered yet, the peer cannot have its keys. If the candidate shows that the peer
has restarted (Section 8.1), both nodes take it in every case.

If the keys that the larger node gives up are already its current ones, they become the previous keys, and
the change counts as a rekey for the `K` bit and the timestamp (Section 7.8). What it has already sent with
them can be lost.

**When the first message from the peer decrypts** and so confirms a first handshake, or one after a restart
(Section 8.1), the initiator discards its candidates. The larger node keeps those whose `SessionSetup` came
after its own handshake was complete. They can be rekeys of the peer.

### 6.5 Sending again

Any message can be lost.

- The initiator sends its `SessionSetup` again until it gets an answer or gives up. The ephemeral key stays
  the same, and the coordinates are those of the moment. Common is after 1, 3, 7 and 15 s.
- It sends its `SessionMsg3` again, the same bytes, until the handshake is confirmed. Common is after 1, 3,
  7, 15 and 31 s. If there is still nothing from the peer after the last one, it stops waiting and MUST
  start a rekey (Section 7), since the peer may not have the session. A node that never sends it again
  starts that rekey after about 30 s. In a rekey it sends it again only until it decides (Section 7.7).
- A message that could not be sent counts as sent. But if it is the first `SessionSetup` of a session, the
  node MAY give up at once.

How long the initiator waits for a `SessionAck` is its own choice, but more than 30 s makes no sense, since
the other side does not keep a candidate for long. When its attempt is over and it has no candidate either,
the session is forgotten.

## 7. Rekey

A key should not be used forever. In a rekey the two ends make new keys for their session by another
handshake with new ephemeral keys, while the data goes on. It has nothing to do with the rekeys of the links
(FRC-1201). The two ends stay the same: a rekey MUST be between the same two node keys.

### 7.1 How it goes

```text
      initiator                                responder
          | --------- SessionSetup ---------> |
          | <--------- SessionAck ----------- |
          | --------- SessionMsg3 ----------> |  changes over to the new keys
          | --- CoordsWarmup, new keys -----> |
          | <-- CoordsWarmup, new keys ------ |
          |  changes over                     |
          | ======== data, new keys ========> |  the change is complete
```

Neither may send for long what the other cannot decrypt. The responder can change over first, that is, send
only with the new keys from then on (Section 7.8). When it gets the `SessionMsg3`, it knows that the
initiator has them. The initiator waits until it hears the responder use them. Meanwhile each of them
accepts messages under the old keys as well as the new ones.

At most three sets of keys are there at one time. The node sends with the *current* ones. The *new* ones are
from a rekey that is complete on its side: a responder changes over to them at once, and an initiator keeps
them beside the current ones until it does. The *previous* ones were current before the last change.

### 7.2 When to start one

A node MUST start a rekey of an established session when:

- **The keys are old.** The time is its own choice, with a random part, so that not all of its sessions do
  it at once. Common is 120 s, up to 15 s more or less. Or it has sent many messages with them, such as
  65,536. A node may set one of these two so high that it never happens, but SHOULD NOT do so with both.
- **The peer is silent.** The node has sent `Data` since it last heard from the peer under the current keys,
  and it last heard from it longer ago than a time of its choice. Any message counts, also a `CoordsWarmup`.
  Common is 30 s, counted from the change of keys if nothing has come since. As long as nothing comes, that
  time is doubled with each rekey, up to that of the first point. Section 8.2 says what this is good for.
- **A handshake stays unconfirmed**: Section 6.5, and Sections 7.7 and 8.1.
- **The counter gets too high.** The node MUST start a rekey long before it reaches `2^64 - 1`, and MUST end
  the session rather than reach it. No honest session comes near it.

It MUST NOT start one:

- while it has another attempt or an unconfirmed handshake in the session;
- for about 10 s after it has changed its keys;
- for a time after it has taken a candidate of the peer, about 30 s, so that not both start again. This does
  not hold when the counter gets too high;
- for a time after an attempt that was not answered. It should wait longer after each one, with a random
  part, but only up to some seconds. This does not hold when the counter gets too high or a handshake has
  stayed unconfirmed;
- while there is no next step toward the peer. Then it starts as soon as there is one.

### 7.3 Asking for new keys

The initiator sends an ordinary `SessionSetup`, as in Section 6.1, and calculates with the public key it has
for the peer. Nothing in it says that it is a rekey. It goes on using the current keys.

It SHOULD send it again until it is answered, for example after about two round trips, but not less than 1
s, and then after longer times. If there is no answer after about 30 s, it gives up. The session goes on
with the current keys.

When a `SessionAck` decrypts, the initiator sends the `SessionMsg3` and has the new keys. Its handshake is
now unconfirmed. If the startup epoch of the peer has changed, Section 8.1 applies, and otherwise Section
7.6.

### 7.4 Answering

A `SessionSetup` from a peer with which a node has a session is a rekey. The node MUST answer it as in
Section 6.2, whether or not it has a rekey of its own under way, unless Section 6.4 forbids it or a limit of
Section 6.2 is reached. It never gives up a candidate to make room now, since the peer may already rely on
it.

### 7.5 The responder changes over

When the responder takes the candidate (Sections 6.3 and 6.4), it MUST change over to the new keys at once
(Section 7.8).

It does not know if the initiator has changed too. A `CoordsWarmup` under the new keys does not show it,
since the initiator sends those before it changes, as probes (Section 7.6). Anything else does. The
initiator, for its part, waits for a sign from the responder, and that can be lost. Until then the responder
SHOULD answer with a `CoordsWarmup` under the new keys, but not more than about once a second:

- each `CoordsWarmup` that it gets under the new keys;
- each message that it gets under the previous keys, for at least 41 s after the change. An initiator
  usually decides after 31 s (Section 7.7), and may keep its own previous keys for 10 s more.

It MAY go on answering `CoordsWarmup` in this way later. The initiator does not answer them, so this cannot
go back and forth.

### 7.6 The initiator changes over

As long as its handshake is unconfirmed, the initiator MUST go on sending everything but probes with the
current keys. It MUST change over when a message from the peer decrypts under the new keys.

To bring that about, it SHOULD send these with the `SessionMsg3`, and each time it sends that again:

- a *probe*: a `CoordsWarmup` under the new keys. The responder answers it. Some nodes in use today change
  over only when they get something under the new keys;
- a *keepalive*: a `CoordsWarmup` under the current keys. It shows the responder that these are still in
  use.

It SHOULD also send a keepalive alone whenever more than 4 s would pass without a message under the current
keys. Some nodes in use today give up keys that have not been used for 10 s.

### 7.7 If no sign comes

After a time of its choice the initiator MUST decide without a sign. Common is 31 s after the `SessionAck`.
It should not be longer, since the responder needs to answer for only 41 s (Section 7.5). What the initiator
does depends on what it has heard:

- **The peer still uses the current keys.** A message from it has decrypted under them, and came so long
  after the last probe that the probe would have had an effect. Two round trips are enough, but at least 1
  s. The `SessionMsg3` has not arrived, then. The node MUST discard the new keys and start another rekey at
  once.
- **Anything else.** The node cannot know. It MUST change over. This is called an *assumed* change, and from
  then on the handshake no longer counts as unconfirmed.

If it turns out that an assumed change was wrong, it is undone. That is the case when a message from the
peer decrypts under the previous keys before one has under the new ones. The node then MUST *go back*: the
previous keys are current again, with their counter as it was, and the new ones are unconfirmed again. It
sends a probe and a keepalive at once and after 1, 3 and 7 s. If a message then decrypts under the new keys,
it changes over again. If none does within a time, about 10 s, it MUST discard them and start another rekey.
It does not assume a second time.

If the node has already started its next rekey when such a message comes, it gives up that attempt and goes
back. If that rekey is already complete and unconfirmed, it does not go back, but the message counts for the
decision on it like one under the current keys.

The `SessionMsg3` may be due again so shortly before the decision that a probe could no longer have an
effect in time. A node MAY then leave out both the `SessionMsg3` and its probe, and send only a keepalive.
It MUST NOT leave out the probe alone, because the peer could then take a handshake that the node discards
at that moment.

### 7.8 Changing over

To *change over* means: the new keys become the current ones, and the node sends only with them. The current
ones become the previous ones. Previous keys that are still there from before are discarded. The age of the
keys counts from now.

**The node SHOULD send a `CoordsWarmup`** under the new keys at once, and a responder MUST (Section 6.3). It
SHOULD send another after 1 s and 3 s, unless the peer has shown by then that it uses them. From the
responder, it is the sign that the initiator waits for. The coordinates in it also help the nodes on the
way.

**Decrypting.** A message does not say which keys it belongs to. A node MUST try all keys that it has for
the session, the current, the new and the previous ones, before it discards it. The `K` bit can tell it
which to try first. But it MUST NOT discard a message, or change over, because of that bit. A counter that
has been seen under one set of keys can be new under another.

**The `K` bit** has one value for each set of keys, and a sender MUST set it in every encrypted message:

- 0 for the keys of the first handshake, and for those of one that shows that the peer has restarted.
- In a rekey, the responder takes the opposite of its current keys' bit.
- When the `SessionAck` comes, the initiator takes the opposite of the bit in the last message from the
  peer, so that both ends have the same bit for the same keys. A message under keys that were not current
  when it came does not count, unless it made the node change over. If there was none, it takes the opposite
  of its current keys' bit.

It helps people who examine the traffic, and saves work.

**The timestamp** in a message counts from the moment when the session was established, for the keys of the
first handshake. For those of a rekey it counts, at the responder, from its change, and at the initiator
from the `SessionAck`, since it already sends probes with them. If the peer has restarted, it counts from
the change.

**The previous keys** are still needed, because messages can be on their way, and because the peer may not
have changed yet. Unless it changes over again or the peer has restarted (Section 8.1), a node MUST keep
them until the peer has shown that it uses the new ones, or for at least 41 s if no sign comes. After a sign
it SHOULD keep them for about 10 s more. Without one it SHOULD discard them after some time, such as 120 s.
For a responder, a `CoordsWarmup` is no such sign (Section 7.5). What decrypts under them is used like any
other message, but SHOULD NOT be counted for the measurements (FRC-1202), a part of which starts anew with
each change and each going back.

**Candidates** that are still there are discarded with the change, except for these:

| The node has changed over because | It keeps |
| --------------------------------- | -------- |
| It has taken a candidate | Those whose `SessionSetup` came after that one's. The peer may have started again |
| It has heard the peer use the new keys | None |
| It has assumed it, or a `SessionAck` has shown that the peer has restarted | All, if it is the larger node. The peer may rely on them |

If a `SessionAck` has shown the restart, the node takes such a candidate only if its `SessionMsg3` has the
new epoch.

When it goes back (Section 7.7), it keeps all.

## 8. When the peer has lost the session

A peer may have restarted, or have forgotten the session because it saw no data. It says nothing, and what
the node sends is lost. There are two ways to find out.

### 8.1 It has restarted

If a handshake with the peer completes and its startup epoch is not the one that the node remembers, the
peer has restarted and has none of the old keys. The node SHOULD then:

- change over at once, as soon as the handshake is complete on its side, and discard the old keys instead of
  keeping them as the previous ones;
- if it is the initiator, send the `SessionMsg3` again as in Section 6.5 until it is confirmed;
- keep the rest of the session, and remember the new epoch.

The restarted peer knows no session, and what it sends or gets is a first handshake to it. To the other end
it looks like a rekey. This fits together, because both consist of the same messages. Only if the other end
is the smaller node and has an unconfirmed handshake of its own at that moment does it discard the peer's
`SessionSetup` (Section 6.4). The peer then has to wait or try again.

### 8.2 It is silent

If the node sends data and has not heard from the peer for about 30 s, it starts a rekey (Section 7.2). A
peer that has no session any more answers it as a new one, and then both have one again. If the peer still
has the session, it is an ordinary rekey. If it only had nothing to say, one rekey too many has been made.
That repeats as long as data goes only one way and nothing else comes back.

A peer that sends reports (FRC-1202) or a `PathMtuNotification` from time to time (Section 12.2) is not
silent.

## 9. The end of a session

There is no message for it. A node forgets a session, and sends nothing, when:

- **It is idle.** A node SHOULD end a session in which no `Data` has been sent or received for some time. It
  MUST NOT do so within 90 s of the last `Data`, or of when the session was established. Whoever sends
  `Data` more often than that can rely on it. Other messages do not count, and data for a port that nobody
  uses does. This time should be shorter than the shortest time after which the node starts a rekey because
  its keys are old (Section 7.2). Otherwise a quiet session can go on for ever: one end forgets it, and the
  rekey of the other sets it up anew.
- **Its first handshake has failed** (Section 6.5).
- **The counter has got too high** (Section 7.2).
- **A neighbor is lost or has restarted.** If the peer is also a neighbor, FMP reports that (FRC-1201), and
  the node SHOULD end the session. After a restart the peer does not have it any more. After a loss it may
  still have it. The next message then starts a new handshake, which is a rekey to the peer. But if the node
  had never *heard from* the neighbor on the link that is gone, as FRC-1201 means it, it SHOULD keep the
  session. Someone may only have set up that link in the peer's name (Section 14.2). The other events of FMP
  change nothing for a session.
- **It is no longer needed.** A node MAY end a session that it has started for a purpose of its own, such as
  a test.
- **The peer is no longer wanted.** A node MAY end a session with a peer that it now refuses (Section 6.3),
  at any time. The peer is not told. Its next handshake, a rekey to it, gets no confirmation.

If there is no next step toward the peer for a message, the session stays. If it was `Data`, the node should
look the peer up again (FRC-1403), and can keep the data until then. Other messages are lost.

## 10. Coordinates for the nodes on the way

Unless the destination is its neighbor, a node can pass on a datagram only if it has the coordinate of the
destination (FRC-1404). The ends of a session therefore tell all nodes on the way where they are.

### 10.1 When they are sent

- Every `SessionSetup` and `SessionAck` contains both coordinates.
- The first `Data` messages of a session do, too. How many is the sender's choice, 5 is common. When a
  `CoordsRequired` or `PathBroken` has come about the peer (Section 11), or a lookup for it has succeeded,
  the count starts again.
- `CoordsWarmup` always does.

In an encrypted message, the sender writes its own coordinate as it is now, and the one that it has in its
cache for the peer. If it has none, it sends the `Data` without coordinates, and does not count it. If the
message would get too large, it sends a `CoordsWarmup` first and then the `Data` without them, and counts
it.

In an encrypted message, a node MUST NOT send any other coordinate for the peer. Only for a `CoordsWarmup`
in the first handshake or a rekey, if the cache has none, it takes the one that the peer has given in its
handshake message, or has announced as a neighbor. If there is none of these either, it does not send it.

### 10.2 CoordsWarmup

A `CoordsWarmup` is an encrypted message with an empty body and with coordinates. A node sends one:

- in place of coordinates in a `Data` message that has no room for them;
- when a signal says that the way has been lost (Section 11);
- when it takes a candidate, and when it changes over (Sections 6.3 and 7.8);
- as a probe or keepalive, and as an answer to one (Sections 7.5 to 7.7).

The receiver does nothing with it beyond what these sections say.

### 10.3 What a node reads

Every node that gets a datagram looks for coordinates in it and takes them as hints for its cache. FRC-1404
says what becomes of a hint, and why a node should do this before it chooses the next step. The first
coordinate is for the `src_addr` of the datagram, and the second for its `dest_addr`. They are in:

- every `SessionSetup` and `SessionAck`;
- an encrypted message with version `0x0` and `CP`, without `U`, that is at least 28 bytes long.

If a coordinate runs past the end of the message, nothing is read. A node on the way still passes the
datagram on.

- A node MUST NOT take a coordinate for its own address.
- The destination of an encrypted message MUST NOT take anything from it before it has decrypted. It then
  takes the coordinate of the sender, and not the other.

## 11. Signals

When a node on the way cannot pass a datagram on, it tells the sender with a *signal* (FRC-1404):

| Type | Signal | It says |
| ---- | ------ | ------- |
| `0x20` | `CoordsRequired` | I do not know where the destination is |
| `0x21` | `PathBroken` | I know where it should be, but there is no way |
| `0x22` | `MtuExceeded` | The datagram is too large for the next link |

It is not encrypted, because the node has no session with the sender.

### 11.1 Layout

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | 0x00  | 0x04  |  payload_len  |
      +-------+-------+---------------+
   4  | type  | 0x00  |               :
      +-------+-------+               :
      :         dest_addr (16)        :
      +-------------------------------+
  22  :         reporter (16)         :
      +-------------------------------+
  38  :  more, by the type            :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `ver+phase`, `flags`, `payload_len` | 0 | | Section 3.1 |
| `type` | 4 | `u8` | The signal |
| `signal_flags` | 5 | `u8` | `0`. The receiver MUST discard the signal if it is not |
| `dest_addr` | 6 | `bytes[16]` | The destination of the datagram that it is about |
| `reporter` | 22 | `bytes[16]` | The node address of the node that sends the signal |
| `last_coords` | 38 | coordinate | Only in `PathBroken`. A sender SHOULD write a `count` of 0, since anything else only gives away what it has in its cache. A receiver ignores the content |
| `mtu` | 38 | `u16le` | Only in `MtuExceeded`: the link MTU of the next link, counted as in FRC-1201 |

A `CoordsRequired` is 38 bytes long, a `PathBroken` 40 bytes and 16 for each address, and an `MtuExceeded`
40. A receiver MUST silently discard one of another length, or of a type that it does not know.

### 11.2 Sending one

FRC-1404 says when there is a reason. The signal goes in a new datagram to the `src_addr` of the one that
could not be passed on, with the node's own address as the sender. If there is no way there either, it is
discarded.

- A node MUST NOT send a signal about a signal, whatever happens to it. Two nodes could otherwise send each
  other signals without end.
- The sender of a datagram is not proven, so signals can be made to go to someone who has nothing to do with
  it. A node SHOULD limit how many it sends because of each neighbor over whose link such datagrams come,
  and how many about each destination. 20 a second for the one and one in 100 ms for the other are common.

### 11.3 Receiving one

Anyone can make a signal, and nothing in it can be checked. A node MUST silently discard it unless both are
true:

- it has a session with `dest_addr`, or an attempt at one of its own. A candidate alone is not enough;
- `dest_addr` is not its own address, and not the `src_addr` of the datagram that the signal came in.

Then it does what follows. A signal never ends a session or changes its keys.

**`CoordsRequired`.** The node:

- sends the peer a `CoordsWarmup` if the session is established, but SHOULD NOT send more than about one in
  2 s for these signals;
- looks the peer up (FRC-1403) with the public key that it has for it;
- puts coordinates into its next `Data` messages again (Section 10.1).

**`PathBroken`.** The same, and after sending the `CoordsWarmup` the node also deals with the entry for the
peer in its cache, which may be out of date. If the entry is a hint, or verified but no longer fresh, it
removes it. If it is fresh, the destination itself has signed it, and one false signal must not be enough to
undo that. So the node only remembers the neighbor over whose link the signal came. When signals about this
peer have come over the links of several neighbors within a short time, it demotes the entry. Two neighbors
within 15 s are common. It is the link that counts, and not the `reporter`, which anyone can choose. When a
lookup succeeds, the node forgets these neighbors.

**`MtuExceeded`.** The value is an upper limit for the path MTU to the peer (Section 12.3). Whether the node
believes it is its own choice. An honest one is always smaller than some frame that the node has sent there.

## 12. The path MTU

The *path MTU* is the size of the largest frame that gets through on the whole way (FRC-1201). Each datagram
has a field `path_mtu`, in which the nodes on the way enter the smallest link so far. Only the receiver sees
the result, but only the sender can make its frames smaller. So each end tells the other.

### 12.1 What a node sees

Each datagram arrives with the `path_mtu` of its way. The node SHOULD take it from every encrypted message
of the session that decrypts and has a valid inner header, whatever its type, and SHOULD NOT take it from a
handshake message or a signal. The last value counts, whether it is larger or smaller than the one before.
`0xFFFF` means that it is not known.

### 12.2 PathMtuNotification

A node tells the peer this value in a `PathMtuNotification`, with this body:

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `path_mtu` | 0 | `u16le` | The last value seen |

A sender MUST write exactly these two bytes. A receiver MUST discard a shorter body, and MAY accept a longer
one and ignore the rest.

A node SHOULD send one:

- as soon as it knows a value, when it has not sent any in this session;
- as soon as the value is smaller than the last one that it has sent;
- from time to time. Common is every 10 s, or every five round trips (FRC-1202) if that is longer.

It SHOULD NOT send one while the value is not known. A rekey changes nothing about this. A notification
counts as sent even if it could not be.

### 12.3 What a node does with it

A node keeps an *estimate* of the path MTU to the peer. It starts as not known, but a node may take the
value from a lookup as a first guess (FRC-1403). When the peer reports a smaller value, the node SHOULD take
that at once, and also that of an `MtuExceeded` that it believes. It may ignore values below a limit of its
own, so that nobody can make it send tiny packets. When it makes the estimate larger again, or starts anew,
for example after a `PathBroken`, is its own choice. If the estimate is too large, frames are lost at the
narrowest link.

FRC-1701 says how it is used for IPv6. This document does not demand that every message keeps to it.

## 13. Conformance

Every FIPS version 1 implementation has to conform to this document. Times and limits that are called
common, or given with "about" or "such as", are only a recommendation, and each node may choose others. The
main bounds are in Appendix A. A node that does not have a service such as IPv6 treats its port as one that
nobody uses.

## 14. Security considerations

### 14.1 What a session gives

Only the two ends can read what is in it, and each knows for certain that the other has the node key it is
known by. Nobody signs anything, so neither can prove to a third that the other has taken part. Someone who
steals a node key can pass as that node from then on, but cannot read what was recorded before.

A session says who the other is, and not what they may do. A node that refuses a neighbor (FRC-1201) can
still get sessions from it by way of others. It can refuse those too, by the key (Section 6.3). Beyond that,
the services have to decide whom they serve.

A refusal does not hide the node. It has answered the `SessionSetup` before it knew who was asking, and only
the holder of its key can make that answer. So whoever knows a node's public key can find out that it is
there. What the refused peer does not get is a session, or any sign of why.

### 14.2 False messages

Anyone who can send a datagram into the mesh can write any sender on it.

- **A false `SessionSetup`** costs the node an answer and takes up a place for a candidate, usually for 40 s
  or more. If the address is forged, one answer goes there for each `SessionSetup`. It is at most a few
  times as long, so this is of little use for a flood. It does not disturb a session or an attempt. But if
  all places for a peer are full of false ones, a real rekey of that peer has to wait. The node's own rekeys
  still work.
- **A recorded `SessionSetup`** is answered with a new ephemeral key. Whoever sent it cannot go on.
- **A peer that is refused** (Section 6.3) can start again as often as it likes, and each `SessionSetup`
  costs the node an answer before it can refuse. The limits of Section 6.2 hold that down; they count by
  neighbor, since the key is not known yet.
- **A false `SessionAck` or `SessionMsg3`** changes nothing in the session. A `SessionAck` costs a
  Diffie-Hellman calculation before it can be recognized, as long as an attempt is waiting. A `SessionMsg3`
  mostly costs only an attempt to decrypt for each candidate.
- **A false encrypted message** does not decrypt, and is discarded.

**A link in another's name.** Someone can set up a link in the name of a neighbor by sending an old first
message again (FRC-1201). When that link ends, FMP reports the neighbor as lost. A node that then ended its
session would be interrupted each time. That is why Section 9 excepts a neighbor that was never heard from.

**A neighbor that keeps dialing anew,** while messages in its name arrive that cannot be decrypted, can be
refused for a time by FMP (FRC-1201). A session that does not recover by itself can thus also cost the link.

### 14.3 Keys that are not on the curve

The responder calculates with an ephemeral key from someone it does not know, and answers. If it did not
check that key, one answer could reveal part of its node key (FRC-1101).

### 14.4 An assumed change

If the `SessionMsg3` of a rekey is lost and the peer also says nothing, the initiator changes over without
knowing (Section 7.7). What it sends then is lost until it hears from the peer or starts the next rekey
because of the silence.

### 14.5 Coordinates and signals

Coordinates are not protected, not even in a real message (Section 5.1). FRC-1404 describes what false ones
can do.

A false signal can make a node look up a peer, send coordinates, forget a coordinate that is a hint or no
longer fresh, and take a smaller path MTU, within the limits of Section 11.3. Without the coordinate, the
node can send nothing to a distant peer until it has one again. If false signals come over the links of
several neighbors, they can also demote a fresh entry.

**The path MTU can be false.** A node on the way can write any value into the datagrams that it passes on,
and the peer reports it in good faith. A small one makes the sender use small packets, and one too large
lets frames be lost. Such a node could also drop everything. An `MtuExceeded` can come from anyone.

### 14.6 Common mistakes

- Not comparing the public key in a `SessionMsg3` with the sender's address. Anyone could then open a
  session in another's name.
- Giving up an attempt because a false answer has come.
- Deciding who wins when both start at once already when the `SessionSetup` arrives.
- Answering a `SessionSetup` as the smaller node while the own handshake is unconfirmed.
- Taking a `CoordsWarmup` as a sign that the initiator has changed over.
- Choosing the keys, or discarding a message, by the `K` bit.
- Marking a counter as seen before the message has decrypted, or for all keys that were tried.
- Counting the coordinates or the tag in the `payload_len` of an encrypted message.
- Adding a tag to the first message, as standard Noise does.
- Counting `SessionSetup` or signals by the `src_addr` or the `reporter`, and not by the neighbor.
- Taking the path MTU from a message that proves nothing.

## 15. Privacy considerations

**The nodes on the way** cannot read the content, the ports, the type of a message or its timestamp. They
see:

- the node addresses of both ends, in every datagram. Who knows a public key recognizes its node;
- where both ends are in the tree, in the handshakes, in the first `Data` messages, and in every
  `CoordsWarmup`, that is, also with each rekey and after each signal;
- when a session begins, and when its keys change;
- how long each message is, and how many have been sent with these keys.

The public keys themselves are never sent unencrypted.

**A signal** tells its receiver, and everyone on the way back, which node could not reach whom, and whether
it knew where that one was. An `MtuExceeded` tells the size of one of its links. Anyone can bring about such
an answer by sending a datagram.

## 16. Registries

This document creates six registries. The registry page has their current content and the rules that apply
to all of them. Their policy is FRC Required, except for the ports from 1024 up.

### 16.1 FSP versions and phases

- **What the values identify**: the version and the kind of a message, in the high and the low four bits of
  its first byte (Section 3.1).
- **Unknown values**: a message with an unknown phase is discarded, so phases can be added. A new version is
  told apart for certain only in encrypted messages.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| Version `0x0` | FSP version 1 | Section 3.1 |
| Phase `0x0` | Encrypted message, or signal | Sections 5 and 11 |
| Phase `0x1` | `SessionSetup` | Section 4.3 |
| Phase `0x2` | `SessionAck` | Section 4.4 |
| Phase `0x3` | `SessionMsg3` | Section 4.5 |

### 16.2 FSP flags

- **What the values identify**: a bit in the `flags` byte of a message with phase `0x0` (Section 3.1).
- **Unknown values**: the message is discarded. A new flag does not work with nodes that do not know it.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| Bit 0 | `CP` | Section 5.1 |
| Bit 1 | `K` | Section 7.8 |
| Bit 2 | `U` | Section 11 |

### 16.3 FSP inner flags

- **What the values identify**: a bit in the `inner_flags` byte of an encrypted message (Section 5.3).
- **Unknown values**: the message is discarded.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| Bit 0 | `SP` | Section 5.3, FRC-1202 |

### 16.4 FSP message types

- **What the values identify**: the message in an encrypted message, by its `type` byte (Section 5.3).
- **Unknown values**: the message is discarded, so types can be added.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x10` | `Data` | Section 5.4 |
| `0x11` | `SenderReport` | FRC-1202 |
| `0x12` | `ReceiverReport` | FRC-1202 |
| `0x13` | `PathMtuNotification` | Section 12.2 |
| `0x14` | `CoordsWarmup` | Section 10.2 |
| `0x20` to `0x2F` | Reserved, for the signals | Section 16.5 |

### 16.5 FSP signal types

- **What the values identify**: the signal, by its `type` byte (Section 11.1).
- **Unknown values**: the signal is discarded, so types can be added.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x00` to `0x1F` | Reserved, for the message types | Section 16.4 |
| `0x20` | `CoordsRequired` | Section 11 |
| `0x21` | `PathBroken` | Section 11 |
| `0x22` | `MtuExceeded` | Section 11 |

### 16.6 FSP ports

- **What the values identify**: a service, in the `src_port` and `dst_port` of `Data` (`u16le`, Section
  5.4).
- **Unknown values**: data for a port that no service uses is discarded, so ports can be added.
- **Policy**: FRC Required up to 1023, Editor Review from 1024 to 49151, Private Use from 49152. A service
  may also use a port from 1024 to 49151 that is not assigned, but another service may then use the same
  one. A node can give out the ports from 49152 without agreeing on them with others.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| 256 | IPv6 over FIPS | FRC-1701 |
| 257 | Reserved | |
| 49152 to 65535 | Private Use | Section 5.4 |

## 17. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1101, "Identity and Addressing Version 1", for node keys, their checks and `dh`.
- FRC-1201, "FIPS Mesh Protocol Version 1", for the `SessionDatagram` and the path MTU.
- FRC-1401, "Spanning Tree Protocol Version 1", for coordinates.
- FRC-1403, "Mesh Lookup Version 1".
- FRC-1404, "Mesh Forwarding Version 1", for the cache and the next step.
- [RFC5869] "HMAC-based Extract-and-Expand Key Derivation Function (HKDF)", RFC 5869.
- [RFC8439] "ChaCha20 and Poly1305 for IETF Protocols", RFC 8439.

For context:

- FRC-1202, "Metrics Measurement Protocol Version 1", for the reports, the round-trip time and the spin bit.
- FRC-1701, "IPv6 over FIPS Version 1".
- [NOISE] "The Noise Protocol Framework", Revision 34.

## Appendix A. Values

Fixed values are the same for every node. A bound limits what a node may choose for itself.

| Value | What it is | Kind |
| ----- | ---------- | ---- |
| 33, 57, 73 bytes | Length of the three handshake messages of Noise (Sections 4.3 to 4.5) | Fixed |
| 28 bytes | Shortest encrypted message, with an empty content (Section 5.1). One with less than six bytes of content is discarded | Fixed |
| `0xFFFF` | Path MTU not known (Section 12.1) | Fixed |
| 40 s | Least time a candidate is kept (Section 6.2) | Bound |
| 41 s | Least time the previous keys are kept, and their messages answered, if the peer does not show that it has changed (Sections 7.5 and 7.8) | Bound |
| 4 s | Longest time between two messages under the current keys while a rekey is unconfirmed (Section 7.6) | Bound, recommended |
| 90 s | Least time without `Data` before a session ends (Section 9) | Bound |

## Appendix B. Test vectors

The secret keys are small numbers so that everything can be computed again. They are for tests only.

### B.1 Nodes and keys

| Quantity | Value |
| -------- | ----- |
| Secret keys of the initiator: static, ephemeral | 3 and 7 |
| Secret keys of the responder: static, ephemeral | 6 and 8 |
| `s_i` | `02f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` |
| `e_i` | `025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bc` |
| `s_r` | `03fff97bd5755eeea420453a14355235d382f6472f8568a18b2f057a1460297556` |
| `e_r` | `022f01e5e15cca351daff3843fb70f3c2f0a1bdd05e5af888a67784ef3e10a2a01` |
| Node address of the initiator | `7c79f3071e28344e8153bf6c73c294eb` |
| Node address of the responder | `c6e87880c9204af27d2c02e857dfb4f4` |
| `epoch_i` and `epoch_r` | `0102030405060708` and `1112131415161718` |
| Coordinate of the initiator | The initiator and then the root, 16 bytes `aa` |
| Coordinate of the responder | The responder, its parent, 16 bytes `bb`, and the root |

The responder's public key has an odd Y. A node that only has its npub does not know that, and it makes no
difference to `dh`.

The addresses of the root and of the responder's parent are made up, and do not obey the rule that the root
is the smallest node.

### B.2 The handshake

| Message | Length | Bytes |
| ------- | ------ | ----- |
| `SessionSetup` | 124 | `010078000002007c79f3071e28344e8153bf6c73c294ebaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa0300c6e87880c9204af27d2c02e857dfb4f4bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa2100025cbdf0646e5db4eaa398f365f2ea7a0e3d419b7e0330e39ce92bddedcac4f9bc` |
| `SessionAck` | 148 | `02009000000300c6e87880c9204af27d2c02e857dfb4f4bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa02007c79f3071e28344e8153bf6c73c294ebaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa3900022f01e5e15cca351daff3843fb70f3c2f0a1bdd05e5af888a67784ef3e10a2a0113871adccf68a85f80de33721151c622c38668feba9f0732` |
| `SessionMsg3` | 80 | `03004c000049006156ad0b7b91bbf3e5b3bb9b5e64d4899e7566eaede1ad03b78718a1312f811b0f087d06767c1347edde7df11bc94f2a60466f0ab0588ddf45114ff6022f8b332695742e153466a036` |

The keys of the session:

| Key | Value |
| --- | ----- |
| `k_1` | `7f0f0a5987b7c81075835671dd1d7e220b83ae4c3aa67b25109efc5f736eddb4` |
| `k_2` | `5e267ce28e8a485c4c141fa66a5d29e2114a9ec24f428ea641c3e19742051e56` |

### B.3 Encrypted messages

Messages 1 and 3 contain the coordinate of the initiator and then that of the responder.

| Message | From | Counter | Flags | Content before encryption |
| ------- | ---- | ------- | ----- | ------------------------- |
| 1 | Initiator | 0 | `CP` | `64000000100000c00004deadbeef`: at 100 ms, `Data` from port 49152 to port 1024, `deadbeef` |
| 2 | Responder | 0 | None | `320000001001000400c0cafe`: at 50 ms, with `SP`, `Data` from port 1024 to port 49152, `cafe` |
| 3 | Initiator | 1 | `CP` | `fa0000001400`: at 250 ms, `CoordsWarmup` |

| Message | Length | Bytes |
| ------- | ------ | ----- |
| 1 | 126 | `00010e00000000000000000002007c79f3071e28344e8153bf6c73c294ebaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa0300c6e87880c9204af27d2c02e857dfb4f4bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaee4f9f8cd72ba4ab00092f3d8d968449c035e33466575d2f7bee0cc5dbae` |
| 2 | 40 | `00000c000000000000000000625cb7430a72e272189fc3ab502af68958488091aa7a85064b6bb302` |
| 3 | 118 | `00010600010000000000000002007c79f3071e28344e8153bf6c73c294ebaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa0300c6e87880c9204af27d2c02e857dfb4f4bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa515dbb67c01946af641d1045e06e4df13d588adcc888` |

### B.4 Signals

They come from the node `bb`, and are about the responder:

| Signal | Length | Bytes |
| ------ | ------ | ----- |
| `CoordsRequired` | 38 | `000422002000c6e87880c9204af27d2c02e857dfb4f4bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb` |
| `PathBroken` | 40 | `000424002100c6e87880c9204af27d2c02e857dfb4f4bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb0000` |
| `MtuExceeded`, with an `mtu` of 1280 | 40 | `000424002200c6e87880c9204af27d2c02e857dfb4f4bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb0005` |
