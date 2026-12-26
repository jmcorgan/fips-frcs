---
FRC: "1701"
Title: IPv6 over FIPS Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

Ordinary programs speak IPv6 and know nothing of FIPS. This document specifies how a FIPS node carries their
IPv6 packets across the mesh, so that they can reach other nodes without being changed. It specifies how a
packet is packed into a session, how it is put together again at the other end, and what a node does with
packets that are too large. A node does not have to offer this, but if it does, it does it as described
here.

## 1. Overview

Every FIPS node has an IPv6 address that follows from its public key: the byte `0xFD`, and then the first 15
bytes of its *node address*, which is 16 bytes computed from the key (FRC-1101). So all of them are in the
range `fd00::/8`. When a program on one machine sends a packet to the address of another node, its operating
system gives the packet to the FIPS node on the same machine, usually through a virtual network interface.
The node carries it to the other node in their session (FRC-1501), and that one gives it to its own
operating system:

```text
      program                                              program
         |  IPv6                                         IPv6  |
   operating system                                  operating system
         |                                                     |
      FIPS node A  ===== session, port 256 =====  FIPS node B
                     (over any number of nodes)
```

To IPv6, the whole mesh looks like a single cable between the two machines.

**The source address can be trusted.** The addresses in an IPv6 packet are not sent. Both follow from the
session: the source is the node at its other end, and the destination is the node itself. So the receiver
sees the address of the node that has really sent the packet, whatever the program there has written. A
firewall can decide by it.

**This is optional.** A node that does not carry IPv6 is a complete FIPS node. But one that does has to do
it as this document says. How a node gets packets from its operating system and gives them back, and how a
name becomes an address, is not specified here. FRC-1702 and FRC-1703 describe one way.

### 1.1 Terms

The *host* of a node is the machine on which it runs, with its operating system and programs. A *session*
(FRC-1501) is an encrypted connection between two nodes, however far apart, and the *peer* is the node at
its other end. It is *established* when its first handshake is complete. Its data is in `Data` messages, and
a *port* says which service each is for. On the way, every message is in a *datagram*, and crosses each link
in a *frame* (FRC-1201). A *neighbor* is a node with which there is a direct link. The *link MTU* is the
length of the largest frame that a link carries (FRC-1301), and the *path MTU* the smallest of these on the
way to a node (FRC-1201). ICMPv6 [RFC4443] is how errors are reported in IPv6.

Requirement words, data types and notation are as in FRC-0002.

## 2. The packed form

The IPv6 header has 40 bytes. 32 of them are the two addresses, which the receiver already knows, and 2 are
the length, which it can see. The other 6 are sent. One byte before them says how the packet is packed, and
everything after the header follows. This is called the *shim*, and is the data of a `Data` message to port
256:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  |format | ver_tc_flow           :
      +-------+-------+-------+-------+
   4  :       | next  | hops  |       :
      +-------+-------+-------+       :
      :            payload            :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `format` | 0 | `u8` | `0x00` |
| `ver_tc_flow` | 1 | `bytes[4]` | Bytes 0 to 3 of the IPv6 packet: version, traffic class and flow label |
| `next_header` | 5 | `u8` | Byte 6 of the packet |
| `hop_limit` | 6 | `u8` | Byte 7 of the packet |
| `payload` | 7 | `bytes[rest]` | Everything from byte 40 on |

A sender MUST copy these unchanged. It packs only what is at least 40 bytes long and has version 6. The
payload can be empty.

A sender MUST use 256 as the destination port. The source port says nothing, and a receiver MUST ignore it.
A sender should write 256 there as well.

## 3. Sending

### 3.1 Which packets

A node carries packets from its host to addresses in `fd00::/8`, other than its own. What becomes of others
is not specified here.

A node SHOULD NOT carry a packet whose source is not its own IPv6 address. The receiver would see the node's
address in its place. The checksums in the packet, which include the addresses, would be wrong then, and the
packet would be lost without a word.

### 3.2 To whom

