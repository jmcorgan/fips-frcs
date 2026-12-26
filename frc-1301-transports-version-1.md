---
FRC: "1301"
Title: Transports Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

FIPS nodes link to each other over whatever connects them: the Internet, a local network, a radio. A
*transport* is the part of a node that carries FIPS messages over one such medium. This document says what
every transport has to provide, so that everything above it works the same over all of them, and specifies
the transports of FIPS version 1: UDP, TCP, Tor, Nym, Ethernet and Bluetooth Low Energy. It also specifies
how nodes find each other on a local network and over Bluetooth.

## 1. Overview

FIPS is a mesh network: nodes connect to their neighbors and carry each other's traffic. A node is known by
its public key (FRC-1101). Two nodes that are directly connected have a *link*, and each is the other's
*peer*. What they send each other over it are *frames*: messages of the FIPS Mesh Protocol (FMP, FRC-1201),
which encrypts them and knows what they mean. A link starts with a *handshake*, a few frames in which the
two prove to each other who they are. FMP does not know how a frame gets to the other side. That is the
transport's job.

```text
      FMP: links, handshakes, encryption         what a frame means
      -------------------------------------
      transport                                  how a frame gets across
      -------------------------------------
      UDP, TCP, Tor, Nym, Ethernet, Bluetooth
```

A transport promises very little: it takes a frame and an address, and the frame arrives whole or not at
all. FMP and everything above it are built for frames that get lost or arrive out of order. Because so
little is asked, almost any medium will do, and a new one can be added without changing anything above it.

A transport does not look inside a frame, except that on a stream it reads the frame's length from its first
bytes (Section 4). It adds a few bytes of its own only where the medium needs them, and this document
defines those bytes. It does not protect anything either. Except over Tor and Nym, everyone on the medium
can see that two nodes are talking, and on any transport a node can be sent anything by someone it does not
know. FMP's encryption and authentication are what keep that harmless.

| Transport | Kind | Address | Finds peers by |
| --------- | ---- | ------- | -------------- |
| UDP | Datagram | `host:port` | mDNS on the local network (Section 5.4) |
| TCP | Stream | `host:port` | |
| Tor | Stream | `host:port`, also onion names | |
| Nym | Stream | `host:port` | |
| Ethernet | Datagram | MAC address | Beacons (Section 8.2) |
| BLE | Stream | Bluetooth device address | Bluetooth advertisements (Section 9.1) |

There are two kinds of transport. A *datagram* transport sends each frame as a packet of its own and needs
no connection first. A *stream* transport opens a connection and carries frames on it one after the other.
On Bluetooth that connection is called a *channel*. To *dial* an address is to start a link to it, which on
a stream transport begins with opening a connection.

**Each transport is optional.** An implementation chooses which ones it has, and needs at least one. A
microcontroller may have only Bluetooth, and a server only UDP and TCP. But a transport it does have MUST
work as this document specifies, because the node at the other end relies on it. Two nodes can link directly
only if they have a transport in common, or if one dials over Tor or Nym and the other accepts TCP
connections (Section 7).

A node can run several transports at once, also of one kind, such as two UDP transports on different ports.

Requirement words, data types and notation are as in FRC-0002.

## 2. What every transport provides

### 2.1 Delivery

A transport takes one whole frame and an address, and tries to deliver the frame there.

- **Whole or not at all.** A transport MUST NOT hand FMP a part of a frame, two frames as one, or a frame
  whose bytes it changed. If the medium adds padding, the transport removes it. It does not have to look for
  damage done on the way: a damaged frame fails FMP's authentication and is discarded there.
- **Best effort.** A frame can be lost, and the sender is not told. FMP and the protocols above it repeat
  what has to be repeated.
- **In any order.** FMP does not rely on order, even on a stream. A sender may let an urgent frame overtake
  others that are waiting to be written.

### 2.2 The largest frame

Every medium has a limit on what it carries at once. The *link MTU* is the length of the largest frame a
transport carries to an address, counting the whole FMP frame and none of the bytes the transport adds. A
node asks its transport for the link MTU before it sends, so that it can keep its frames small enough.

- A transport MUST NOT send a frame larger than the link MTU. It MUST NOT cut or split one to make it fit.
  It refuses the frame and tells the node. A frame often carries traffic from a node further away, and that
  node can then be told to send smaller packets.
- A node MUST NOT run a transport with a link MTU below 256 bytes, whether that comes from its configuration
  or from the network interface. The messages that set up a link fit in 256 bytes, so every link can at
  least be set up.

More than the minimum is normally needed. The frame with which nodes tell each other what can be reached
through them is 1,071 bytes long (FRC-1402), and a link that cannot carry it is of limited use.

