---
FRC: "1000"
Title: FIPS Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

FIPS, the Free Internetworking Peering System, is a network made only of its own nodes. They connect to each
other over whatever is there, find their way without a central server or an assigned address, and encrypt
what they send each other from end to end. This document is the way in to its specification, the FIPS
Requests for Comments (FRCs). It describes how the parts of FIPS version 1 work together, lists the
documents that specify them, and says which of them a node has to implement.

## 1. Overview

### 1.1 What FIPS is

A FIPS node is a program on a computer. It has a key pair that it made itself, and its public key is all
there is to its identity. Nobody assigns it an address or registers it.

It has *links* to a few other nodes, its *peers* or *neighbors*. A link can run over the Internet, a local
network, Bluetooth, Tor or something else. Together the nodes and links form a mesh. Two nodes in it can
talk to each other however far apart they are, and even if they have no kind of connection in common,
because the nodes in between pass their traffic on.

```text
        +--------+  Ethernet  +--------+  Internet  +--------+
        | node A | ---------- | node B | ---------- | node C |
        +--------+            +--------+            +--------+
                                  |                     | Bluetooth
                                  | Tor                 |
                              +--------+            +--------+
                              | node D |            | node E |
                              +--------+            +--------+

        A and E are not connected. B and C pass their traffic on.
```

Programs can use the mesh through IPv6, as if all nodes were on one cable, or send their own messages
through it.

### 1.2 The layers

```text
   +--------------------------------------------------------------+
   |  IPv6 over FIPS (FRC-1701)   |   other services              |
   +--------------------------------------------------------------+
   |  Sessions: encrypted from end to end (FRC-1501)              |
   +--------------------------------------------------------------+
   |  The mesh: tree, filters, lookup, forwarding                 |
   |  (FRC-1401, FRC-1402, FRC-1403, FRC-1404)                    |
   +--------------------------------------------------------------+
   |  Links: encrypted between neighbors (FRC-1201 to FRC-1203)   |
   +--------------------------------------------------------------+
   |  Transports: UDP, TCP, Ethernet, Bluetooth ... (FRC-1301)    |
   +--------------------------------------------------------------+

   Under all of it: keys and addresses (FRC-1101)
```

**Identity.** From the public key everyone can compute the node's other names: a *node address* of 16 bytes,
by which the mesh finds it, an IPv6 address, and a text form for people, the *npub*. Whoever has the secret
key is the node (FRC-1101).

**Transports** carry packets between two machines. FIPS needs very little from them: a packet arrives whole
or not at all. So nearly anything will do, and the layers above need not know what it is (FRC-1301).

**Links.** In a *handshake*, two peers first prove to each other that they have the keys they claim, and
agree on new keys for this link. From then on everything between them is encrypted. Each notices when the
other is gone (FRC-1201). They also measure how good the link is (FRC-1202). A link can have several
*paths*, such as a cable and Wi-Fi, and change from one to another (FRC-1203).

**The mesh.** A node does not know the whole mesh. It knows its own place, and a little about what lies
behind each peer:

- *The tree.* The node with the smallest node address is the *root*. Every other node chooses one of its
  peers as its parent, and this makes a tree. The list of node addresses from a node up to the root is its
  *coordinate*. From two coordinates one can compute how far apart two nodes are in the tree (FRC-1401).
- *The filters.* Each node tells its peers which nodes can be reached through it, in a *Bloom filter*. This
  is small and of fixed size, and sometimes says yes to a node that is not there. It limits a mesh of
  version 1 to about 2,000 nodes (FRC-1402).
- *Lookup.* To send something to a node, one needs its coordinate. A lookup asks for it: the question
  travels toward the node, guided by the filters, and the answer comes back signed (FRC-1403).
- *Forwarding.* A node that gets something for another passes it to a peer that is closer to the destination
  in the tree. Since every step is closer, nothing goes in circles once the tree has settled (FRC-1404).

**Sessions.** The two ends of a conversation set up a session between them, across all the links on the way.
It is encrypted with keys that only they have. The nodes in between see where a message goes, but not what
is in it. A session has ports, so that several services can use it (FRC-1501).

**Services.** One is specified in this series: carrying ordinary IPv6 packets, so that programs that know
nothing of FIPS can use it (FRC-1701).

**Finding peers.** A node needs the key and an address of its first peers. It can have them in its
configuration, or find nodes nearby through its transports, which is called *local discovery* (FRC-1301).
Through Nostr, a public network of message relays, it can find the addresses of other nodes, and often open
a path to them through address translators such as home routers (FRC-1601).

