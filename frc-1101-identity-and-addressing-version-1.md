---
FRC: "1101"
Title: Identity and Addressing Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

A FIPS node is its key. This document specifies that key, how a node uses it to agree on secrets and to
sign, and the three names derived from it: the node address, the IPv6 address and the npub.

## 1. Overview

FIPS is a mesh network: nodes link to their neighbors over whatever transport they have, and carry each
other's traffic to its destination. In such a network nobody hands out addresses. Each node makes its own
identity by generating a key, and everything others call it by follows from that key.

A FIPS version 1 node holds one secp256k1 keypair, its *node key*. There is no other node identifier: two
nodes are the same node if they hold the same key. Since the names below are computed from the public key,
nobody can choose a name first and claim it: whoever uses it has to hold the key behind it.

| Name | What it is for |
| ---- | -------------- |
| Public key | The identity itself |
| Node address | 16 bytes, on which the mesh routes |
| IPv6 address | Used by ordinary software when FIPS carries IPv6 |
| npub | Text, for people and configuration |

Version 1 is what FIPS nodes run today. Some weaknesses described below, such as the one in Section 7.3,
cannot be removed without changing what nodes send each other, and that takes a new version of the protocol.

### 1.1 Where the node key is used

This document defines the key and its rules. It has no messages of its own. The rest of FIPS uses the key
like this:

- **Links.** Two neighbors set up an encrypted link with the FIPS Mesh Protocol (FRC-1201). From then on
  each knows the other by its node key.
- **Sessions.** The two ends of a conversation set up an encrypted session across the mesh with the FIPS
  Session Protocol (FRC-1501). Each knows the other by its node key. The nodes in between see which two
  nodes are talking, but cannot read the contents or change them unnoticed.
- **Routing.** Nodes arrange themselves in a spanning tree (FRC-1401). Each signs the statement of which
  node is its parent there, so that no other node can make that statement for it. The rest of the path to
  the root is not signed, and is taken on trust from the neighbor that reports it.
- **Lookup.** To find where a destination is in the tree, a node asks the mesh (FRC-1403). The destination
  signs its answer, so that nobody can answer in its place.
- **Finding peers.** A node needs another node's public key before it can link to it (*dial* it). The key
  can come from configuration, from an announcement on the local network or an exchange over Bluetooth
  (FRC-1301), or from Nostr (FRC-1601). Nostr is a public messaging system: its messages are called events
  and its servers relays. A node may advertise itself there with events signed by the node key. Two nodes
  can also send each other private messages through the relays, to open a path between them when one is
  behind an address translator (NAT). Using Nostr in either way is called *Nostr rendezvous*, and it is
  optional.
- **IPv6.** FIPS can carry IPv6 between nodes (FRC-1701), so that ordinary software works over the mesh.
  Each node then has an IPv6 address computed from its key.

A node key has the same form as a Nostr key, and can be used as one without conversion. FIPS does not need
Nostr: a node that finds its peers in other ways never touches a relay. "Nostr key" here means the format,
not a person's account. Section 8 says what follows from using a personal key.

### 1.2 Notation

Requirement words, data types and notation are as in FRC-0002. SHA-256 is as in [FIPS180-4], and `x(P)` is
the X coordinate of the point `P` as 32 bytes, most significant first, with leading zeros kept.

## 2. The node key

The node key is a keypair: a secret key, which stays in the node, and a public key, which others know the
node by. What is done with the secret key can be checked with the public key, and the secret key cannot be
worked out from the public key.

FIPS uses keys on the elliptic curve secp256k1 [SEC2], the curve of Bitcoin and Nostr. The secret key is an
integer from 1 to `n - 1`, where `n` is the order of the secp256k1 group. The public key is that number
times the group's generator. Any number in the range will do, so pick it at random (Section 7.4).

### 2.1 Two forms of the public key

A public key is a point on the curve, with an X and a Y coordinate. For each valid X there are two points,
one with an even Y and one with an odd Y, so a key can be written in two ways.