Except on BLE, the link MTU is the same for every address, and the two ends of a link do not agree on one,
so theirs can differ. Everyone who runs nodes on one network does best to use the same. Otherwise a node can
send a frame that is larger than the other has room for. On UDP and Ethernet such a frame is lost and
neither side is told, while smaller ones still arrive. On TCP, Tor and Nym it is accepted (Section 4).

### 2.3 Addresses

An address says where to send a frame on one transport. Only the transport understands it. FMP stores it,
compares it byte by byte and hands it back, and never looks inside. This is why a new medium with a new kind
of address needs no change above.

- **UDP, TCP, Tor and Nym**: the text `host:port`. The host is an IPv4 address, an IPv6 address in brackets,
  or a name. For Tor, a name ends in `.onion` or contains at least one dot.
- **Ethernet**: the 6 bytes of a MAC address. The all-zero address and group addresses are not valid
  destinations. Only the beacon is sent to one, the broadcast address.
- **BLE**: the text `adapter/AA:BB:CC:DD:EE:FF`, with the local Bluetooth adapter and the other device's
  address. Where the operating system hides device addresses, the transport makes up a value of the same
  form for each peer and keeps it.

A transport tells FMP the address each frame came from. UDP gives the numeric address and port. TCP and Tor
do the same for a connection they accepted. For a connection they opened, TCP, Tor and Nym give the address
that was dialed. For a connection that came in through Tor, the numeric address is that of the Tor program
on the same machine and says nothing about the other node. A name and the numeric address it stands for are
therefore two different addresses to FMP.

FMP does not tell the other node which address it uses for it.

### 2.4 Coming and going

A node starts and stops its transports. A transport that is tied to a network interface tells the node when
the interface disappears and when it returns, and starts using it again. FMP can then give up the links on
it at once. Otherwise it would notice only after hearing nothing from the other side for a while.

### 2.5 Accepting links

A transport may be set to accept links that others start, or only to start links itself. For two nodes to
link, one of them has to accept. FRC-1201 specifies what a node does with a handshake that arrives on a
transport that accepts none.

## 3. Finding peers nearby

Nodes on the same local network or in radio range can find each other without anyone entering their
addresses. This document calls it *local discovery*. UDP, Ethernet and BLE each have a way to do it.
Announcing oneself and looking for others are both optional, separately, and a node that does neither is
complete.

What a node learns about another is an address on one of its transports and a public key. It needs the key
because a handshake is encrypted to the key of the node it is sent to. A beacon or an mDNS announcement
contains the key. On BLE the two nodes send each other their keys once a channel is open (Section 9.4).

- A node MUST NOT start a handshake with a node it found without knowing its key.
- It MUST check the key as FRC-1101 specifies before using it for anything.
- It ignores its own key, wherever it hears it.

**A key found this way is only a claim.** Anyone on the network can announce any key with any address. The
handshake settles it: only the node that has the secret key can complete it.

Whether to link to a node that was found is the node's own choice.

## 4. Frames on a stream

TCP, Tor, Nym and BLE carry a stream of bytes. A stream does not say where one frame ends and the next
begins, so the receiver has to find out. FIPS adds nothing for this, because every FMP frame already says
how long it is in its first bytes.

- A stream transport MUST write each frame whole, one after the other, and add nothing before, between or
  after them. The only exception is the key exchange at the start of a BLE channel (Section 9.4).
- The receiver reads the first bytes of a frame, works out its length from them as FRC-1201 specifies, and
  reads that many bytes. It closes the connection when the first bytes make no sense, because it can no
  longer tell where the next frame starts.

A receiver on TCP, Tor or Nym MUST accept a frame that is larger than its own link MTU like any other, and
keep the connection open: the other side may have a larger one. BLE is different, because there each side
tells the other its limit first (Section 9.3). FRC-1201 limits a frame on a stream to 65535 bytes.

## 5. UDP

### 5.1 Frames

UDP [RFC768] is the most direct transport: each frame is one datagram, with nothing added. It suits FIPS
best where it is available, because it adds no delay of its own.

A UDP transport uses one local port for all its peers. Its link MTU is a setting of the node. 1357 bytes is
a common choice: it is the least that carries an IPv6 packet of 1280 bytes (FRC-1701), a size every IPv6
network has to carry. A UDP transport MUST accept every datagram up to its own link MTU whole, and MUST
discard one that the operating system cut short.

### 5.2 Punch packets

Two nodes behind address translators (NAT) can open a direct path by sending each other small packets at the
same time. FRC-1601 specifies how. It sends and receives these *punch packets* on a socket of its own, which
becomes a UDP transport only when the path is taken (Section 5.3). Some can still arrive on a port that
carries frames and must not be mistaken for them, so two values are reserved for them:

| First four bytes | Text | Meaning |
| ---------------- | ---- | ------- |
| `0x4E505443` | `NPTC` | Punch probe |
| `0x4E505441` | `NPTA` | Answer to a punch probe |

The values are `u32be`. No version 1 frame starts like this: the first byte of a frame is `0x00`, `0x01` or
`0x02` (FRC-1201).

A node MUST discard every punch packet that arrives on any of its UDP transports, silently and without
changing anything about its links, whether or not it implements FRC-1601. They can arrive late, or be meant
for someone who had the port before.

### 5.3 A punched path

The path that punching opens belongs to the socket that sent the punch packets, because the address
translators let traffic through only to its port. When a node takes the path, that socket therefore becomes
a UDP transport of its own, and the rules of this section apply to it. FRC-1601 specifies when a node takes
a path. If it already has a link to the other node, for example, it does not.

### 5.4 Local discovery with mDNS

Multicast DNS (mDNS) [RFC6762] lets devices on one network answer each other's name queries without a
server, and DNS-SD [RFC6763] uses it to announce services. Printers and speakers are found this way. A FIPS
node can announce itself as such a service, and look for others.

**What a node announces.** It registers one instance of the service `_fips._udp.local.`:

| Part | Content |
| ---- | ------- |
| Instance name | `fips-` and the first 16 characters of the node's npub, which is its public key written as text (FRC-1101). Receivers do not look at it |
| SRV record | The host name, which is the instance name followed by `.local.`, and the port of a UDP transport on which the node accepts links |
| Address records | The node's addresses on that network |
| TXT record | The keys below, each as `key=value`, in any order |

| TXT key | Value |
| ------- | ----- |
| `npub` | The node's npub, written as FRC-1101 specifies. Always there |
| `scope` | The node's *scope*, if it has one |
| `v` | The FIPS version, `1`. Always there |

If another device on the network already has the host name, mDNS adds a hyphen and a number to it. A node
with no UDP transport that accepts links does not announce itself. It can still look for others.

A *scope* is a name that keeps groups of nodes on one network apart: a node with a scope takes only nodes
that announce the same one. The scope is `fips-overlay-v1` unless it is configured otherwise. A node without
a scope takes all of them.

**What a node does with an announcement.** It reads the TXT record, the port in the SRV record and the
addresses, and takes each address with that port as one where that node can be reached over UDP, if it has a
UDP transport that can send there. If several can, it chooses one, preferably one that is bound to the
network the announcement came from. Before that:

1. It MUST compare TXT keys without regard to upper and lower case. If a key is there more than once, it
   MUST use the first and ignore the others. It SHOULD ignore keys it does not know.
2. It MUST ignore the announcement if `v` is there and is not `1`. An announcement without `v` counts as
   version 1.
3. It ignores the announcement if there is no `npub`, or if it has a scope and the announced one is missing
   or different.
4. It MUST change the npub to lowercase. It MUST then accept it only in the form in which FRC-1101 has a
   node write it: with a bech32 checksum [BIP173], not a bech32m one, and with padding bits that are zero.
   This leaves one valid text for each key. If the npub is not in that form, or the key fails the checks of
   FRC-1101, the node MUST NOT start a handshake with that key.
5. It ignores the announcement if the key is its own.

It MAY also ignore an announcement whose host name is not the one above for its npub, one with port 0, and
any address that does not belong to the network the announcement came from. If it compares the host name, it
MUST do so without regard to upper and lower case and MUST accept the added hyphen and number. Nodes in use
today do compare it, so a node that announces itself under its device's own host name is not found by them.
Section 11.2 says why the check of the address is a good idea.

## 6. TCP

TCP [RFC9293] passes through networks that block UDP. Frames are written as in Section 4. It delivers
everything in order and repeats what was lost, which FIPS does not need and which costs some delay when
packets are lost.

A node has one connection to each address it dialed. Connections that others open are separate, so two nodes
that dial each other can end up with two. FRC-1201 specifies which one they keep.

The link MTU is a setting of the node, the same for every connection. It limits what the node sends and not
what it accepts (Section 4). 1400 bytes is a common choice.

An open connection costs the node that accepted it something, even if nothing ever arrives on it. A node MAY
therefore close a connection it accepted when it waits too long for a frame, but not too soon:

- it MUST NOT do so within 30 s of accepting the connection, while no whole frame has arrived;
- it MUST NOT do so within 64 s of the last whole frame.

An idle but healthy peer sends often enough to stay within the second limit. A connection the node opened
itself is not closed for such a wait. FMP notices when the other side has gone silent and gives up the link
(FRC-1201).

A node may limit how many connections it accepts, in total and from one address, and closes the ones it has
no room for. Nodes behind one address translator share its address and count together.

## 7. Tor and Nym

