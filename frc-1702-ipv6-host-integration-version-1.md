---
FRC: "1702"
Title: IPv6 Host Integration Version 1
Category: Informational
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

FRC-1701 says how IPv6 packets travel between two FIPS nodes. This document describes the other half: how a
packet gets from a program to the node on the same machine, and from the node to a program. It covers the
virtual network interface, the route, packet sizes, the error messages the operating system gets, and what a
firewall can do. No other node can see any of it, so nothing here is required. It describes what the
reference implementation does, for people who run a node, build it into an application, or write their own.

## 1. Overview

Programs do not know FIPS. They open an ordinary IPv6 connection, and their operating system sends the
packets out through some network interface. So a node gives the operating system a *virtual* one, a TUN
interface. It looks like a network card, but whatever is sent into it arrives at the node, and whatever the
node writes to it the operating system takes for a packet that has come in.

```text
        programs
            |
   operating system's IPv6 stack
            |        route: fd00::/8
      TUN interface   fd12:3456:...   (the node's own address)
            |
        FIPS node  ===== sessions =====>  other nodes
```

Three settings make this work: the interface has the node's IPv6 address, a route sends all FIPS addresses
into it, and its largest packet is small enough. All FIPS addresses begin with the byte `0xFD` (FRC-1101),
so one route for `fd00::/8` is enough. All other traffic of the machine goes where it went before.

A node can also run without all this. It then takes part in the mesh and passes on the traffic of others,
but programs on its machine cannot use IPv6 over it.

**With the interface, every node in the mesh can reach the services on this machine**, unless a firewall
prevents it. Section 6 is about that.

In this document, *the host* is the machine and its operating system. *The node* is the FIPS program on it.

## 2. The interface

### 2.1 Setting it up

When it starts, the node creates the interface, gives it its own IPv6 address with the prefix length 128,
sets its MTU, brings it up and adds the route. The MTU is the size of the largest packet the host will send
into it. The node needs the right to configure network interfaces for this.

What happens if something is in the way:

- **IPv6 is switched off on the host**, or a step fails. The node runs on without the interface.
- **There is already an interface of that name** (on Linux, where the name can be chosen). If it is of
  another kind, or another program is using it, the node does not touch it and runs on without one. It takes
  over a TUN interface that an earlier run has left behind.
- **`fd00::/8` already leads somewhere else**, for example to a second node on the same machine. The route
  then cannot be added, and the node runs on without the interface. Windows accepts both routes.
- **The interface disappears later**, because someone deletes it. The node keeps running, and creates it
  again only when it is restarted.

When the node stops, it takes away what it has added. On FreeBSD the interface can stay, switched off, and
the next start uses it again.

### 2.2 The route

Everything for `fd00::/8` goes to the node, if there is no more specific route. That range is not only for
FIPS. Any network can use a part of it for its own purposes, as *unique local addresses* ([RFC4193]). If a
machine is in such a network, its more specific route wins, and both work.

Linux can have several routing tables, and some VPN programs use one of their own that is asked before the
main one. So that they do not take the FIPS traffic, the node adds a rule by which the main table is asked
first for `fd00::/8` (a *policy rule*). As a side effect, another network in this range whose route is only
in such an extra table cannot be reached while the node runs.

### 2.3 Who owns the interface

On a phone, only an app may open a TUN interface, and only through the system's VPN service. So an
application that has the node built in can bring its own. The node then creates none. The application passes
packets to the node through one queue and takes packets from it through another. Both have a limit. If the
application does not take packets out fast enough, further ones are lost. If the node is behind, the
application has to wait.

The application then has to do some things itself, which the node does for its own interface: set the
address, the route and the MTU, pass on only packets for `fd00::/8`, hand back those for the node's own
address, and lower the segment size of TCP in both directions (Section 4.2). If DNS questions arrive in its
interface, it has to pass those for `.fips` to the node's DNS server (FRC-1703), since otherwise the node
does not learn the keys. It gets the same error messages as an operating system.

## 3. Packets

### 3.1 From the host

For each packet from the host, the node asks in this order:

1. **Is it IPv6?** If not, it is discarded.
2. **Is it for `fd00::/8`?** If not, the host has a wrong route. The node answers "no route".
3. **Is it from this node's own address?** The source address is not sent over the mesh. The other end puts
   in the address of the node the session is with (FRC-1701). A packet with another source, for example from
   a machine for which this one is a router, would arrive with the wrong one. The node answers "source
   address refused".