**x-only**, 32 bytes: the X coordinate, as in [BIP340]. It stands for the point with that X coordinate and
an even Y coordinate. Wherever a public key identifies a node, it MUST be in this form.

**Compressed**, 33 bytes: `0x02` (even Y) or `0x03` (odd Y), then the X coordinate. It appears only inside
handshakes, and MUST NOT be used as an identifier.

FIPS identifies a node by X alone. Two compressed keys that differ only in the first byte are therefore the
same identity: the shared secret of Section 3.1 and the names of Section 4 come out the same for both. A
node MAY send either first byte for its own key, and a receiver MUST accept either and treat them as the
same key.

### 2.2 Checking a public key

A node MUST check every public key it receives from another node, and every public key it uses to agree on a
secret, wherever that key came from. It MUST do so before using the key for anything. About half of all
32-byte values are not the X coordinate of any point, and using one anyway can reveal part of the node's
secret key (Section 7.1).

An x-only key is valid if both are true, where `p` is the secp256k1 field prime:

1. as an integer, `x < p`;
2. the curve has a point with that X coordinate: `x^3 + 7` is a square modulo `p`.

A compressed key is valid if its first byte is `0x02` or `0x03` and the other 32 bytes pass the same two
checks.

A node MUST reject any other key. It MUST NOT reduce `x` modulo `p` to make it fit, since the same key would
then have two spellings, and MUST NOT continue with a different key in its place. No further check is
needed: every point on this curve has the full order `n`. What happens to the message that carried the key
is specified where that message is.

These checks apply at least to:

- every key received in a handshake, short-lived ones included;
- the key of the node being dialed, before the first handshake message is sent;
- a key learned from local discovery, whether sent as bytes or as an npub, or from a Bluetooth key exchange;
- the signer of a Nostr event being verified, and the other side's key when a Nostr message is encrypted or
  decrypted.

## 3. Uses of the node key

A node does two things with its secret key. It agrees on secrets with another node, to protect what the two
send each other. And it signs statements, so that others can check who made them.

One key for several purposes is safe only as long as nobody adds a purpose that can be mistaken for another.
The permitted uses are therefore kept in a registry, "Uses of the node key", on the FIPS registry page. This
document creates it (Section 9.1) and describes the first uses below. A node MUST NOT use its node key to sign
or to agree on a secret in any way that is not in the registry.

### 3.1 Agreeing on a secret

Two nodes that know each other's public keys can each compute the same secret, from their own secret key and
the other's public key, without sending it. Nobody else can compute it. This is a Diffie-Hellman exchange.
Links and sessions start with a handshake, a few messages in which the two nodes do this and derive the keys
that encrypt everything after.

The node key is the static key in the handshakes of the FIPS Mesh Protocol (FRC-1201), which protects a
link, and the FIPS Session Protocol (FRC-1501), which protects a session. Both use the Noise framework
[NOISE], in which a static key is the lasting key that identifies one side. A node MUST use its node key
there directly, and not a separate or converted key.

Completing a handshake is what proves a node's identity, without a signature: only someone who holds the
secret key can compute the shared secrets. There is one gap, in the link handshake. The secret that proves
who is dialing can be computed from either side's secret key, so someone who has stolen a node's secret key
can link to that node and pass as any other (Section 7.3). Standard Noise does not have this gap: it comes
from a step that FRC-1201 does differently.

Each side also makes a second keypair, new for each handshake and thrown away afterwards, so that a node key
stolen later does not open past traffic. Those keys are not node keys.

In both, the Diffie-Hellman function of a secret key `s` and a public key `P` MUST be:

```text
dh(s, P) = SHA-256( x(s * P) )
```

Only the X coordinate of the shared point is hashed. It is the same for both values of Y, which is why an
x-only key is enough to compute it.