Tor [TOR] and Nym [NYM] are networks that hide who is talking to whom. A node reaches them through a proxy
program that runs beside it, with SOCKS5 [RFC1928]. Once the proxy has connected, the stream is the same as
on TCP: Sections 4 and 6 apply, link MTU and time limits included. The node at the other end reads it as it
reads any TCP connection.

**Tor.** An onion service is a server that others reach through Tor by a name ending in `.onion`, without
learning its IP address. A node can dial onion services as well as ordinary addresses. It accepts links only
if it runs an onion service, whose connections it treats like accepted TCP connections. A limit on the
connections from one address is of no use there, because they all come from the address of the Tor program.

**Nym.** A node can only dial, and what it reaches is a node that accepts TCP connections. No one can start
a link to a node over Nym.

## 8. Ethernet

FIPS can run directly on a local network, without IP addresses, on every interface that the operating system
presents as Ethernet [IEEE802.3], Wi-Fi included. Its frames carry the EtherType `0x2121`, which tells them
apart from other traffic. All nodes that are to link with each other have to use the same one. It is not
officially assigned to FIPS. If something else on the network uses it, each receives the other's frames.
FIPS discards those it cannot make sense of, but it is better to choose another EtherType for all nodes
there.

What FIPS sends follows the Ethernet header (the two MAC addresses and the EtherType), and the offsets below
count from there. Its first byte says what it is: `0x00` for an FMP frame, `0x01` for a beacon. A receiver
MUST silently discard any other type.

### 8.1 Frames