To set up a session, a node needs the public key of the other. It cannot be computed from an IPv6 address,
which has only 15 of the 16 bytes of the node address. So a node can send only to nodes whose public key it
knows. It looks for one whose node address begins with bytes 1 to 15 of the destination, and MUST send the
packet only in a session with the node that has this key. If it knows none, it sends nothing.

How a node gets to know keys, and how many it remembers, is its own choice. It learns some from handshakes.
Others it learns when a program looks up a name that ends in `.fips`, which leads to the key (FRC-1703). An
address alone is not enough to reach a node for the first time. A node SHOULD know the keys of all nodes
with which it has an established session. Otherwise its host could not answer them.

Two keys can agree in these 15 bytes. Nobody comes upon one by chance, and FRC-1101 says how hard it is to
make them. Which one the node then takes is its own choice.

If there is no session with this node, FRC-1501 says how one is set up. Whether packets wait for that is the
node's own choice. A packet MUST NOT be sent before the session is established.

### 3.3 What a node may change

A node MUST carry a packet as it is, with only these exceptions:

- the header, which the receiver makes anew (Section 4.1);
- the mark for congestion (Section 4.2);
- the largest segment size that TCP announces (Section 5.4);
- dividing a packet that is too large into fragments (Section 5.3).

In particular it MUST NOT lower the hop limit, since the mesh counts as one cable.

## 4. Receiving

### 4.1 Putting the packet together

What arrives for port 256 is a shim, and the node makes an IPv6 packet of it again. It MUST silently discard
one that is shorter than 7 bytes or whose `format` is not `0x00`. Otherwise it MUST make this packet from
it:

| Bytes | Content |
| ----- | ------- |
| 0 | `0x60`, and in the low four bits those of the first byte of `ver_tc_flow`. The version is always 6 |
| 1 to 3 | The other three bytes of `ver_tc_flow` |
| 4 and 5 | The length of `payload`, as a `u16be` |
| 6 | `next_header` |
| 7 | `hop_limit` |
| 8 to 23 | The IPv6 address of the node at the other end of the session |
| 24 to 39 | The node's own IPv6 address |
| 40 and on | `payload` |

It then marks it if necessary (Section 4.2), and gives it to its host. It leaves checking the content to the
host, except for Section 4.3, and changes it only as Section 5.4 allows. If the host cannot take it at the
moment, the packet is lost.

### 4.2 Congestion

If a node on the way has found its link congested, the datagram arrives with the mark `CE` (FRC-1201). IPv6
has a field for the same thing, ECN [RFC3168]: the two lowest bits of the traffic class, which are bits 4
and 5 of byte 1. A program that finds its packets marked has the other side send more slowly, before packets
get lost. The sender says in the same field whether it understands such marks. The node MUST set it like
this:

| ECN in the packet | Without `CE` | With `CE` |
| ----------------- | ------------ | --------- |
| `00`, does not understand marks | Unchanged | Unchanged |
| `01` or `10`, understands them | Unchanged | `11` |
| `11`, already marked | Unchanged | Unchanged |

No checksum has to be changed, since none covers this field. A node MUST NOT discard a packet because of
`CE`, whether or not it can be marked. In the other direction nothing happens: a node that sends does not
turn the ECN of a packet into `CE`.

### 4.3 Errors about others

An ICMPv6 error says that something is wrong with an earlier packet, and quotes its beginning. The host
looks at the quote to see which connection is meant, and may end it. So a peer could disturb the host's
connections with other nodes by sending errors about them.

A node SHOULD therefore silently discard an ICMPv6 error (types 0 to 127), unless the quoted packet was sent
from the node's own IPv6 address to that of the peer. A host also acts on types that it does not know. An
error that comes after extension headers is checked in the same way. The same goes for:

- an error whose quote is too short to show both addresses;
- a packet that ends before it can be seen whether it is such an error, since it could be the first fragment
  of one.

A fragment other than the first is given to the host. Without the first, it is of no use.

## 5. Packets that are too large

### 5.1 How much fits

Every packet gets longer on its way through the mesh:

| Part | Bytes |
| ---- | ----- |
| Frame of the link (FRC-1201): header, inner header, tag | 16 + 5 + 16 |
| Header of the datagram, without its type (FRC-1201) | 35 |
| Message of the session (FRC-1501): header, inner header, tag | 12 + 6 + 16 |
| Ports | 4 |
| Shim, without its payload | 7 |
| Together | 117 |
| The IPv6 header, which is not sent | - 40 |
| **More than the IPv6 packet** | **77** |

Some messages also contain coordinates, which tell the nodes on the way where the two ends are. If there is
no room for them, they are sent in a message of their own (FRC-1501), so they do not count here.

So the largest IPv6 packet on a way is its path MTU less 77. This is its *IPv6 MTU*. A node also has an IPv6
MTU of its own, which holds for all ways, also those it knows nothing about: the smallest link MTU of the
transports it has in use, less 77. With UDP and a link MTU of 1280, for example, it is 1203.

**Less than 1280.** IPv6 demands that every link carry packets of 1280 bytes [RFC8200]. A host does not go
below that, even when it is told to [RFC8201]. FIPS can offer it only if every link on the way has a link
MTU of at least 1357. Where one has less, the host goes on sending packets between the IPv6 MTU and 1280
bytes, whatever it is told, and none of them gets through. A connection can hang because of that. The node
can help by dividing them (Section 5.3), or for TCP with smaller segments (Section 5.4).

### 5.2 Telling the host

If a packet from the host is larger than the node's own IPv6 MTU, or than that of the way to its
destination, as estimated in an established session (FRC-1501), the node SHOULD NOT send it. It SHOULD
answer the host with an ICMPv6 "Packet Too Big", which contains the IPv6 MTU that was exceeded. If both
were, it may write either. The host then sends smaller packets. If that value is less than 1280 and the
packet was larger than 1280, the node writes 1280, the least that the host accepts. Packets of that size
still do not fit, and need Section 5.3.

If a way is narrower than the node knows, the packet is lost further on. The node learns that from a signal
or from the peer (FRC-1501), and answers later packets that are too large. The host is not told about the
first one. TCP sends it again after a while.

### 5.3 Dividing it

A node MAY instead divide a packet of at most 1280 bytes into IPv6 fragments [RFC8200] that fit, and send
each in a shim of its own. The host at the other end puts them together. A node MUST NOT divide a larger
packet, since the host can make it smaller itself.

The packet may be a fragment already, since a host that has been told 1280 divides what is larger. If the
node divides it, it MUST NOT add a second Fragment header, because hosts discard a fragment in a fragment.
The parts keep its Identification, and their offsets go on from its own. The M flag of the last part is that
of the original, and the others have 1. In all other cases the node chooses an Identification at random,
since it does not know which ones its host uses.

### 5.4 TCP

When a TCP connection begins, each side says how large the segments may be that it gets. A node MAY lower
this value in packets that it carries from or to its host, so that all of them fit from the start. It has to
correct the checksum then. FRC-1702 describes that.

### 5.5 Other answers to the host

If a node does not carry a packet, it can tell its host so with an ICMPv6 "Destination Unreachable". Common
are code 0, no route, if it does not know the key or cannot set up a session, and code 5 if the source is
not its own address. Whether it does so is its own choice. So is how often it sends errors at all, "Packet
Too Big" included, but [RFC4443] demands some limit. It also says which packets must not be answered with
either.

**These answers stay at home.** A node MUST NOT send an ICMPv6 message that it makes for its host, "Packet
Too Big" included, into the mesh. It goes only to its own host. One exception is accepted. A host that
forwards packets for others may get one whose source is forged to be the address of another node. The answer
goes to that address, so the host hands it back to the node, which may carry it like any packet. A node that
follows Section 4.3 discards it at the other end.

## 6. DNS