### 1.3 How a message gets there

A program on A wants to send an IPv6 packet to E for the first time.

1. The packet has E's IPv6 address. That alone does not say what E's public key is, so A must know the key
   already, for example because the name of E was resolved to it.
2. A looks for E's coordinate. B's filter says that E may be behind it. So the lookup goes to B, from there
   to C and to E. E signs the answer, and it comes back the same way. A now has E's coordinate.
3. A starts a session with E. Three messages go back and forth, and then both have the keys. From these
   messages B and C learn the coordinates of A and E, and remember them.
4. A packs the packet, encrypts it for E, and adds the two node addresses. This is a *datagram*. It chooses
   B as the next step, encrypts the whole once more for the link, as a *frame*, and sends it.
5. B takes off the encryption of the link, sees that it is for E, chooses C, encrypts it for that link and
   sends it on. C does the same.
6. E takes off both, writes A's address into the packet as the sender, and gives it to its operating system.
   The address can be trusted, because only A has the other end of the session.

## 2. The documents

FIPS version 1, which nodes run today, is what these documents specify together:

| FRC | Title | What it specifies | For a node |
| --- | ----- | ----------------- | ------ |
| 1101 | Identity and Addressing Version 1 | Keys, addresses, names, and what the key is used for | required |
| 1201 | FIPS Mesh Protocol Version 1 | Links between neighbors, and the messages on them | required |
| 1202 | Metrics Measurement Protocol Version 1 | How the quality of a link or session is measured | required |
| 1203 | FIPS Multipath Version 1 | Several paths for one link | optional |
| 1301 | Transports Version 1 | What a transport has to do, and six of them | required |
| 1401 | Spanning Tree Protocol Version 1 | The tree, and a node's place in it | required |
| 1402 | Bloom Filter Reachability Version 1 | Which nodes can be reached through which peer | required |
| 1403 | Mesh Lookup Version 1 | Finding the coordinate of a node | required |
| 1404 | Mesh Forwarding Version 1 | Choosing the next step for a message | required |
| 1501 | FIPS Session Protocol Version 1 | Encrypted sessions from end to end | required |
| 1601 | Nostr Rendezvous Version 1 | Finding nodes through Nostr, and opening paths through address translators | optional |
| 1701 | IPv6 over FIPS Version 1 | Carrying IPv6 packets | optional |

Assigned values, such as message types and ports, are on the [registry page](registries.md). How to read the
documents is in FRC-0002.

**Where to start.** After this document, FRC-1101 and FRC-1201 are the base for everything else. FRC-1202
comes next, since the tree and forwarding use what it measures. FRC-1401 to FRC-1404 belong together and are
best read in this order, and FRC-1501 after them. Of FRC-1301 one needs the part about all transports, and
the transports one has.

**Described, but not part of the protocol.** Some things concern only the machine on which a node runs. No
other node notices them, and an implementation can do them in another way. Informational documents describe
one:

| FRC | Title | What it describes |
| --- | ----- | ----------------- |
| 1702 | IPv6 Host Integration Version 1 | How the operating system hands IPv6 packets to the node |
| 1703 | `.fips` Names Version 1 | Names for nodes, and how the machine resolves them |
| 1704 | Gateway Version 1 | How machines without FIPS use the mesh, and are reached from it, through a node |
| 1801 | Native Datagram API Version 1 | How programs send messages through a node without IPv6 |

If this document and the one that specifies something differ, that one is right.

## 3. Conformance

An implementation of FIPS version 1 MUST implement every document of the first table in Section 2 that is
marked "required". No part of such a document is optional unless it says so. It MUST have at least one of
the transports in FRC-1301, and do what that document requires for each it has.

The others are optional. An implementation conforms without them. If it has one of them, it MUST do what
that document requires.

Whoever claims that an implementation conforms to FIPS version 1 MUST also say which transports and which
optional documents it implements. Two implementations can both conform and still have no transports that
connect. Their nodes cannot be peers, but they can reach each other through others.

No message lists what a node has. A node with FRC-1203 asks its peer whether it has that too. An IPv6 packet
to a node without FRC-1701 is discarded there, and the sender is not told.

## 4. What several documents share

Some things run through more than one document. Here is where each begins.