A node that uses Nostr rendezvous (FRC-1601) also agrees on secrets with its node key as [NIP44] specifies,
to encrypt and decrypt the messages it exchanges there with one other node. NIP-44 uses `x(s * P)` without
this hash.

### 3.2 Signing

A handshake convinces only the two nodes that take part in it. Some statements have to convince others, such
as a node's answer to a lookup, which passes through many nodes on its way back. For these a node signs, and
anyone who knows its public key can check that it made the statement and that nobody changed it.

A signature made with the node key MUST be a BIP340 signature, which is 64 bytes. The message given to
BIP340 is the 32-byte SHA-256 of the signed bytes, with no prefix or tag put before them. The signature is
checked against the signer's x-only public key. For a Nostr event, [NIP01] says which bytes are signed.

A node signs:

| What | Signed bytes | Specified in |
| ---- | ------------ | ------------ |
| Its parent in the spanning tree | 48 bytes, starting with its own node address | FRC-1401 |
| The answer to a lookup for itself | `26 + 16k` bytes, with its own node address at offset 8. `k`, at least 1, is the number of node addresses that give its place in the tree | FRC-1403 |
| Nostr events, if it uses Nostr: its advertisement (kind 37195), its relay list (kind 10050), the seal of a private message (kind 13), deletion requests (kind 5) and logins to a relay (kind 22242) | The event, as in [NIP01] | FRC-1601 |

It makes the first two only for its own node address. The outer envelope of a private Nostr message is
signed with a key made for that one message and not with the node key, so that a relay does not learn who
sent it.

### 3.3 Why these uses cannot be confused

Using one key in several ways is safe only if nothing made for one use can pass for another. Otherwise an
attacker could, for example, get a node to sign a harmless request that others accept as the statement of
its parent in the tree. FIPS version 1 does not mark each use with a label. It relies on the uses having
different shapes:

- **Signatures.** The three kinds of signed bytes differ in length or in content. The first is always 48
  bytes. The second is 42, 58, 74 bytes and so on, never 48. A Nostr event is at least 80 bytes and starts
  with `[0,"` and the signer's public key in hexadecimal, which fills bytes 4 to 67. A lookup answer can be
  that long, but its bytes 8 to 23 are the signer's node address. To pass for an event, that address would
  have to equal a piece of the hexadecimal text of the signer's own key. The chance is about 2^-128 for a
  given key, and whoever asks for the lookup cannot influence it. Nostr events differ from each other in
  their kind, which is signed.
- **Secrets.** `dh` results go only into the key schedule of a handshake. That starts from the name of the
  handshake, which is not the same for links and for sessions, so the same secret gives different keys in
  each. NIP-44 starts from the same shared point but derives its keys with a different function and a fixed
  salt.
- **The node address** is a hash of public data. It is neither a signature nor a secret.

This covers what FIPS does with the key, and says nothing about other software that uses the same key.
Another protocol that computes `dh` the same way gets the same result. No attack that uses this is known.

### 3.4 Adding a use

A later FRC can add a use of the node key, which is then entered in the registry. That FRC MUST show that
nothing made for the new use can pass for something made for any use in the registry, or the reverse. Signed
bytes in particular MUST NOT be a JSON array, which could be taken for a Nostr event, unless they are a
Nostr event of a kind that has no other use here.

## 4. Derived names

The public key is what a node is, but it is not always the handiest thing to call it by. Routing wants
something short, ordinary software wants an IP address, and people want text they can copy. Each of the
three names below is computed from the public key alone, so nodes never have to tell each other their names
or ask anyone for them: whoever has the key has the names.

An implementation MUST compute each of them exactly as given.

### 4.1 Node address

The node address is the name the mesh routes by. It is in the header of the traffic, in the spanning tree,
and in the filters with which nodes tell each other what can be reached through them. It is half the length
of the key, which counts in every packet, and it does not by itself reveal the key.

It is the first 16 bytes of the SHA-256 of the x-only public key. Only the 32 bytes of the key are hashed,
with no prefix or tag. A mistake here is easy to miss, because the wrong address looks like a right one;
Appendix A has values to compare with.

