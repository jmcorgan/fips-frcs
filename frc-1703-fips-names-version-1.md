---
FRC: "1703"
Title: .fips Names Version 1
Category: Informational
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

Programs want names, not addresses. This document describes how a name that ends in `.fips` becomes the IPv6
address of a FIPS node. The name can contain the node's public key, and then it means the same everywhere.
Or it is a short name from a list that every machine keeps for itself. A small DNS server in the node gives
the answers. Nothing of this is sent over the mesh, and nothing here is required. It describes what the
reference implementation does, so that names look the same in all implementations.

## 1. Overview

A FIPS node is known by its public key. People and programs write it as an *npub*, a text of 63 characters
that begins with `npub1` (FRC-1101). From the key follows an IPv6 address, with which ordinary programs can
reach the node (FRC-1701). A name puts the two together:

```text
   npub1lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmus6gq266.fips
   gateway.fips
```

The first can be typed on any machine that has a FIPS node, and always means the same node. The second works
only where somebody has written down which npub `gateway` stands for.

```text
   browser          operating system's resolver        FIPS node
      | --- gateway.fips? ---> |                            |
      |                        | ------ gateway.fips? ----> |  looks in its list,
      |                        | <-- fd7c:79f3:71e:... ---- |  computes the address,
      | <- fd7c:79f3:71e:... - |                            |  remembers the key
      |                                                     |
      | ================ packets to that address =========> |
```

**It also tells the node the key.** This is as important as the address. The node needs the public key to
set up a session, and it cannot compute it from the address. So when it answers, it remembers the key. A
program that uses the address without having looked up a name may get "no route" (FRC-1702).

**A name is computed, not looked up.** The node asks nobody. So it does not know whether such a node exists
or can be reached, and gives an address for any well-formed key.

## 2. Names

A name has exactly two parts, or *labels*, and the second is `fips`. Capital and small letters are the same.
The first label is one of two things.

### 2.1 A public key

The label is the npub of the node, as FRC-1101 has it written. It is accepted if it is:

- a Bech32 text ([BIP173]) with the prefix `npub`. The newer checksum, Bech32m, is not accepted;
- exactly 32 bytes long when decoded, and the four bits that are left over are zero;
- the X coordinate of a point on the curve secp256k1.

Before it is decoded, all its letters are made small. Some DNS resolvers mix capital and small letters in a
query on purpose, as a protection against forged answers, and that does no harm here. These rules leave each
key exactly one name of this kind, apart from the case of the letters, so caches and access lists can
compare names as DNS does. Its 63 characters are the most that a DNS label can hold.

**The name lasts as long as the key.** If a node makes a new key at every start, its name changes too. The
old one still gives an address, but nobody has it any more. The reference implementation does this unless it
is told to keep its key, so a node that others are to find by name has to be set to keep it.

### 2.2 A short name

A short name is 1 to 63 letters, digits and hyphens. It does not begin or end with a hyphen, and does not
begin with `npub1`, so it can never be taken for a key.

What it stands for is in a list on the machine:

- names that the configuration of the node gives to its peers;
- a *hosts file*, with one name and one npub on each line. Lines that begin with `#` are comments.

```text
# name        npub
gateway       npub1lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmus6gq266
```

If both have a name, the hosts file wins. A line that is not correct is skipped, also one with a comment
after the npub. When the file changes, the node reads it again before the next answer, and does not have to
be restarted. Programs may still use the old answer until it runs out.

**A short name means something only on this machine.** On another, `gateway.fips` can be another node or
nothing. To tell somebody else how to reach a node, use the npub.

### 2.3 Names with more parts

`www.npub1….fips` or `printer.home.fips` have three labels. In version 1 they mean nothing, and there is no
such name.

## 3. The answers

The node has a small DNS server ([RFC1035]). It answers over UDP, and only for `.fips`:

| Question | Answer |
| -------- | ------ |
| `AAAA`, for a name that is correct | One record with the address. The node remembers the key |
| Another type, such as `A`, for a name that is correct | No record, but no error: the name exists and has only an IPv6 address |
| Any type, for a `.fips` name that is not correct or not in the list | The name does not exist (NXDOMAIN) |
| Any type, for a name outside `.fips` | The name does not exist (NXDOMAIN) |