A node may answer DNS queries of its host, for example to turn names into addresses (FRC-1703). A gateway
passes on those of other machines (FRC-1704). But a query can also arrive over the mesh, in a packet like
any other. A node MUST NOT answer such a query, neither with a DNS service for its host nor with one for
machines behind it. That includes a service that only passes queries on, since the one it asks cannot see
where they came from. Everyone could otherwise find out which names the node knows, and use it to look up
others. Whoever sends such a query gets no answer to it, but may get an ICMPv6 "Port Unreachable" from the
host.

## 7. Conformance

IPv6 over FIPS is optional. An implementation of FIPS version 1 conforms without it. One that has it MUST
conform to this document. Nothing in the protocol tells a node whether another one has it. A shim to a node
that does not have it is discarded there, as is everything for a port that nobody uses.

## 8. Security considerations

**What the source address proves.** A packet was sent by a node whose node address begins with the last 15
bytes of its source address. Nobody on the way can forge that. Someone who makes two keys with the same IPv6
address, with an effort of about 2^60 steps, can use one for the other. To pass for somebody else takes
about 2^120 (FRC-1101). A program that wants to be certain asks its node for the public key.

It does not prove which program or machine behind that node has sent the packet. A gateway, which lets
machines without FIPS reach the mesh (FRC-1704), sends all their packets under its own address.

**The host is open to the whole mesh.** Whoever can set up a session with a node can send packets to every
port of its host. That the node has refused someone as a neighbor (FRC-1201) does not help, because sessions
also come by way of others. Services that listen on all addresses can then be reached. The host's firewall
has to prevent that, and FRC-1702 describes one. The only thing that this document filters is Section 4.3.

**Other ICMPv6.** A peer can still send errors about its own connections with the host, and it could end
those anyway. Router advertisements and redirects have no effect, since a host accepts them only from
link-local addresses [RFC4861]. Messages of neighbor discovery can get through. What the host does with them
is up to it.

**Congestion marks** can be set or removed by every node on the way. That can slow down a connection. Such a
node could also just drop packets.

**The path MTU can be forged** by a node on the way, and with a false signal by anyone (FRC-1501). Packets
then get smaller than necessary or are lost. How far down it can be pushed depends on the least value that
the node still believes.

**Room for keys and sessions** is limited. Others can use it up by setting up many sessions. The host then
may not reach a node with which there is no session yet. That is why a node should not forget the keys of
its sessions.

**Common mistakes:**

- Taking the source from somewhere else than the session.
- Giving the host a packet with another destination than the node's own address.
- Marking a packet that does not understand marks.
- Comparing the IPv6 address with all 16 bytes of a node address, or with fewer than 15.
- Telling the host the path MTU instead of the IPv6 MTU.
- Checking an ICMPv6 error only if it comes right after the IPv6 header.
- Sending an answer for the host into the mesh.

## 9. Privacy considerations

**The nodes on the way** see which two nodes have a session, and when and how much they send. They cannot
see that it is IPv6, but the length of a message shows that of the packet.

**The other end** learns the traffic class, the flow label and the hop limit of each packet, as the host has
set them. It does not learn which of several machines behind the node it comes from. A node has the same
address in every session, so all its traffic can be recognized as that of one node.

**Everyone with a session** can find out by trying which services a host has.

## 10. Registries

This document creates one registry. The registry page has its current content and the rules that apply to
it. Its policy is FRC Required. Port 256 is in the registry of session ports (FRC-1501).

### 10.1 IPv6 shim formats

- **What the values identify**: how an IPv6 packet is packed, in the first byte of a shim (`u8`, Section 2).
- **Unknown values**: the receiver discards the shim. A sender cannot find out which formats a node knows,
  so a new one does not work with older nodes.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `0x00` | Without addresses and length | Section 2 |

## 11. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1101, "Identity and Addressing Version 1", for the IPv6 address of a node.
- FRC-1201, "FIPS Mesh Protocol Version 1", for `CE` and the path MTU.
- FRC-1501, "FIPS Session Protocol Version 1".
- [RFC3168] "The Addition of Explicit Congestion Notification (ECN) to IP", RFC 3168.
- [RFC4443] "Internet Control Message Protocol (ICMPv6) for the Internet Protocol Version 6 (IPv6)
  Specification", RFC 4443.