When a node looks up the public key for a node address, or checks whether it knows that key, it MUST compare
all 16 bytes. An IPv6 address holds only 15 of them, and matching on fewer bytes makes it easier to pass off
one key as another (Section 7.2). Finding the node behind an IPv6 address is a separate matter, specified in
FRC-1701.

### 4.2 IPv6 address

Ordinary software cannot send to a key, but it can send to an IPv6 address. When FIPS carries IPv6, each
node therefore has one, and programs use it as they would any other.

It is the byte `0xFD` followed by the first 15 bytes of the node address. That puts it in the range
`fd00::/8`, which is set aside for private networks [RFC4193], so it cannot clash with an address on the
Internet.

The fixed first byte leaves room for only 15 of the 16 bytes of the node address. The IPv6 address can
therefore not be turned back into a node address by itself, and the mesh never routes on it. IPv6 over FIPS
(FRC-1701) specifies how it is used.

### 4.3 npub

The npub is how people write a node's identity, in configuration for example, or to tell someone which node
is theirs. It has a checksum, so a mistyped one is noticed. Unlike the two addresses, it holds the whole key
and can be turned back into it.

It is the x-only public key in the text form of [NIP19]: bech32 [BIP173], not bech32m, with the prefix
`npub`. Nostr uses the same text for the same key.

An npub in anything another node reads, such as a discovery record or a Nostr event, MUST be in lowercase,
with the padding bits zero. What the receiver does with one that is not is specified where that record or
event is.

## 5. How long a node key lasts

A node that comes back after a restart is the same node only if it still has the same key. Whether it should
be depends on what it is for: a node that others expect needs to stay who it was, and one that only passes
by may prefer not to be recognized. So a node runs in one of two modes, chosen by whoever runs it. An
implementation MUST offer both. How the choice is made, and which mode applies when nobody has chosen, is up
to the implementation.

**Ephemeral.** The node MUST generate a new node key each time it starts, and so has new names each time.
This suits a node that links with whoever it finds. It is harder to track, and a stolen key is worth
something only until the next restart.

**Persistent.** The node MUST use the same node key each time it starts. It needs this when other nodes
admit only the npubs on a list: with a new key it would be refused until every list is changed.

- It MUST generate a key only if there is none where it keeps its key. A key it generated but failed to
  store does not count. Neither does one that someone has since moved away or deleted: the node finds
  nothing there, and cannot tell that from never having had a key.
- If there is a key but the node cannot read it, or what it reads is damaged, it MUST NOT start. Starting
  with a new key would make it a different node, which nobody admits, and would hide that the old key is
  lost.

A node cannot tell which mode it needs, because it does not know whose lists it is on. That is why the
choice is left to whoever runs it.

In both modes a node MUST keep the same key for as long as it runs.

How a key is stored is up to the implementation.

## 6. Conformance

Every FIPS version 1 implementation has to conform to this document. The parts about Nostr apply only to an
implementation that uses Nostr rendezvous.

## 7. Security considerations

### 7.1 Keys that are not on the curve

The checks of Section 2.2 protect the node's own secret key. `dh` uses only an X coordinate, and some
implementations compute it without noticing that no point on secp256k1 has that coordinate. The calculation
then takes place on a related curve, the twist, where some points belong to small groups. With such a point
the result has so few possible values, about eleven thousand at most, that an attacker can try them all, and
the node's answer shows which one is right. That value gives the remainder of the secret key when divided by
the size of the group, up to its sign. Repeating this with groups of different sizes gives about 35 bits of
the secret key. It gives no more than that, but anyone who can start a handshake with the node can do it,
and it makes any other attack on the key easier.

The attacker can send such a key in a handshake. They can also publish it as an npub and wait for a node
that is configured to dial it: the first message that node sends gives away the same information. That is
why a key is checked before dialing as well.