An answer is valid for 300 seconds, if nothing else is configured. The key is remembered before the answer
is sent, so the first packet of the program already finds it. The node remembers up to 10,000 keys, and
forgets the one that has not been used for the longest time. It also forgets them when it is restarted. If
the operating system still has the answer then, a program may get "no route" until the name is looked up
again.

Because of the last row, this server cannot be the only one of a machine. It would deny every other name.
The resolver of the operating system has to send it only the questions for `.fips`, and all others
elsewhere. This is called *split DNS*. Most resolvers can do it. The packages of the reference
implementation bring the settings, except on Windows, and on some systems they have to be switched on.

**Some details for those who write a DNS client or server for this:**

- All answers in the table are authoritative, also "does not exist". They repeat the question as it was,
  capital letters included, and copy the flags RD and CD.
- An answer without a record has no SOA record. So resolvers do not remember it, and ask again each time.
- There is no DNS over TCP. No answer is longer than 299 bytes.
- A question can come with an EDNS record. It is ignored, and there is none in the answer.
- A message with another operation than a query gets NOTIMP, and one that cannot be read gets FORMERR, both
  with the header only. One of another class than IN or ANY gets REFUSED.
- No answer at all is given to a message that is itself an answer, that has more than one question, or that
  brings records of its own. The same goes for one that comes from the port of a service that answers
  everything, such as echo. Two servers could otherwise go on answering each other for ever.

## 4. Questions from the mesh

The server is for programs on its own machine. FRC-1701 has a node not answer DNS questions that come over
the mesh. There are two reasons. A stranger could try out names to learn which nodes this machine knows. And
they could make the node remember keys of their choosing, until there is no room for others.

By default the server listens only on the loopback address `::1`, port 5354, where nobody outside the
machine can reach it. It can be made to listen on more, for example so that a local network can use it. The
server then protects itself in another way: it looks at the interface through which a question has come, and
ignores those from the FIPS interface. If it does not know which interface that is, for example because an
application has brought its own (FRC-1702), it goes by the addresses: a question to the node's own FIPS
address from any other source is ignored. On Windows it ignores every question from another address in
`fd00::/8`.

One consequence often surprises: the resolver of the machine has to send its questions to `::1`, not to the
node's FIPS address. By default nothing listens there. If the server listens on all addresses, Linux reports
such questions as coming from the FIPS interface, and they are ignored.

An answer to an address in `fd00::/8` is sent only if it goes out where the question came in, or stays on
the machine. Otherwise somebody on the local network could use a false source address to make the server
send answers into the mesh. On Linux, a server that is to answer a local network with such addresses has to
listen on all addresses (`::`). If it listens on a single one, these machines get no answer.

## 5. The name `fips`

`.fips` is not registered anywhere, neither as a top-level domain nor as a special name ([RFC6761]). It
works because each machine asks its own node. If somebody ever registered it, a machine without split DNS
would ask that owner. It is also not below `.alt`, which is set aside for names outside DNS ([RFC9476]). For
the same reason no public authority issues a certificate for a `.fips` name, and a browser warns of one that
you have made yourself.

## 6. Security considerations

**A name with a key says exactly which node is meant, but a program does not check it.** The right answer
follows from the name, and the session proves that the other end has the key that belongs to the address
(FRC-1501). But the program believes the address it gets. Whoever can falsify the answer can send it to
another node, and it does not notice. On one machine that is hard to do. It is easier if split DNS is not
set up, or in the local network behind a gateway (FRC-1704). To be certain, compute the address from the
npub and compare.

**A short name is as good as the file it is in.** Who can write the hosts file decides where `gateway.fips`
leads.

**Look at the whole npub.** Two keys can be made to look alike at the beginning and at the end. This is
easy, and comparing a few characters is not enough.

**Every program on the machine can ask.** It can also make the node remember many keys and forget others. A
connection that is running is not affected, since its session knows the key. For others the name has to be
looked up again. If the machine is a gateway (FRC-1704), all machines behind it can do this.

**False source addresses.** An answer is at most 28 bytes longer than the question, so the server is of no
use to those who want to flood others.

## 7. Privacy considerations

A question stays on the machine, if split DNS is set up. If it is not, or if the resolver asks several
servers at once, the names go to the DNS servers of the provider, and with them the npubs of the nodes one
wants to reach. The same happens with a browser that is set to ask a DNS service of its own instead of the
operating system. It may then not find the name at all.