Ethernet has a minimum size, and pads anything shorter. The receiver cannot see where the padding starts, so
FIPS puts the length in front:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | type  |    length     |       :
      +-------+---------------+       :
      :             frame             :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x00` |
| `length` | 1 | `u16le` | Length of `frame` |
| `frame` | 3 | `bytes[length]` | One FMP frame |

The receiver MUST hand FMP exactly `length` bytes and discard what follows. It MUST discard the whole thing
if fewer than 3 bytes arrived, if `length` is larger than what is there, or if the source is a group address
(the lowest bit of its first byte is set). No honest frame has such a source, and answering one would send
the answer to many hosts at once.

The link MTU is the MTU of the interface less 3 bytes, or a smaller value that is configured. A receiver may
discard a frame that is longer than it has room for.

### 8.2 Beacons

A node that wants to be found sends a beacon to the broadcast address `ff:ff:ff:ff:ff:ff` from time to time.
How often is its own choice. The beacon is 34 bytes long:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | type  |version|               :
      +-------+-------+               :
      :         key (32 bytes)        :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | `0x01` |
| `version` | 1 | `u8` | `0x01`, the version of the beacon's format |
| `key` | 2 | `bytes[32]` | The sender's public key, x-only (FRC-1101) |

A node that looks for beacons takes the source MAC address and the key as those of a node it found. It MUST
discard a beacon that is shorter than 34 bytes, has another version, has a key that fails the checks of
FRC-1101, or comes from a group address. It ignores anything after the 34 bytes, which may be padding.

## 9. Bluetooth Low Energy

Bluetooth Low Energy (BLE) [BTCORE] links devices that are close to each other, with no network at all. It
works in four steps: a node announces itself by radio, another opens a channel to it, the two tell each
other their keys, and then frames flow.

### 9.1 Advertising

A BLE device makes itself known with advertisements, short radio messages that it repeats. FIPS uses the
original kind, called legacy advertisements, which hold at most 31 bytes. A FIPS node that wants to be found
sends a connectable one with these parts:

- the Flags structure;
- a complete list of 128-bit service UUIDs, with the FIPS service `9c90b790-2cc5-42c0-9f87-c9cc40648f4c`;
- a Service Data structure for the 16-bit UUID `0x9C90`, with the PSM on which the node accepts channels.

A *PSM* is to a Bluetooth channel what a port is to TCP. The Service Data structure is:

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `ad_len` | 0 | `u8` | The length of the rest, `5`. A receiver accepts more |
| `ad_type` | 1 | `u8` | `0x16`, Service Data for a 16-bit UUID |
| `uuid16` | 2 | `u16le` | `0x9C90` |
| `psm` | 4 | `u16le` | The PSM |

All of this is in the advertisement itself and not in a scan response, which some scanners do not ask for.
There is no room left for a name, or for the node's key.

A node normally uses the PSM `0x0085` where it can choose. Some operating systems assign one, which is why
the advertisement says which it is.

### 9.2 Finding the PSM

Some operating systems do not let a program put Service Data in an advertisement. A node there MAY leave it
out and offer the PSM through GATT, with which a Bluetooth device offers small values, called
characteristics, for others to read once they are connected. The PSM is then in a primary GATT service with
the FIPS service UUID, as the characteristic `ABDD3056-28FA-441D-A470-55A75A52553A`, readable without
encryption, with the PSM as a `u16le`. Apple defines this characteristic for the purpose [CORE-BLUETOOTH].

A node that finds an advertisement with the FIPS service reads the PSM from the two bytes after `uuid16` in
the Service Data structure, or from the first two bytes of the characteristic, and ignores what follows
them. It MUST treat a PSM outside `0x0080` to `0x00FF`, the range Bluetooth gives to such uses, as if none
had been given, and likewise a value shorter than two bytes.

If the advertisement has no PSM, the node SHOULD read the characteristic before it opens a channel. If that
gives none either, it uses the PSM from an earlier advertisement of that address, if it still remembers one,
or else the one it is configured with, normally `0x0085`. How long it remembers one is its own choice.

The limit on the range does not apply to a configured PSM. A node that accepts channels on a PSM outside the
range is therefore reached only by nodes configured with the same one.

### 9.3 The channel

L2CAP is the part of Bluetooth that gives two devices a channel for data. A node opens an L2CAP channel with
LE credit-based flow control to that PSM. It MUST NOT require pairing, authentication or encryption of the
Bluetooth connection: the two have usually never met, and FMP protects the link itself.

The channel is a stream (Section 4) on every platform, because some operating systems hand a program only
the bytes and not the messages they came in. Where a message begins or ends therefore says nothing about
where a frame does.

Each side tells the other the largest message it is willing to receive. The link MTU of a channel is the
smaller of the two. 2048 bytes is a common choice. Where the operating system does not say what was agreed,
a node uses its configured MTU for both.

- A node MUST NOT ask for less than 256 bytes.
- If the other side asked for less than 256 bytes, the node MUST close the channel without sending anything
  on it.
- A receiver closes the channel on a frame larger than it asked for.

### 9.4 The key exchange

A node needs the other's key before it can start a handshake, and an advertisement has no room for it. So
the first thing each side sends on a new channel is its key, in 33 bytes:

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `prefix` | 0 | `u8` | `0x00` |
| `key` | 1 | `bytes[32]` | The sender's public key, x-only (FRC-1101) |

1. A node MUST send this before anything else, whichever side opened the channel, and does not wait for the
   other.
2. It MUST read 33 bytes before it treats anything as a frame. What follows them belongs to the first frame,
   even if it arrived together with them.
3. It MUST close the channel if the first byte is not `0x00` or the key fails the checks of FRC-1101.
4. It MAY close the channel if it cannot send its key in time, or if the other side's key then takes too
   long to arrive. It MUST allow at least 5 s for each: for sending, from the opening of the channel, and
   for receiving, from the moment its own key was sent.

A node may close a channel for lack of room at any time, also during the exchange. If it closes one before
the exchange, for lack of room or because of Section 9.5, it does none of the above.

An FMP frame can also start with `0x00`. The key exchange is recognized only by being first.

As in Section 3, the key is a claim until the handshake.

### 9.5 Two channels to one node

Two nodes that find each other often open a channel to each other at the same time. Both then have two
channels, and if each closed a different one, both would be lost. There is a second case: a device that
changes its Bluetooth address looks like a new one and connects again while its old channel is still open.

A node SHOULD therefore choose between them by the rule below, among the channels of one BLE transport. A
channel takes part once its key exchange has completed, and the *new* channel is the one whose key exchange
has just completed, even if it was opened first. FMP has rules for two links to one node as well (FRC-1201),
and they apply to whatever is left.

Some terms first:

- A channel is **verified** while it carries the node's link to the node whose key was sent on it. It
  becomes verified when a handshake that this node started completes on it, or when a frame from the other
  node arrives on it and passes FMP's authentication. Having answered a handshake is not enough, because its
  first message can be a recording that someone plays back. On one transport, at most one channel to a node
  is verified.
- A channel is **recent** for 10 s after its key exchange completed.
- The **right direction** is from the node with the smaller node address to the other. The node address is
  the 16-byte name computed from a node's key (FRC-1101), not its Bluetooth address. The two are compared
  byte by byte, first byte first. Both sides know both keys, so they agree on which channel that is.

A new channel has proved nothing yet. It therefore never replaces one that is verified, and replaces another
only where both sides are likely to choose the same. It is compared with one channel that is already there,
the first of these that exists:

1. a verified channel to the same node;
2. the channel to the same Bluetooth address;
3. a recent channel to the same node that was opened in the opposite direction, the oldest if there are
   several.

The first row that fits decides:

| What is there | Outcome |
| ------------- | ------- |
| None of these | Keep the new channel, beside any others |
| A verified channel to the same node | Close the new channel |
| A channel to the same Bluetooth address, with another key | Close the new channel |
| A recent channel in the wrong direction, and the new one is in the right one | Keep the new channel, close the old one |
| Anything else | Close the new channel |

For two channels opened at the same time, both sides normally find that only one is in the right direction,
and keep that one. They can still choose differently, because each decides by what it knows at that moment:
one side may already count a channel as verified, or no longer as recent, when the other does not. Both
channels are then closed, and the nodes start again. The 10 s are fixed so that at least that value is the
same on both sides.

A node may close a new channel from a Bluetooth address before the key exchange, if it already has one there
whose key exchange completed more than 10 s ago. The outcome is the same.

A node SHOULD close a channel that has never been verified, at the latest when the time it allows a
handshake (FRC-1201) has passed since the key exchange, or since the last handshake or link on the channel
ended, whichever is later. It can close the channel at once when a handshake on it fails. Otherwise someone
could claim a key, never prove it, and still influence the choice above.

A node may limit how many channels it holds, and chooses which to close when there are too many.

## 10. Conformance

A FIPS version 1 implementation MUST implement at least one of these transports. Which ones is its own
choice, and none of them is required by itself. For every transport it implements, it MUST meet:

- Section 2, for all transports;
- the section of that transport;
- Section 4, if it is a stream;
- Section 3, if it finds peers there.

It cannot implement a transport in part, except where this document says that something is optional. Local
discovery is: announcing and looking for others are each optional on every transport (Section 3), and
whoever does one of them MUST do it as specified here.

An implementation says which transports it has when it claims to conform.

Values that both sides need are fixed: the formats and numbers in this document, and the 10 s of Section
9.5. The EtherType and the mDNS service name can be changed, by everyone on a network together, and the
scope by each group of nodes that are to find each other. The other settings, the PSM among them, are each
node's own, within the limits given.

## 11. Security considerations

### 11.1 Before the handshake

A transport by itself never knows who it is dealing with. Only FMP's handshake settles that. Anyone who can
reach the medium can send beacons, announcements, keys and connections. What protects a node is that a claim
alone does not get anyone a link. If a node starts a handshake because of a false claim, the handshake
cannot be completed, since it is encrypted to the claimed key. A node still has to limit what such claims
cost it: how many addresses it remembers, how many connections and channels it holds, and how many
handshakes it has in progress.

### 11.2 Being aimed at others

An mDNS announcement can name any address, not only the sender's. A node that believes it sends handshake
messages there, so someone on one network can aim a node at a host on another. A node can prevent this by
taking an address only if it belongs to the network the announcement came from. An honest node announces no
other. An IPv6 link-local address is of use only on the interface where it was heard. FRC-1201 limits how
many handshakes a node tries with one address it learned this way.

On UDP and Ethernet, the source address of a frame can be forged. FRC-1201 takes this into account when it
decides whom to answer.

### 11.3 Bluetooth

A device that claims another node's key just before that node connects can win the choice of Section 9.5 and
have the real channel closed. It has to win again each time, and it loses the channel when no handshake
proves the key in time.

### 11.4 Common mistakes

- Reading the first 33 bytes of a BLE channel as a frame, or the first frame as part of the key exchange.
- Counting the 3 bytes that FIPS puts before a frame on Ethernet (Section 8.1) in the link MTU.
- Treating a key from a beacon, an announcement or a key exchange as proved.
- Handing FMP a datagram that the operating system cut short.
- Closing a TCP connection because a frame is larger than one's own link MTU.
- Discarding punch packets on the main UDP port only, and not on a path that was opened by punching.

## 12. Privacy considerations

**Someone who watches a link** sees that two addresses exchange frames, how large they are and when. They do
not see what is in them.

**Local discovery tells everyone nearby who the node is.** A beacon shows its key and MAC address to the
whole network, and an mDNS announcement its npub, addresses, port and scope. A Bluetooth advertisement shows
only that a FIPS node is there, but anyone can open a channel, and is then told the key.

**The Bluetooth key exchange shows both keys** to anyone listening. A handshake alone would hide the key of
the node that started it. A device that changes its Bluetooth address so as not to be followed is recognized
again by its key.

**The Internet transports show the node's IP address** to its peers and to the networks between. Tor and Nym
hide it from the peers and from the networks beyond the point where the traffic enters Tor or Nym. The
node's own network still sees that it uses them.

## 13. Registries

This document creates five registries. The registry page has their current content and the rules that apply
to all of them. The policy of each is FRC Required.

### 13.1 Transports

- **What it lists**: the transports a FIPS version 1 node can use. Each is optional. A later FRC can add
  one, which has to meet Section 2.
- **Entries**: names. They are never sent, so there are no ranges.
- **A transport that is not in the registry**: a node can still run it with others that know it. It is not
  part of FIPS version 1.

| Name | Defined in |
| ---- | ---------- |
| UDP | Section 5 |
| TCP | Section 6 |
| Tor | Section 7 |
| Nym | Section 7 |
| Ethernet | Section 8 |
| BLE | Section 9 |

### 13.2 Ethernet frame types

- **What the values identify**: what an Ethernet frame of FIPS carries, in the first byte after the Ethernet
  header (`u8`, Section 8).
- **Unknown values**: the receiver discards the frame silently, so types can be added.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x00` | FMP frame | Section 8.1 |
| `0x01` | Beacon | Section 8.2 |