- **Restart.** A node makes a random number when it starts, and sends it in every handshake, of a link or a
  session. When the number changes, others know that it has restarted and forgotten everything (FRC-1201,
  FRC-1501). Its peers then send it their place in the tree and their filter again, and the other ends of
  its sessions give up the old keys.
- **How large a message can be.** Each link has a largest frame. The smallest of these on the way decides,
  and the sender has to find it out. All messages that carry this number count it in the same way
  (FRC-1201). How the sender learns of it is in FRC-1501, and what that means for an IPv6 packet in
  FRC-1701.
- **Whether an announcement has arrived.** The announcements of the tree and the filters are not
  acknowledged. The sender works it out from the reports that its peer sends anyway (FRC-1202), and sends
  them again if need be.
- **Congestion.** A node on the way that has more to send than its link carries can mark a message, and the
  mark arrives with it (FRC-1201). FRC-1701 passes it to the operating system of the receiver, where TCP and
  others react to it. When a node sets the mark is its own choice. FIPS itself does not slow down for it.

## 5. What version 1 leaves open

- **Who may be a peer.** Each node decides for itself whom it accepts. Only what the other side sees of that
  is specified (FRC-1201).
- **How the key is kept**, where, and who can read it. Others notice only whether it is the same after a
  restart (FRC-1101).
- **How a node is configured and watched.**
- **Which name belongs to which key.** FRC-1703 describes one way, by which the public key itself can be the
  name, and each machine can have its own list. A name in such a list means nothing on another machine.

## 6. Security considerations

Each document has its own. This is what only shows when they are put together.

**Two layers of encryption, against two kinds of attackers.** The encryption of the link is against those
who can listen to the transport or write to it. They can stop packets, but not read or forge them. The
encryption of the session is against the nodes in between. They pass on what they cannot read. If they
change it, the other end notices. A few things in a session message are not encrypted, because these nodes
need them, above all the coordinates (FRC-1501). They can change the coordinates, and nobody notices.

**Before there is a link**, a node has to read messages from strangers: the first message of a handshake,
what local discovery finds, and what comes through Nostr. Each document says what a node must not do on the
strength of these.

**A node believes its peers, within limits.** What a peer says about itself is authenticated. What it passes
on about others is not: the ancestors in its coordinate, the content of its filter, the coordinates in a
session message. A peer that lies can draw traffic to itself and lose it, make nodes appear unreachable, or
invent a root and so rearrange the whole tree (FRC-1401). It cannot read the traffic or pretend to be
somebody else to the other end. The answer to a lookup is signed by the node it is about (FRC-1403).

**Signals can be forged.** When a node cannot pass something on, it tells the sender, without a signature.
Anyone who can send into the mesh can make such a signal, so a sender acts on one only within limits
(FRC-1501). Any node on the way can set or remove the mark for congestion.

**Refusing a peer does not keep it out.** A node that does not accept another as a peer can still be reached
by it, through others and in a session. It can refuse the session as well, by the key of the other end, and
what a service allows, it has to decide for itself (FRC-1501).

**One key does everything.** It signs, and it is part of every handshake. FRC-1101 lists each use and shows
why none can be mistaken for another. A new use has to be added to that list, with the same proof. Whoever
steals the secret key is the node, and can also set up a link to it in anybody's name (FRC-1201).

## 7. Privacy considerations

**Those who watch a transport** see which addresses exchange packets, when, and how many. If local discovery
is on, and always over Bluetooth, they also learn the public keys of the nodes nearby. If a node chooses to
announce itself through Nostr, everybody can learn its addresses.

**The nodes on the way** see the node address of the sender and of the receiver in every message. A node
address follows from the public key, so whoever knows the key recognizes it. They often also see where both
are in the tree. A lookup shows this to even more nodes (FRC-1403). FIPS hides what two nodes say to each
other, but not that they talk.

**The same key everywhere.** A node has one key for its links, its sessions, its place in the tree, its
answers to lookups, and what it signs for Nostr. Whatever it does in one of these can be connected with all
the others. There is one exception: the outermost layer of a message by which two nodes open a path through
Nostr is signed with a key that is used only once, so it does not say who sent it, although a relay can
often tell (FRC-1601). Someone who wants two separate identities needs two nodes.

## 8. References

The documents marked "required" in Section 2 are needed to implement FIPS version 1, together with:

- FRC-0002, "How to Read an FRC".
- The FIPS registry page, for the assigned values and the rules for using them.

For context:

- FRC-0001, "The FRC Process".
- The other documents in the two tables of Section 2.