The list of short names is never sent to anybody.

## 8. References

- FRC-1101, "Identity and Addressing Version 1", for keys, npubs and addresses.
- FRC-1501, "FIPS Session Protocol Version 1".
- FRC-1701, "IPv6 over FIPS Version 1".
- FRC-1702, "IPv6 Host Integration Version 1".
- FRC-1704, "Gateway Version 1".
- [BIP173] "Base32 address format for native v0-16 witness outputs", Bitcoin Improvement Proposal 173.
- [BIP340] "Schnorr Signatures for secp256k1", Bitcoin Improvement Proposal 340, for the key in Appendix B.
- [RFC1035] "Domain Names - Implementation and Specification", RFC 1035.
- [RFC3596] "DNS Extensions to Support IP Version 6", RFC 3596, for the `AAAA` record.
- [RFC6761] "Special-Use Domain Names", RFC 6761.
- [RFC9476] "The .alt Special-Use Top-Level Domain", RFC 9476.

## Appendix A. The reference implementation

| What | Value |
| ---- | ----- |
| Whether there is a server | `dns.enabled`: on |
| Its address and port | `dns.bind_addr`: `::1`, `dns.port`: 5354 |
| How long an answer is valid | `dns.ttl`: 300 s |
| Keys the node remembers | `node.cache.identity_size`: 10,000 |
| Hosts file on Linux | `/etc/fips/hosts` |
| Hosts file on macOS and FreeBSD | `/usr/local/etc/fips/hosts` |
| Hosts file on Windows | `C:\ProgramData\fips\hosts` |

## Appendix B. Test vectors

All use the public key of the first test vector of [BIP340]. Its IPv6 address is
`fd7c:79f3:71e:2834:4e81:53bf:6c73:c294`.

### B.1 Names

| First label | Result |
| ----------- | ------ |
| `npub1lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmus6gq266` | The address |
| `NPUB1LYCG5QVJTRP3QJF5F7ZL382J9X6NRJZ9SDHENVYXQ8C3808QXMUS6GQ266` | The address |
| `npub1Lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmus6gq266` | The address |
| `npub1lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmus05sxlc` | No such name: the checksum is that of Bech32m |
| `npub1lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmu3875l8g` | No such name: the bits left over are not zero |

### B.2 Messages

The bytes of whole DNS messages. The time an answer is valid is 300 s.

**`AAAA` for the first name above:**

```text
1234 0100 0001 0000 0000 0000
3f 6e707562316c7963673571766a74727033716a663566377a6c3338326a3978366e
   726a7a39736468656e7679787138633338303871786d7573366771323636
04 66697073 00 001c 0001
```

The answer has the flags `8500` and one record, which points back to the name:

```text
1234 8500 0001 0001 0000 0000
3f 6e707562316c7963673571766a74727033716a663566377a6c3338326a3978366e
   726a7a39736468656e7679787138633338303871786d7573366771323636
04 66697073 00 001c 0001
c00c 001c 0001 0000012c 0010 fd7c79f3071e28344e8153bf6c73c294
```

**`A` for the same name.** The question has the type `0001` in place of `001c`. The answer is the question
with the flags `8500`, and no record.

**`AAAA` for `Gateway.fips`**, when `gateway` stands for this key:

```text
beef 0100 0001 0000 0000 0000  07 47617465776179 04 66697073 00 001c 0001
```

```text
beef 8500 0001 0001 0000 0000  07 47617465776179 04 66697073 00 001c 0001
c00c 001c 0001 0000012c 0010 fd7c79f3071e28344e8153bf6c73c294
```

**`AAAA` for `printer.fips`**, which is not in the list. The answer has the flags `8503`, "no such name":

```text
1234 0100 0001 0000 0000 0000  07 7072696e746572 04 66697073 00 001c 0001
1234 8503 0001 0000 0000 0000  07 7072696e746572 04 66697073 00 001c 0001
```

**One label that contains a dot**, `gateway.fips` with the length 12. It is a single label and not a `.fips`
name, so the answer is `8503` too:

```text
1234 0100 0001 0000 0000 0000  0c 676174657761792e66697073 00 001c 0001
1234 8503 0001 0000 0000 0000  0c 676174657761792e66697073 00 001c 0001
```
