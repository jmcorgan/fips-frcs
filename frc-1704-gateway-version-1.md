---
FRC: "1704"
Title: Gateway Version 1
Category: Informational
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

A printer or a television cannot run FIPS, and on a phone or a laptop perhaps nobody has installed it. But
they may be in the same local network as a machine that does run it. This document describes how such a
machine can be a gateway: how the others reach nodes in the mesh through it, and how nodes in the mesh can
reach a service on the local network. To the mesh, a gateway is an ordinary node, so nothing here is
required. The document explains the idea and its consequences, and names some choices of the reference
implementation. How to install and set up that one is in its own documentation.

## 1. Overview

To reach a FIPS node one needs two things that a machine without FIPS does not have: something that turns a
`.fips` name into an address (FRC-1703), and an interface that carries packets for that address into the
mesh (FRC-1702). A gateway provides both for a whole local network. It is a program on a machine that is in
that network and also runs a FIPS node.

```text
        local network                                mesh

   +--------+          +---------------------+
   | laptop | -------- | gateway + FIPS node | ======== node N
   +--------+          +---------------------+
   +---------+              |
   | printer | -------------+

   outbound:  laptop  -->  gateway  -->  node N
   inbound:   node N  -->  gateway  -->  printer
```

It works in two directions, which do not depend on each other:

- **Outbound**: machines in the local network open connections to nodes in the mesh.
- **Inbound**: nodes in the mesh open connections to chosen services in the local network.

**What the mesh sees** is only the gateway's node. All connections come from its address, and go to its
address. Which machine is behind it cannot be seen. It is much like a home router, which lets a whole
household use one address on the Internet.

## 2. Outbound

### 2.1 Why addresses have to be exchanged

The laptop could send packets for the FIPS address of N to the gateway, if it had a route for it. But that
is not enough:

- The node on the gateway can send to N only if it knows N's public key, which cannot be computed from the
  address. It learns the key when somebody looks up the name through it (FRC-1703).
- FIPS does not carry the source address of a packet. N would see the address of the gateway's node
  (FRC-1701). The checksum in the packet, which was computed with the laptop's address, would then be wrong.
  That is why a node refuses such packets (FRC-1702).

So the gateway does two things: it answers the DNS question of the laptop, and it changes the addresses in
the packets.

### 2.2 How it goes

The gateway has a *pool* of IPv6 addresses that are used nowhere else, and that lead to the gateway. It
lends them out:

```text
   laptop                    gateway                         node N
      |                         |                               |
      | --- N.fips? ----------> |  asks its own node:           |
      |                         |  N is fd7c:79f3:...           |
      | <-- fd01::5 ----------- |  lends out fd01::5 for N      |
      |                         |                               |
      | === to fd01::5 =======> | === to fd7c:79f3:... =======> |
      |                         |     from the gateway's node   |
      | <== from fd01::5 ====== | <== answer ================== |
```

1. The laptop asks for `N.fips`. Its question gets to the gateway, usually because the router of the network
   passes on all questions for `.fips`.
2. The gateway asks the DNS server of its own node. This way the node learns the key of N. It does so every
   time, even if N already has a pool address, so that the node does not forget the key.
3. It takes a free address from the pool, notes that it stands for N, and gives it to the laptop as the
   answer. The answer is valid only for a short time, for example 60 seconds.
4. The laptop sends to that address. The gateway replaces the destination by N's real address and the source
   by that of its own node. The packet then goes into the mesh like any other from this machine.
5. The answers of N go back the same way, with the addresses changed back. The operating system does this by
   itself, with the same mechanism by which a router translates addresses.

If several machines ask for N, they get the same pool address.

### 2.3 Lending and taking back

A pool is small compared to the number of names. A name can be just a public key, an *npub* (FRC-1703), and
making one up costs nothing. So the gateway takes addresses back:

- **When.** When no connection has used the address for some time, and no answer that names it can still be
  valid anywhere.
- **Not at once.** A machine may still have the old answer. If the address were given to another name right
  away, that machine would talk to the wrong node. So a returned address rests for a while, and the others
  are used first.
- **After a restart** the gateway no longer knows what it has lent out. A machine with an old answer is
  refused until it asks again. The gateway should then begin with addresses that it has not used lately, for
  the same reason.