### 13.3 Ethernet beacon versions

- **What the values identify**: the format of a beacon, in its second byte (`u8`, Section 8.2).
- **Unknown values**: the receiver discards the beacon. A node that sends only a new version is not found by
  older ones.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x01` | 34 bytes, with the sender's key | Section 8.2 |

### 13.4 Reserved UDP prefixes

- **What the values identify**: a datagram on a UDP transport that is not a frame, by its first four bytes
  (`u32be`, Section 5.2).
- **Unknown values**: the datagram is treated as an FMP frame. A new value must not start with a byte with
  which an FMP frame can start (Section 5.2).

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x4E505443` | Punch probe | Section 5.2, FRC-1601 |
| `0x4E505441` | Punch ack | Section 5.2, FRC-1601 |

### 13.5 mDNS TXT keys

- **What the values identify**: a key in the TXT record of an announcement (text, Section 5.4), written as
  [RFC6763] allows.
- **Unknown values**: the receiver ignores the key, so keys can be added.

| Value | Defined in |
| ----- | ---------- |
| `npub` | Section 5.4 |
| `scope` | Section 5.4 |
| `v` | Section 5.4 |

Three values come from elsewhere and are not officially assigned to FIPS there: the EtherType `0x2121`, the
16-bit Bluetooth UUID `0x9C90` and the DNS-SD service name `fips`.