### 7.2 Two keys with one node address

A node address is a shortened hash, so two keys can share one.

- Finding a second key for someone else's node address takes about 2^128 steps, which is out of reach.
- Finding two keys of one's own that share a node address takes about 2^64 steps, which a very large effort
  could manage.

The second case matters where a rule admits, blocks or counts by node address. Whoever made the two keys
could use either one, and the rule would take them for the same node. Use the public key for such a decision
where it is known, as it is in configuration and after a handshake.

An IPv6 address holds one byte less, and the numbers are 2^120 and 2^60. This concerns firewall rules and
other decisions made on IPv6 addresses.

### 7.3 A stolen key

Whoever has the secret key is the node, in every role. It cannot be revoked. The owner has to generate a new
key and have the old npub replaced on every list that admits it, one by one, and the thief is admitted
wherever that has not been done. Someone who can replace the stored key, without reading it, decides which
node this one becomes at its next start.

Until the node itself has a new key, the thief can also link to it under the name of any other node, and is
admitted as that node.

Ephemeral mode limits the damage to one run. A persistent node that needs a limit has to get it from
practice, such as changing keys on a schedule or keeping the lists short.

### 7.4 Randomness

A key made before the system's random source is ready looks normal, and others may be able to guess it. An
ephemeral node makes its key at startup, when this is most likely. The same goes for the short-lived keys of
a handshake.

For signatures, use the nonce that BIP340 specifies, with fresh random data each time (`aux_rand` in
BIP340). Others can decide when a node signs, by looking it up or by asking it to log in to a relay, and
that helps an attacker who can measure or disturb the device while it signs.

## 8. Privacy considerations

**One key ties together everything a node does**: its links, its sessions, its place in the tree and, if it
uses Nostr, its events.

**A node address is not anonymous.** Anyone who knows a node's npub can compute its node address and IPv6
address, and recognize them in the tree, in lookups, and in the source and destination of its traffic. The
nodes that carry the traffic see those addresses.

**The public key is sometimes sent in the clear**: by local discovery, by the Bluetooth key exchange, and
through Nostr relays, in the events a node publishes and on the envelope of a private message sent to it.
Handshakes do not reveal it to someone listening.

**An ephemeral node can be followed within one run**, but not from one run to the next by its key. A
persistent node can always be followed.

**A personal Nostr key used as a node key** ties the node to everything that person signs on Nostr.

## 9. Registry

This document creates one registry. The registry page has its current content, and the rules that apply to
every registry.

### 9.1 Uses of the node key

- **What it lists**: every way in which a node may use its node key to sign or to agree on a secret. Someone
  who adds a use needs the complete list, to show that the new one cannot be confused with the others.
- **Entries**: names. They are never sent, so there are no ranges.
- **Policy**: FRC Required. The FRC has to meet Section 3.4.
- **A use that is not in the registry**: a node does not make it (Section 3).

The first entries are:

| Name | Kind | How it is told apart | Defined in |
| ---- | ---- | -------------------- | ---------- |
| Link handshake | Secret | `dh`, into a key schedule that starts from the name of the link handshake | FRC-1201 |
| Session handshake | Secret | `dh`, into a key schedule that starts from the name of the session handshake | FRC-1501 |
| Private Nostr message | Secret | NIP-44 key derivation, salt `nip44-v2` | FRC-1601 |
| Parent in the spanning tree | Signature | 48 bytes, starting with the signer's node address | FRC-1401 |
| Lookup answer | Signature | `26 + 16k` bytes, with the signer's node address at offset 8 | FRC-1403 |
| Nostr advertisement | Signature | Nostr event, kind 37195 | FRC-1601 |
| Nostr relay list | Signature | Nostr event, kind 10050 | FRC-1601 |
| Seal of a private Nostr message | Signature | Nostr event, kind 13 | FRC-1601 |
| Nostr deletion request | Signature | Nostr event, kind 5 | FRC-1601 |
| Login to a Nostr relay | Signature | Nostr event, kind 22242 | FRC-1601 |