The gateway should also limit how many addresses it lends and how fast. Otherwise a single machine that asks
for one made-up npub after another uses up the pool for all. If it has none to give, it answers with a DNS
error, and names that are already in use go on working. If the limits are for the gateway as a whole, as in
the reference implementation, a single machine can still keep the others from getting new names.

An answer should be given only when the translation is in place. Otherwise the first packet of the laptop is
refused.

### 2.4 What the local network needs

- Questions for `.fips` have to get to the gateway.
- The pool has to lead to the gateway: by a route, or because the gateway is the router anyway.
- The machines have to use IPv6. Some, Android phones among them, ask for an IPv6 address only if they have
  one themselves that is not merely local. In a network without IPv6 from the provider this is the hardest
  part: the router then has to give them such an address, although it leads nowhere.

The pool can be any range that is used nowhere else in the local network. In the examples it is from
`fd00::/8`, like the FIPS addresses themselves. That works, since the gateway's route for the pool is more
specific, but then a pool address cannot be told from a FIPS address by looking at it.

## 3. Inbound

For each service that the mesh is to reach, whoever runs the gateway sets up a *port forward*: a port on the
FIPS address of the gateway's node, and the address and port of a machine in the local network. That has to
be an IPv6 address, since the gateway changes the addresses in a packet but does not turn IPv6 into IPv4.

```text
   node N  ==>  gateway's FIPS address, port 8080  -->  printer, port 80
```

A connection to that port is passed on to the printer. The gateway replaces the destination by the printer's
address, and the source by its own address in the local network, so that the answers come back to it. The
printer therefore sees every connection as coming from the gateway, and does not know which node is behind
it.

In the local network, a node in the mesh can reach only these ports. It cannot send to a pool address or to
any other machine there, because everything that comes out of a session has the gateway's own node as its
destination (FRC-1701). The services of the gateway machine itself are as open as on any other node
(FRC-1702).

## 4. Security considerations

**The gateway answers for everybody behind it.** To the mesh, all their traffic is that of the gateway's
node. A node that lets the gateway in lets all of them in, and what one of them does wrong, the gateway has
done. The encryption of FIPS ends at the gateway. The gateway can read what passes, and so can anyone who
can listen in the local network, unless the program itself encrypts, for example with HTTPS.

**A port forward is open to the whole mesh.** Refusing a node as a peer does not keep it out (FRC-1000). A
firewall that only protects the gateway itself does not help either, because these packets are passed on and
not delivered there. Whoever wants to restrict a port forward needs a rule for forwarded traffic. The
printer cannot tell the nodes apart, since it sees only the gateway. It can only ask everybody for a
password.

**The machines behind it share everything.** They share the pool, and also the place in which the node
remembers keys (FRC-1703). One of them can use up either. Connections that are running are not affected.

**The gateway answers no questions from the mesh.** FRC-1701 forbids a node to answer DNS questions that
come over the mesh, and this includes the gateway's DNS server. FRC-1703 gives the reasons.

**Only the local network should get in.** The gateway should pass on packets for the pool only if they come
from the local network. Otherwise a machine elsewhere that can send packets to it could use the mesh through
it, or slip into a connection of others.

## 5. Privacy considerations

**The mesh** cannot tell the machines behind a gateway apart, but may guess from the traffic that there are
several.

**The gateway** sees which machine looks up which name and connects to which node, and when.

**Others in the local network** can find out a little: whoever asks for a name can see from the answer
whether it was already in use, and so whether somebody else has asked for it lately. DNS questions in the
local network are usually not encrypted.

## 6. References

- FRC-1000, "FIPS Version 1".
- FRC-1701, "IPv6 over FIPS Version 1", for everything the mesh sees of a gateway.
- FRC-1702, "IPv6 Host Integration Version 1".
- FRC-1703, "`.fips` Names Version 1".

## Appendix A. The reference implementation

It is a program of its own beside the node, `fips-gateway`, and runs on Linux only. It uses the packet
filter of the kernel for the translation. How to set it up is in the directory `docs` of its repository,
<https://github.com/jmcorgan/fips>.

| What | Value |
| ---- | ----- |
| How long an answer is valid | 60 s |
| How long an unused address is kept after that | 60 s |
| Names in use at the same time | at most 1,000. One more replaces the oldest that no connection has used yet |
| New names | 50 at once, then 10 a second |
| Pool in the example configuration | `fd01::/112`, 65,535 addresses |