## 14. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1101, "Identity and Addressing Version 1".
- FRC-1201, "FIPS Mesh Protocol Version 1", for the frame and its length.
- [BIP173] "Base32 address format for native v0-16 witness outputs", Bitcoin Improvement Proposal 173.
- [BTCORE] "Bluetooth Core Specification", Bluetooth SIG, for BLE.
- [IEEE802.3] "IEEE Standard for Ethernet", for Ethernet.
- [RFC768] "User Datagram Protocol", RFC 768, for UDP.
- [RFC1928] "SOCKS Protocol Version 5", RFC 1928, for Tor and Nym.
- [RFC6762] "Multicast DNS", RFC 6762, for discovery with mDNS.
- [RFC6763] "DNS-Based Service Discovery", RFC 6763, for discovery with mDNS.
- [RFC9293] "Transmission Control Protocol (TCP)", RFC 9293, for TCP.

For context:

- FRC-1402, "Bloom Filter Reachability Version 1".
- FRC-1601, "Nostr Rendezvous Version 1".
- FRC-1701, "IPv6 over FIPS Version 1".
- [CORE-BLUETOOTH] "Core Bluetooth", Apple, for `CBUUIDL2CAPPSMCharacteristicString`.
- [NYM] "The Nym Network", Nym Technologies.
- [TOR] "Tor Protocol Specification", The Tor Project.

## Appendix A. Values

| Value | What it is | Who has to agree |
| ----- | ---------- | ---------------- |
| 256 bytes | Smallest link MTU (Section 2.2) | Fixed |
| `_fips._udp.local.` | mDNS service (Section 5.4) | Everyone on a network |
| `fips-overlay-v1` | Default mDNS scope (Section 5.4) | The nodes that are to find each other |
| 30 s, 64 s | Least wait for the first and for the next frame on an accepted connection (Section 6) | Fixed, as lower limits |
| `0x2121` | EtherType (Section 8) | Everyone on a network |
| `9c90b790-2cc5-42c0-9f87-c9cc40648f4c` | FIPS service UUID (Section 9.1) | Fixed |
| `0x9C90` | UUID of the Service Data (Section 9.1) | Fixed |
| `0x0085` | Usual PSM (Section 9.1) | Nobody: the advertisement says which it is |
| `ABDD3056-28FA-441D-A470-55A75A52553A` | Characteristic with the PSM (Section 9.2) | Fixed, by Apple |
| 5 s | Least wait for each half of the key exchange (Section 9.4) | Fixed, as a lower limit |
| 10 s | How long a channel is recent (Section 9.5) | Fixed |

## Appendix B. Test vectors

The keys belong to two secret keys used only for tests.

### B.1 Keys

- Secret key 1: `0000000000000000000000000000000000000000000000000000000000000001`
- Secret key 2: `0000000000000000000000000000000000000000000000000000000000000002`
- Key A, of secret key 1: `79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798`
- Key B, of secret key 2: `c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5`