The event kinds are assigned by Nostr and not here.

## 10. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- The FIPS registry page, for the current uses of the node key.
- [BIP173] "Base32 address format for native v0-16 witness outputs", Bitcoin Improvement Proposal 173.
- [BIP340] "Schnorr Signatures for secp256k1", Bitcoin Improvement Proposal 340.
- [FIPS180-4] "Secure Hash Standard", National Institute of Standards and Technology, FIPS PUB 180-4.
- [NIP01] "Basic protocol flow description", Nostr NIP-01, for a node that uses Nostr.
- [NIP19] "bech32-encoded entities", Nostr NIP-19.
- [NIP44] "Encrypted Payloads (Versioned)", Nostr NIP-44, for a node that uses Nostr.
- [RFC4193] "Unique Local IPv6 Unicast Addresses", RFC 4193.
- [SEC2] "SEC 2: Recommended Elliptic Curve Domain Parameters", Certicom Research.

For context:

- FRC-1201, "FIPS Mesh Protocol Version 1".
- FRC-1301, "Transports Version 1".
- FRC-1401, "Spanning Tree Protocol Version 1".
- FRC-1403, "Mesh Lookup Version 1".
- FRC-1501, "FIPS Session Protocol Version 1".
- FRC-1601, "Nostr Rendezvous Version 1".
- FRC-1701, "IPv6 over FIPS Version 1".
- [NOISE] "The Noise Protocol Framework", Revision 34.
- [RFC5952] "A Recommendation for IPv6 Address Text Representation", RFC 5952.

## Appendix A. Test vectors

### A.1 Derived names

BIP340 test vector 0:

| Quantity | Value |
| :------- | ----- |
| Secret key (input) | `0000000000000000000000000000000000000000000000000000000000000003` |
| x-only public key (input) | `f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` |
| Node address | `7c79f3071e28344e8153bf6c73c294eb` |
| IPv6 address, bytes | `fd7c79f3071e28344e8153bf6c73c294` |
| IPv6 address, text [RFC5952] | `fd7c:79f3:71e:2834:4e81:53bf:6c73:c294` |
| npub | `npub1lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmus6gq266` |

BIP340 test vector 1:

| Quantity | Value |
| :------- | ----- |
| Secret key (input) | `b7e151628aed2a6abf7158809cf4f3c762e7160f38b4da56a784d9045190cfef` |
| x-only public key (input) | `dff1d77f2a671c5f36183726db2341be58feae1da2deced843240f7b502ba659` |
| Node address | `4fbdbf30768ac87343fc0ebf5a5ed37c` |
| IPv6 address, bytes | `fd4fbdbf30768ac87343fc0ebf5a5ed3` |
| IPv6 address, text [RFC5952] | `fd4f:bdbf:3076:8ac8:7343:fc0e:bf5a:5ed3` |
| npub | `npub1mlcawle2vuw97dscxundkg6phev0atsa5t0vakzrys8hk5pt5evssm7a0a` |

A secret whose public point has odd Y, which changes none of the names:

| Quantity | Value |
| :------- | ----- |
| Secret key (input) | `0000000000000000000000000000000000000000000000000000000000000006` |
| x-only public key | `fff97bd5755eeea420453a14355235d382f6472f8568a18b2f057a1460297556` |
| Compressed public key, actual parity | `03fff97bd5755eeea420453a14355235d382f6472f8568a18b2f057a1460297556` |
| Node address | `c6e87880c9204af27d2c02e857dfb4f4` |
| IPv6 address, bytes | `fdc6e87880c9204af27d2c02e857dfb4` |
| IPv6 address, text [RFC5952] | `fdc6:e878:80c9:204a:f27d:2c02:e857:dfb4` |
| npub | `npub1lluhh4t4tmh2ggz98g2r25346wp0v3e0s452rze0q4apgcpfw4tqf7pfhd` |