4. **Does it fit?** See Section 4.
5. **Is the public key of the destination known?** The address is computed from the key, and not the other
   way round, so the node has to know the key already. Usually it does, because the program has just looked
   up a name (FRC-1703). If not, it answers "no route".
6. **Is there a session?** If there is, the packet goes out. If not, the node starts one (FRC-1501), after a
   lookup if it needs one (FRC-1403), and keeps the packet meanwhile.

**Packets that wait.** Setting up a session takes a moment, and the first packet of a connection should not
be lost for that. The reference implementation keeps up to 16 packets for each destination and for up to 256
destinations. If the lookup or the session fails, it answers them with "no route", within the limit of
Section 5, so that the program learns of it at once and does not have to wait for its own timeout. It also
does so when nothing has come of it after about 50 seconds. While the node has no peers, and for 30 seconds
after it has got the first, it keeps packets even if it knows no way, since that can change quickly.

A packet to the node's own address never leaves the host. Most systems do not send it to the interface at
all, and otherwise the node hands it back.

### 3.2 To the host

A packet from a session is given to the host with both addresses filled in: the source is the node at the
other end, and the destination is this node (FRC-1701). Section 6 says what a firewall can make of that.

If the host does not take packets as fast as they come, they wait in a queue. When it is full, further ones
are lost. The reference implementation has room for 4,096.

FRC-1701 has the node hold back one kind of packet: error messages about traffic that this host never had
with the sender. DNS queries from the mesh are also not answered (FRC-1701, FRC-1703).

## 4. Sizes

### 4.1 How large a packet can be

Every IPv6 link has to carry packets of 1,280 bytes ([RFC8200]), and an operating system does not use IPv6
on an interface with less. So the interface has an MTU of 1280. On its way into a frame a packet gets 77
bytes longer (FRC-1701), so it fits if all transports of the node carry frames of at least 1,357 bytes. That
is what UDP is set to if nothing else is configured. A larger MTU makes sense only if the whole way carries
more.

If the way to a destination is narrower than that, the node has two means. It can divide a packet of up to
1,280 bytes into fragments, which the receiving host puts together again. A few packets cannot be divided,
for example those with a Hop-by-Hop or Routing header, and these do not get through. Larger packets come
only if the interface has been given a larger MTU. For these the node tells the host "packet too big", and
the host sends smaller ones. FRC-1701 has the rules.

### 4.2 TCP

Fragments work, but they are slow, and one that is lost costs the whole packet. TCP can avoid them. When a
connection is opened, each side says in its first packet, the SYN, how much data it wants in one packet.
This is the *maximum segment size*, or MSS. The node reads these packets as they pass, in both directions,
and lowers the value if it is too large for the mesh. It then corrects the checksum. It never raises the
value.

The largest MSS for a frame size `t` is `t - 77 - 40 - 20`: less what FIPS needs, the IPv6 header and the
TCP header. The node takes the smaller of two:

- the one for the smallest frame size of its own transports;
- the one for the path to this destination, if it knows it, for example from a lookup, from the other end of
  the session, or because the destination is a direct peer. If it does not know, it assumes a frame size of
  1,280 bytes, to be on the safe side. That gives an MSS of 1143.

A SYN that has waited for a session (Section 3.1) is adjusted once more when it is sent, because the path is
often known only then.

Reports about the path can be false. Most come from nodes on the way, but one kind can come from anyone
(FRC-1501). So the node ignores values below 256 bytes. A false report can thus make a connection slow, but
not useless.

This works only for TCP packets that the node can read, and only for the MSS. A connection may still send a
packet that is too large, and Section 4.1 then applies.

## 5. Errors

When the node cannot send a packet, it tells the host with an ordinary ICMPv6 message ([RFC4443]):

| Message | Code | When |
| ------- | ---- | ---- |
| Destination Unreachable | 0, no route | Outside `fd00::/8`; no key known; no way found; no session possible |
| Destination Unreachable | 5, source address refused | The source is not this node's address |
| Packet Too Big | 0 | Larger than the way allows |

The sender of a Destination Unreachable is the node's own address. For a Packet Too Big it is the
destination of the packet that was too big, because some systems ignore such a message from one of their own
addresses. If that packet was larger than 1,280 bytes, the MTU in the message is never below 1280, since a
host would ignore that ([RFC8201]).