- [RFC8200] "Internet Protocol, Version 6 (IPv6) Specification", RFC 8200.

For context:

- FRC-1301, "Transports Version 1", for the link MTU.
- FRC-1702, "IPv6 Host Integration Version 1".
- FRC-1703, ".fips Names Version 1".
- FRC-1704, "Gateway Version 1".
- [BIP340] "Schnorr Signatures for secp256k1", Bitcoin Improvement Proposal 340, for the keys in Appendix A.
- [RFC4861] "Neighbor Discovery for IP version 6 (IPv6)", RFC 4861.
- [RFC8201] "Path MTU Discovery for IP version 6", RFC 8201.

## Appendix A. Test vectors

The keys are those of the first two test vectors of [BIP340].

| Node | Node address | IPv6 address |
| ---- | ------------ | ------------ |
| A | `7c79f3071e28344e8153bf6c73c294eb` | `fd7c79f3071e28344e8153bf6c73c294` |
| B | `4fbdbf30768ac87343fc0ebf5a5ed37c` | `fd4fbdbf30768ac87343fc0ebf5a5ed3` |

### A.1 A packet and back

The host of A sends B a UDP packet from port 49152 to port 7 with the content `FIPS`. The traffic class is
`0xBA`, in which ECN is `10`, the flow label `0x12345`, and the hop limit 64.

| | Bytes |
| - | ----- |
| The packet, 52 bytes | `6ba12345000c1140fd7c79f3071e28344e8153bf6c73c294fd4fbdbf30768ac87343fc0ebf5a5ed3c0000007000c2d5846495053` |
| The shim, 19 bytes | `006ba123451140c0000007000c2d5846495053` |
| With the two ports before it, each 256 as a `u16le` | `00010001006ba123451140c0000007000c2d5846495053` |
| What B makes of it with `CE` | `6bb12345000c1140fd7c79f3071e28344e8153bf6c73c294fd4fbdbf30768ac87343fc0ebf5a5ed3c0000007000c2d5846495053` |

Without `CE`, B gets the same packet as A has sent. The frame on a link is 129 bytes long.

### A.2 Special cases

| To | Shim | `CE` | Packet |
| -- | ---- | ---- | ------ |
| B | `00000000003b40`, with a wrong version and no payload | With or without | `6000000000003b40fd7c79f3071e28344e8153bf6c73c294fd4fbdbf30768ac87343fc0ebf5a5ed3` |
| A | `00601000003b01`, with ECN `01` | Without | `6010000000003b01fd4fbdbf30768ac87343fc0ebf5a5ed3fd7c79f3071e28344e8153bf6c73c294` |
| A | The same | With | `6030000000003b01fd4fbdbf30768ac87343fc0ebf5a5ed3fd7c79f3071e28344e8153bf6c73c294` |
| A | `00603000003b01`, already marked | With or without | The same as in the row before |

The first is also accepted with another source port, such as `0000000100000000003b40`.

- A receiver discards the shims `00600000003b`, which is too short, and `01600000003b40`, whose format is
  not known.
- A sender does not pack the first 39 bytes of the packet in A.1, nor that packet with `4b` as its first
  byte.

### A.3 Too large

The only transport of A is UDP with a link MTU of 1280, so its own IPv6 MTU is 1203. It has a session with B
and knows that the path MTU is 1200, so the IPv6 MTU to B is 1123.

| Packet from the host | What happens | MTU in "Packet Too Big" |
| -------------------- | ------------ | ----------------------- |
| 1123 bytes to B | It is sent | |
| 1124 bytes to B | It is too large, or is divided | 1123 |
| 1204 bytes to another node | It is too large, or is divided | 1203 |
| 1300 bytes to another node | It is too large | 1280 |

### A.4 ICMPv6 errors

B sends A an error of type 1. What A does depends on the packet that is quoted in it:

| Quoted packet | A |
| ------------- | - |
| From A to B | Gives it to its host |
| From A to a third node | Discards it |
| From B to A | Discards it |
| Only its first 30 bytes | Discards it |