### A.2 Diffie-Hellman

The keys are those of the first two vectors above. `P0` and `P1` are the points with even Y.

| Quantity | Value |
| :------- | ----- |
| `s0` (input) | `0000000000000000000000000000000000000000000000000000000000000003` |
| `x(P0)` (input) | `f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` |
| `s1` (input) | `b7e151628aed2a6abf7158809cf4f3c762e7160f38b4da56a784d9045190cfef` |
| `x(P1)` (input) | `dff1d77f2a671c5f36183726db2341be58feae1da2deced843240f7b502ba659` |
| `x(s0 * P1)` | `f549c8c8f9b44c4aab3e352998dd736d1247a3dcac80f5b0360f54f7dafd2bd5` |
| `dh(s0, P1)` | `1a19ed9ff9e257e5200f69ffa8424cbaf909743be4a7948e363e4db4399d1331` |

`dh(s1, P0)` gives the same result, and so do both with the odd-Y points.

### A.3 Signature

The signed bytes are arbitrary. `aux_rand` is fixed here so that the result can be reproduced.

| Quantity | Value |
| :------- | ----- |
| Secret key (input) | `0000000000000000000000000000000000000000000000000000000000000003` |
| Signed bytes (input, 48 bytes) | `000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f202122232425262728292a2b2c2d2e2f` |
| `aux_rand` (input) | `0000000000000000000000000000000000000000000000000000000000000000` |
| SHA-256 of the signed bytes | `4dbdc2b2b62cb00749785bc84202236dbc3777d74660611b8e58812f0cfde6c3` |
| Signature | `139e0dc317386f9f79d0a7cc3e28a6abc6737b30e44cdc034e00e16529673d3e9fff34abeb99bb49f420b147607b897257d5292473b174d468e97425161a1d04` |

The same signed bytes, signed with a key whose public point has odd Y. BIP340 negates such a secret key
before it signs, and a signer that forgets this still passes the vector above.

| Quantity | Value |
| :------- | ----- |
| Secret key (input) | `0000000000000000000000000000000000000000000000000000000000000006` |
| `aux_rand` (input) | `0000000000000000000000000000000000000000000000000000000000000001` |
| Signature | `72ae2e4290fd1e7a1cfa2286e42d3424649a7cd9d4abe32b75d872c86224d3b2014d1b3a5f71d580df55e1035a5f39053210e504ab671402c98d3023a86d02d8` |

### A.4 Keys to reject

| Input | Value | Fails because |
| :---- | ----- | ---- |
| x-only key with no curve point (BIP340 test vector 5) | `eefdea4cdb677750a420fee807eacf21eb9898ae79b9768766e4faa04a2d4a34` | no such point |
| npub of that key | `npub1am775nxmvam4pfpqlm5q06k0y84e3x9w0xuhdpmxuna2qj3dfg6qsztycg` | no such point |
| x-only key `x = p` | `fffffffffffffffffffffffffffffffffffffffffffffffffffffffefffffc2f` | `x >= p` |
| x-only key `x = p + 1` (BIP340 test vector 14) | `fffffffffffffffffffffffffffffffffffffffffffffffffffffffefffffc30` | `x >= p` |
| npub of `x = p + 1` | `npub1llllllllllllllllllllllllllllllllllllllllllllallllscquhlx97` | `x >= p` |
| x-only key `x = 0` | `0000000000000000000000000000000000000000000000000000000000000000` | no such point |
| npub of `x = 0` | `npub1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqzqujme` | no such point |
| Compressed key, prefix `0x02`, with no curve point | `02eefdea4cdb677750a420fee807eacf21eb9898ae79b9768766e4faa04a2d4a34` | no such point |
| Compressed key, prefix `0x00`, with the x-only key of vector 0 | `00f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` | wrong first byte |
| Compressed key, prefix `0x04`, with the x-only key of vector 0 | `04f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` | wrong first byte |