Not every packet gets an answer. As [RFC4443] demands, there is none to an error message, to a redirect, to
a packet for a multicast address, or to one without a proper source. Otherwise two machines could go on
sending each other errors for ever. The number of answers is also limited, in the reference implementation
to about ten a second after the first ten.

These messages are for the node's own host only, and are not sent over the mesh. FRC-1701 has the rule and
its one exception.

## 6. What the mesh can reach

**This is the most important thing to know when you run a node.** The mesh is one flat network. Any node in
it can set up a session with yours, also one that you have refused as a peer, because others pass its
traffic on. The node checks who the sender is, but except for some error messages (Section 3.2) it lets
everything through to the host. If a service on your machine listens on all addresses, as many do, the whole
mesh can use it, unless a firewall says otherwise.

A firewall on the interface can rely on three things:

- **The source address is true.** It belongs to the node with which the session is. A rule for this address
  is a rule for this key. The one exception is the messages that the node itself writes to the interface
  (Section 5).
- **The destination is always this node.** Nobody can get through this machine to others behind it, unless
  it forwards ports, as a gateway does (FRC-1704).
- **Answers look like answers.** The firewall can recognize what belongs to a connection that the host has
  opened, as on any other network.

So the usual set of rules is: let in what belongs to connections of the host, let in ping, and refuse
everything else, except the services that you want to offer, if you like only to certain addresses. The
Linux packages of the reference implementation bring such rules, but they are off until you switch them on,
while the interface is on from the start. On OpenWrt they are active from the start. On other systems, the
host's own firewall decides. The rules name the interface, `fips0`. If it has another name, they protect
nothing until they are changed.

An application that brings its own interface (Section 2.3) has to think of this itself.

## 7. Security considerations

Section 6 describes the largest risk, services that are open without anyone meaning it.

**A true source is not a permission.** A rule still has to say which node may use which service.

**What a node on the way can do.** It can make the paths look narrower than they are, so that connections
send small packets, or it can mark packets as congested, so that they send slowly (FRC-1501, FRC-1701). The
first can also be done by others, with a false signal. It cannot read or change the packets.

**Common mistakes** when writing this for another system:

- Setting an MTU below 1280.
- Adjusting the MSS in one direction only. A connection that is opened from the other side is then not
  covered.
- Forgetting the TCP checksum.
- Answering an error message with an error message.
- Accepting packets with a foreign source address from the host.

## 8. Privacy considerations

The address of the interface follows from the node's public key. Every program on the machine can read it,
and it is in every log of a connection over it. Anyone who sees such a log and knows the key can tell which
node it was, on this machine and on every machine it has contacted.

## 9. References

- FRC-1701, "IPv6 over FIPS Version 1", for everything another node can see.
- FRC-1101, "Identity and Addressing Version 1", for the address.
- FRC-1403, "Mesh Lookup Version 1".
- FRC-1501, "FIPS Session Protocol Version 1".
- FRC-1703, "`.fips` Names Version 1".
- FRC-1704, "Gateway Version 1".
- [RFC4193] "Unique Local IPv6 Unicast Addresses", RFC 4193.
- [RFC4443] "Internet Control Message Protocol (ICMPv6) for the Internet Protocol Version 6 (IPv6)
  Specification", RFC 4443.
- [RFC8200] "Internet Protocol, Version 6 (IPv6) Specification", RFC 8200.
- [RFC8201] "Path MTU Discovery for IP version 6", RFC 8201.

## Appendix A. The reference implementation

| What | Value |
| ---- | ----- |
| Whether there is an interface | `tun.enabled`: off, but on in the configuration that the packages install |
| Its name | `tun.name`: `fips0`. macOS and FreeBSD choose it themselves (`utun` or `tun` with a number), and on Windows it is `FIPS` |
| Its MTU | `tun.mtu`: 1280 |
| Policy rule on Linux | priority 5265 |
| Waiting packets for each destination | 16, the oldest is dropped |
| Destinations with waiting packets | 256 |
| Queue to the host | 4,096 packets |
| Queue from the host | 1,024 packets |
| Limit for Packet Too Big | 10 at once, then one every 100 ms, for each source address |
| Limit for Destination Unreachable | 10 at once, then 10 a second, for the whole node |

On macOS and FreeBSD, each packet at the device has four bytes before it with the address family: 30 on
macOS, 28 on FreeBSD, the highest byte first. On Linux and Windows there is only the packet.