### B.2 Ethernet frame

An FMP frame of 8 bytes, `0001020304050607`, in an Ethernet frame:

- Frame: `0008000001020304050607` (`type` `00`, `length` `0800`, then the 8 bytes).
- The same frame as received after the interface padded it to the 46-byte minimum payload with 35
  zero bytes,
  `00080000010203040506070000000000000000000000000000000000000000000000000000000000000000000000`:
  the receiver delivers `0001020304050607`.
- `000900` followed by the same 8 bytes: `length` 9 exceeds the 8 bytes after the header, and the
  frame is discarded.
- `0001`: shorter than 3 bytes, and discarded.
- `0200000001020304050607`: type `0x02`, and discarded.

### B.3 Ethernet discovery beacon

- Beacon of key A, 34 bytes: `010179be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798`
- The same beacon followed by one byte `aa`,
  `010179be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798aa`, is valid, with key A.
- The same beacon with `version` `02`,
  `010279be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798`, is discarded.
- The first 33 bytes of the beacon,
  `010179be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f817`, are discarded, being
  shorter than 34 bytes.
- A beacon whose key is the field prime `p`,
  `0101fffffffffffffffffffffffffffffffffffffffffffffffffffffffefffffc2f`, is discarded: the key
  fails validation.
- A beacon whose key is 32 zero bytes,
  `01010000000000000000000000000000000000000000000000000000000000000000`, is discarded: the key
  fails validation.

### B.4 UDP reserved datagram prefixes

- `4e505443`: a punch probe.
- `4e50544101`: the answer to a punch probe, then one more byte.
- `4e5054`: not a punch packet, being shorter than 4 bytes.
- `4e505442`: not a punch packet.

### B.5 BLE PSM in Service Data and over GATT

- The PSM `0x0085` as Service Data value: `8500`.
- The Service Data advertising data (AD) structure for the PSM `0x0085`: `0516909c8500`.
- The value `8500ff` reads as the PSM `0x0085`; the byte after the first two is ignored.
- The value `85` is no PSM. The node then reads the characteristic. If that gives none, it uses the PSM it
  remembers for that address, or else the configured one, normally `0x0085`.
- The values `7f00` (`0x007F`) and `0001` (`0x0100`) lie outside `0x0080` to `0x00FF`, and are no PSM.
- The list with the FIPS service UUID in an advertisement, where Bluetooth sends the bytes of the UUID in
  reverse: `11074c8f6440ccc9879fc042c52c90b7909c`.
- Read from the GATT PSM characteristic, `c100ff` is the PSM `0x00C1`, and `0000` and `c1` are no
  PSM.
- Read from the GATT PSM characteristic, `0001` (`0x0100`) lies outside the range, and is no PSM.

### B.6 BLE key exchange

- Exchange message of key A, 33 bytes:
  `0079be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798`
- A node holding key A that receives the exchange message of key B,
  `00c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5`, learns key B.
- The exchange message of key B followed, in the same message, by `00001000`: the receiver learns
  key B, and `00001000` are the first four bytes of the FMP stream.
- `01c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5`: the channel is closed, since
  the first byte is not `0x00`.
- `00` followed by 32 zero bytes,
  `000000000000000000000000000000000000000000000000000000000000000000`: the channel is closed,
  since the key fails validation.

### B.7 mDNS record

- The npub of key A: `npub10xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vqpkge6d`
- The instance name of a node with key A: `fips-npub10xlxvlhemja`
- The TXT strings of a node with key A and the scope `fips-overlay-v1`, in any order:
  `npub=npub10xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vqpkge6d`,
  `scope=fips-overlay-v1` and `v=1`.

Forms of key A's npub that no node writes. A receiver reads each of these as key A:

- In uppercase: `NPUB10XLXVLHEMJA6C4DQV22UAPCTQUPFHLXM9H8Z3K2E72Q4K9HCZ7VQPKGE6D`
- In mixed case: `npub10xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vqpkgE6d`

A receiver decodes neither of these, and skips a record that carries one:

- With a bech32m checksum: `npub10xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vq52c4l0`
- With non-zero padding bits: `npub10xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vpuquv8l`

A node with the scope `fips-overlay-v1` and another key, given the TXT strings above with one change:

- `v=2` in place of `v=1`, or no `scope`: it ignores the announcement.
- `NPUB=` in place of `npub=`: it reads key A.
- A second `npub=` string after the first: it uses the first.
- The npub `npub1am775nxmvam4pfpqlm5q06k0y84e3x9w0xuhdpmxuna2qj3dfg6qsztycg`, whose checksum is right but whose
  key is not on the curve: it starts no handshake.
