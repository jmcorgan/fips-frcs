---
FRC: "1601"
Title: Nostr Rendezvous Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

A node that knows another one's public key may still not know where to reach it. This document specifies how
FIPS nodes use Nostr, a public network of message relays, to find out. A node can publish the addresses at
which it can be reached. And two nodes behind address translators can send each other their addresses in
encrypted messages, and then open a direct path between them. A node does not have to do any of this, but if
it does, it does it as described here.

## 1. Overview

To set up a link, a node needs the public key of the other node and an address (FRC-1201). The key it often
has, since that is how nodes are named. The address may change, and many nodes have none that others can
use. They are behind a *NAT*, an address translator such as a home router, that lets in only what answers
something from inside.

*Nostr* helps with both. It is a public network of simple servers, the *relays*. Anyone can send a relay a
signed message, called an *event*, and ask it for the events of others. Who wrote an event is known by a
public key of the same kind that FIPS uses (FRC-1101), so a node can use its node key there.

**All of this is optional.** A node that does not use Nostr is a complete FIPS node. It has the addresses of
others from its configuration or from the local network (FRC-1301). But one that uses Nostr has to do it as
this document says.

### 1.1 The advertisement

A node that wants to be found publishes an *advertisement*: an event with the addresses at which it can be
reached, signed with its node key. Whoever knows the key can ask the relays for it, and can be certain who
wrote it. A node can also ask for the advertisements of all nodes, and so find some that it did not know. If
the node is behind a NAT, it says so, and names the relays on which others can send it a message.

### 1.2 The traversal

Two nodes of which at least one is behind a NAT can often open a direct path if both send to each other
during the same few seconds. Each packet that goes out makes the sender's NAT let in answers from where it
went. For that, each has to know the other's outside address, and that the other is about to send. With some
NATs it does not work. To arrange it is a *traversal*:

```text
      initiator                    relays                   responder
          | -- asks for the advertisement -> |                  |
          | <-- "I am behind a NAT" -------- |                  |
          |                                  |                  |
          |  finds out its outside address   |                  |
          | ------------ offer ------------> | ---------------> |
          |                                  |                  |  finds out its own
          | <----------- answer ------------ | <--------------- |
          |                                                     |
          | <=============== punch packets ===================> |  directly
          | <================= handshake =====================> |  FRC-1201
```

The node that starts it is the *initiator*, and the other the *responder*. These are not the roles in the
handshake, which both of them start (Section 6.6).

The offer and the answer are signed, and encrypted so that the relays can read neither them nor who sent
them. What comes afterward goes directly from one node to the other. The punch packets prove nothing. Only
the handshake proves who is at the other end of the path.

Which nodes a node tries to reach, at which of their addresses, and whether it tries again after a failure
is its own choice.

### 1.3 Terms

*Event*, *kind*, *tag*, *relay*, `pubkey`, `created_at`, `id`, `sig` and `content` are as in Nostr's basic
specification, NIP-01 [NIP01]. The *NIPs* are the documents that specify Nostr. The public key in an event
is in the x-only form of FRC-1101, as 64 lowercase hexadecimal digits.

*Link*, *peer*, *to dial* and *to answer* a handshake are as in FRC-1201. The *node address* is 16 bytes
computed from the public key of a node, and says nothing about where to reach it. The *npub* is the public
key as text. Both are as in FRC-1101. A *message* here is an offer or an answer. It travels in three events,
one in the other (Section 5.1).

Points in time in an event or a message are in seconds or milliseconds since the start of 1970 in UTC, and
are compared with the node's own clock. Two nodes can work together only if their clocks are not too far
apart. All other times are measured on a clock that only runs forward at a steady rate, as in FRC-1201.
Requirement words, data types and notation are as in FRC-0002.

## 2. Events

### 2.1 What a node signs and sends

| Event | Kind | Signed with | Section |
| ----- | ---- | ----------- | ------- |
| Advertisement | 37195 | Node key | 3 |
| List of inbox relays | 10050 [NIP17] | Node key | 4 |
| Message: outer layer, the *wrap* | 21059 | A key made for this one event | 5.1 |
| Message: middle layer, the *seal* | 13 [NIP59] | Node key | 5.1 |
| Message: inner layer, the *rumor* | 14 [NIP17] | Not signed | 5.1 |
| Deletion request | 5 [NIP09] | Node key | 3.7 |
| Login to a relay | 22242 [NIP42] | Node key | 2.4 |

These five uses of the node key for signing, and its use for encryption with NIP-44 [NIP44], are in the
registry of the uses of the node key (FRC-1101). A node MUST NOT sign anything else with it for the purposes
of this document. The key of a wrap is not a node key and names nobody.

### 2.2 Checking an event

A receiver MUST check the `id` and `sig` of every signed event before it acts on anything in it, as NIP-01
specifies, and the `pubkey` as FRC-1101 does. It MUST silently discard an event that fails.

**Expired events.** An event can have a tag `expiration` [NIP40] with a time in seconds. A receiver SHOULD
discard the event if that is earlier than now. Only the first such tag counts. Its value is a decimal number
from 0 to 2^64 - 1. A `+` in front and leading zeros are allowed, and nothing else. If it is not such a
number, the event has no expiration.

**Large events.** A receiver MAY discard an event with more than 100 tags.

### 2.3 JSON

The content of an advertisement, an offer and an answer is a JSON object [RFC8259]. A sender MUST use the
names and types in the tables below. For a receiver:

- The order makes no difference, and a member it does not know SHOULD be ignored.
- `null` means the same as if the member were missing.
- If a required member is missing, or if any member in the tables has another type, has a value that is not
  allowed or is there twice, the receiver SHOULD discard the whole event, even if it does nothing with that
  member. The exceptions are said where they apply.

### 2.4 Relays

Which relays a node uses is its own choice. But two nodes find each other only on a relay that both use. The
relays to which a node sends its advertisement, and on which it looks for those of others, are its
*advertisement relays*. Those on which it waits for messages are its *inbox relays*.

A relay can ask a node to log in [NIP42]. The node MAY do so with an event of kind 22242, signed with its
node key. When it does is its own choice.

A relay can answer with events that nobody has asked for. A receiver has to check what it gets.

## 3. The advertisement

### 3.1 The event

| Field | Value |
| ----- | ----- |
| `pubkey` | The node key |
| `created_at` | Now, in seconds, and if possible later than in the last one |
| `kind` | 37195 |
| `tags` | The four below, in this order |
| `content` | Section 3.2 |

| Tag | Value |
| --- | ----- |
| `d` | `fips-overlay-v1` |
| `protocol` | `fips-overlay-v1` |
| `version` | `1` |
| `expiration` | In seconds, until when it is valid. The sender chooses, an hour is common |

Of the events with this kind, relays keep only the newest for each `pubkey` and `d`. So each advertisement
takes the place of the one before. If two have the same `created_at`, a relay keeps the one with the smaller
`id`, which can be the older one. That is why the time should be later.

The `protocol` tag separates networks that do not want to see each other. A node takes only advertisements
with its own value. The value for version 1 is the one above. A node with another is not running version 1.
Offers and answers have no such value.

To look for advertisements, a node asks its relays for kind 37195 with this `d`, of one node or of all.

### 3.2 The content

The content is a JSON object, for example:

```json
{"identifier":"fips-overlay-v1","version":1,
 "endpoints":[{"transport":"udp","addr":"nat"},
              {"transport":"tcp","addr":"fips.example.com:8443"}],
 "signalRelays":["wss://relay.damus.io","wss://nos.lol"],
 "stunServers":["stun:stun.l.google.com:19302"]}
```

| Member | Type | Description |
| ------ | ---- | ----------- |
| `identifier` | text, required | `fips-overlay-v1` |
| `version` | whole number from 0 to 2^32 - 1, required | `1` |
| `endpoints` | list, required, at least one | How the node can be reached |
| `signalRelays` | list of texts | The inbox relays of the node, at least one if it has a NAT endpoint (below). Otherwise left out |
| `stunServers` | list of texts | The STUN servers from which the node learns its outside address (Section 6.1). At least one if it has a NAT endpoint, otherwise left out. A receiver checks only that there is one, and does nothing with the values |

Each endpoint is an object with two texts, both required:

| `transport` | `addr` | Meaning |
| ----------- | ------ | ------- |
| `udp` | `nat` | Over UDP, but only by a traversal. This is called a *NAT endpoint* |
| `udp`, `tcp` | `host:port` | Directly. The host is an IPv4 address, an IPv6 address in brackets, or a name |
| `tor` | `<56 characters>.onion:port` | Over Tor, at an onion address of version 3 [TORV3] |

A node publishes an advertisement only if it has at least one endpoint. It should list only what others can
use, not an address on its private network.

**How large it can be.** A receiver MAY discard an advertisement whose content is longer than 8192 bytes, or
in which one of the three lists has more than 32 entries, those that it would ignore included. It MUST NOT
discard a smaller one because of its size. A node that wants to be found stays below that.

### 3.3 Checking an advertisement

Besides the checks of Section 2.2, a receiver SHOULD silently discard an advertisement unless all of these
are true. The order makes no difference.

- It is still valid (Section 3.6).
- The first `protocol` tag has the value that the receiver uses.
- `identifier` is `fips-overlay-v1`, and `version` is `1`.
- At least one endpoint can be used. The receiver ignores those with a `transport` that it does not know,
  and those whose address does not pass Section 3.4.
- If there is a NAT endpoint among them, `signalRelays` and `stunServers` are there and not empty. If there
  is none, the receiver ignores both.
- If the receiver has asked for the advertisement of a particular node, the `pubkey` is that of the node.

It ignores the tag `version`, and need not check `d`.

### 3.4 Which addresses can be used

An advertisement can come from anyone, and can name any address. A receiver that dials it sends packets
there. So addresses that make no sense for a stranger, or that would lead into the receiver's own network,
are not used. The rule is:

1. White space at both ends of `addr` and of the port is ignored, and for `udp` and `tcp` also at both ends
   of the host. White space is what has the Unicode property `White_Space` [UAX44].
2. For `udp`, the word `nat` in upper or lower case passes. For `tcp` and `tor` it does not. If there was
   white space around it, it passes but is not a NAT endpoint, and nobody can do anything with it.
3. Anything else is divided at the last colon into a host and a port. The port is a decimal number from 1 to
   65535. A `+` in front and leading zeros are allowed.
4. For `tor`, the host is 56 characters from `a` to `z` and `2` to `7` and then `.onion`, in upper or lower
   case. Nothing else passes. The checksum in it is not checked.
5. For `udp` and `tcp`, the host is one of these:
   - **an IPv6 address in brackets** [RFC4291], with nothing else between them, not even a zone such as
     `%0`;
   - **an IPv4 address** of four decimal numbers without leading zeros;
   - **a name**: at most 253 characters, not counting a dot at its end, which is allowed. It consists of
     parts of 1 to 63 characters, divided by dots, with only ASCII letters, digits, `-` and `_`. It is not
     `localhost` and does not end in `.localhost`. Its last part is not a number, neither decimal nor
     hexadecimal with `0x`, and not `0x` alone. Upper and lower case make no difference in any of this. Many
     programs read such a name as an IPv4 address in another spelling: `127.1` or `2130706433` as
     `127.0.0.1`.
6. An IP address does not pass if it is in one of these ranges:

| Not used | Ranges |
| -------- | ------ |
| IPv4: this network, loopback, link-local | `0.0.0.0/8`, `127.0.0.0/8`, `169.254.0.0/16` |
| IPv4: private, shared by a provider | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `100.64.0.0/10` |
| IPv4: for documentation | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` |
| IPv4: multicast, reserved, broadcast | `224.0.0.0/4`, `240.0.0.0/4` |
| IPv6: unspecified, loopback, old forms with an IPv4 address | `::/96`, `::ffff:0:0:0/96` |
| IPv6: link-local, private, for documentation, multicast | `fe80::/10`, `fc00::/7`, `2001:db8::/32`, `ff00::/8` |

An IPv6 address in `::ffff:0:0/96` (IPv4-mapped) or `64:ff9b::/96` (NAT64) stands for the IPv4 address in
its last 32 bits, and is judged by that.

Appendix B.7 has examples of what passes and what does not. A node MAY exclude more.

### 3.5 Names

A name says nothing about the address behind it. If a receiver dials a `udp` or `tcp` endpoint with a name,
and it has found the node only through advertisements, it SHOULD first look the name up and dial only an
address that passes Section 3.4. It SHOULD dial that address and not the name, since a second look could
give another answer. For a node that it is configured to reach, this is its own choice.

### 3.6 How long it is valid

An advertisement is valid until its expiration. A receiver also has a longest time of its own, counted from
`created_at`, so that an event without an expiration does not count forever:

```text
created = the smaller of created_at and now + a, in seconds, rounded down
until   = the smaller of expiration and created + b
          or created + b, if there is no expiration
```

`b` is that longest time, and `a` is how far the other clock may be ahead. Both are the receiver's own
choice. One minute for `a`, and an hour or two for `b` are common. The limit on `created_at` keeps an event
from the future from counting as newer than all others. It is not discarded, since it may be the receiver's
clock that is wrong. `now` is when the receiver got the event. It does not work out `created` and `until`
again later.

- A receiver SHOULD NOT act on an advertisement that is no longer valid. It may finish attempts that it has
  already started or planned.
- It keeps at most one for each node. Of two that pass Section 3.3, the one with the later `created` counts.
- It MAY forget one earlier, for example to make room.

### 3.7 Publishing again, and withdrawing

A node SHOULD publish a new advertisement when its content changes. If it wants to stay reachable, it also
does so before the last one expires.

An advertisement ends when it expires, or when a newer one takes its place. A node that stops MAY also send
its relays a deletion request [NIP09] with the `id` of the last one. It should not do that when it publishes
a new one, since a relay might delete that as well. A receiver MAY act on a deletion request. If it does,
the request MUST pass Section 2.2, and its `pubkey` MUST be that of the advertisement.

## 4. The list of inbox relays

A message reaches a node only on a relay on which it waits. A node with a NAT endpoint names these relays in
its advertisement. But the responder also has to answer an initiator, which may have no advertisement. So
there is also a separate list, which Nostr uses for private messages [NIP17].

A node that takes part in traversals SHOULD publish this list on its inbox relays. On each of them it SHOULD
keep a request open for all events of kind 21059 that have its public key in a `p` tag, because relays do
not store these.

| Field | Value |
| ----- | ----- |
| `pubkey` | The node key |
| `created_at` | Now, in seconds |
| `kind` | 10050 |
| `tags` | `["r", <relay URL>]` for each inbox relay. No `expiration` |
| `content` | Empty |

Relays keep only the newest list of each node. To send to a node, another asks the relays that it uses
itself for kind 10050 with the `pubkey` of the node.

- A reader SHOULD use only a list that passes Section 2.2 and has the `pubkey` of the node it has asked for,
  and of these the newest. A false one with a later time does not count.
- It SHOULD take the relays from all `r` tags that have only a URL. It MAY also take them from `relay` tags,
  which is the form in Nostr.
- It MAY ignore an old list, but MUST NOT ignore one that is less than 30 days old. A node that wants its
  list to be used therefore publishes it again within that time.

## 5. The offer and the answer

### 5.1 The three layers

An offer or an answer is packed into three events, one in the other, as NIP-59 [NIP59] describes:

1. **The rumor** has the content. It has an `id` like every event, but is not signed.
2. **The seal** contains the rumor, encrypted with NIP-44 version 2 from the sender's node key to that of
   the recipient. It is signed with the sender's node key, and so proves who the sender is.
3. **The wrap** contains the seal, encrypted once more, from a new key to that of the recipient, and is
   signed with this new key. A relay sees only who it is for.

| Field | Rumor | Seal | Wrap |
| ----- | ----- | ---- | ---- |
| `pubkey` | The sender's node key | The sender's node key | The new key |
| `created_at` | Now | Any time. NIP-59 recommends one at random in the past two days | Now |
| `kind` | 14 | 13 | 21059 |
| `tags` | `["p", <recipient>]` | None | `["p", <recipient>]`, then `["expiration", <time>]` |
| `content` | The offer or answer, as JSON | The rumor as JSON, encrypted | The seal as JSON, encrypted |
| `sig` | None | With the node key | With the new key |

- The `expiration` is the `expiresAt` of the message, in seconds, rounded down, or later if an offer is sent
  again (Section 5.7).
- A sender MUST make a new key for each wrap, and MUST NOT use it for anything else. Whoever learns it can
  see who the sender was.
- Relays do not store events of kind 21059, but only pass them on to those who are waiting. NIP-59 uses kind
  1059, which is stored.

**Where to send it.** A sender SHOULD send the wrap to each relay in the recipient's list of inbox relays
that it uses itself. An initiator SHOULD also send it to each in `signalRelays` of the advertisement that it
uses itself. A sender MAY use others too.

### 5.2 The offer

With the offer, the initiator says who it is, whom it wants to reach, and at which addresses it can be
reached itself. For example:

```json
{"type":"offer","sessionId":"1830297600000-0123456789abcdef",
 "issuedAt":1830297600000,"expiresAt":1830297720000,
 "nonce":"1830297600000-0123456789abcdef",
 "senderNpub":"npub1lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmus6gq266",
 "recipientNpub":"npub1mlcawle2vuw97dscxundkg6phev0atsa5t0vakzrys8hk5pt5evssm7a0a",
 "reflexiveAddress":{"protocol":"udp","ip":"198.51.100.10","port":40000},
 "localAddresses":[],"stunServer":"stun:stun.l.google.com:19302"}
```

| Member | Type | Description |
| ------ | ---- | ----------- |
| `type` | text, required | `offer` |
| `sessionId` | text, at most 128 bytes, required | A name for this traversal. It SHOULD be new each time. It should contain enough at random that nobody can guess it, since punch packets are recognized by it (Section 6.4) |
| `issuedAt` | time, required | When the offer was made |
| `expiresAt` | time, required | Until when it is valid. 120 s later is common |
| `nonce` | text, at most 128 bytes, required | Comes back in the answer, by which the initiator finds the offer that belongs to it. Nobody should be able to guess it either. It can be the same as `sessionId` |
| `senderNpub` | text, required | The npub of the initiator |
| `recipientNpub` | text, required | The npub of the responder |
| `reflexiveAddress` | address | The outside address of the initiator (Section 6.1), if it knows it |
| `localAddresses` | list of addresses, required | Other addresses of the same socket (Section 6.1), such as on a private network. Can be empty |
| `stunServer` | text | The STUN server that reported the outside address. A receiver ignores it |

A *time* is a whole number of milliseconds, from 0 to 2^64 - 1. The length of a text is that in UTF-8. An
*address* is an object:

| Member | Type | Description |
| ------ | ---- | ----------- |
| `protocol` | text, required | `udp`. A receiver ignores it |
| `ip` | text, required | An IPv4 address, or an IPv6 address without brackets. If it is neither, the receiver ignores only this address |
| `port` | whole number from 0 to 65535, required | |

An npub MUST be in the form of FRC-1101. A receiver SHOULD compare it as text, so another spelling of the
same key is not accepted.

### 5.3 The answer

With the answer, the responder gives its own addresses, or says that it has none. For example:

```json
{"type":"answer","sessionId":"1830297600000-0123456789abcdef",
 "issuedAt":1830297601500,"expiresAt":1830297721500,
 "nonce":"1830297601500-fedcba9876543210",
 "senderNpub":"npub1mlcawle2vuw97dscxundkg6phev0atsa5t0vakzrys8hk5pt5evssm7a0a",
 "recipientNpub":"npub1lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmus6gq266",
 "inReplyTo":"1830297600000-0123456789abcdef","accepted":true,
 "reflexiveAddress":{"protocol":"udp","ip":"203.0.113.20","port":50000},
 "localAddresses":[],"stunServer":"stun:stun.l.google.com:19302",
 "punch":{"startAtMs":1830297603500,"intervalMs":200,"durationMs":10000},
 "reason":null,"offerReceivedAt":1830297600800}
```

It has the members of the offer, with these differences:

| Member | Type | Description |
| ------ | ---- | ----------- |
| `type` | text, required | `answer` |
| `sessionId` | text, required | That of the offer |
| `nonce` | text, required | A new value. A receiver ignores it |
| `inReplyTo` | text, required | The `nonce` of the offer |
| `accepted` | `true` or `false`, required | `true` if the responder has an address to give. The answer then has at least one address, and `punch` |
| `reason` | text | Why not. Not empty if `accepted` is `false` |
| `punch` | object | When and how the responder sends its punch packets (Section 6.3). The initiator ignores it |
| `offerReceivedAt` | time | MAY be there: when the offer arrived. The initiator can use it to estimate how far the two clocks are apart |

`punch` has three members, all required and whole numbers of milliseconds from 0 to 2^64 - 1: `startAtMs`,
the time of the first packet, `intervalMs`, the time between two rounds, and `durationMs`, how long it goes
on.

`true` does not promise that the responder will send anything. It may find none of the initiator's addresses
usable.

### 5.4 When a message arrives

A recipient SHOULD open a wrap in these steps, and silently discard it if one fails:

1. It checks the wrap (Section 2.2). The kind has to be 21059. Since the clocks can differ, it MAY take a
   wrap for some time after its expiration, but no longer than `S` (Section 5.6).
2. It decrypts the content with its own node key and the `pubkey` of the wrap. That gives the seal.
3. It checks the seal (Section 2.2).
4. It decrypts the content of the seal with its own node key and the `pubkey` of the seal. That gives the
   rumor, and in it the offer or answer.

**A recipient MUST take the `pubkey` of the seal as the sender, and nothing else.** Everything else could be
written there by anyone.

If it is an answer to this node, by its `type` and `recipientNpub`, it belongs to the offer whose `nonce` is
in `inReplyTo`. If the node is not waiting for an answer to such an offer, it discards it. If it is an offer
to this node, Section 5.5 applies. Anything else is discarded.

**Not without limit.** Anyone can send wraps, and each can cost the node two signature checks and two
decryptions. It MAY discard some unopened. But so that real ones get through, it MUST NOT do so before it
has opened 5 in the last second. In the same way it MAY discard an offer unchecked, but not before it is
busy with 16 offers, or with 4 of the same sender.

### 5.5 When an offer arrives

Whose offers a node answers is its own choice. It can answer only those whom it is configured to reach in
this way, for example. The reference implementation does so unless it is told otherwise. Two nodes then need
each other in their configuration.

A node that wants to answer SHOULD check that:

- the offer is fresh (Section 5.6), as of when it arrived;
- `senderNpub` is that of the sender;
- Section 5.7 does not forbid an answer;
- it has not had this `sessionId` before;
- it has a relay to which it can send the answer.

If not, it silently discards the offer. It may also do so if it has no room for another peer (FRC-1201),
since the path would then be of no use. The initiator cannot tell the reasons apart, or from a lost message.

If all is well, the node SHOULD find out its addresses (Section 6.1) and send an answer.

**Remembering the `sessionId`.** The node SHOULD remember it until the offer would no longer be fresh, so
that nobody can make it answer the same one again. If it has no room for more, it MAY refuse new offers.
That is safer than forgetting an old one.

**When the answer arrives,** the initiator SHOULD check that:

- both the offer and the answer are fresh, as of now;
- `sessionId` is that of the offer;
- `senderNpub` is that of the sender, and the offer went to that node;
- there is at least one address if `accepted` is `true`, and a `reason` if it is `false`.

If one of these fails, or if `accepted` is `false`, the traversal is over. If no answer comes, the initiator
can give up, but MUST NOT do so within 120 s of its offer.

### 5.6 What is fresh

An old message that somebody has kept must not count. A receiver has two values for this: `T`, how long a
message is valid, which MUST be at least 120 s, and `S`, how far the two clocks may be apart, which MUST be
at least 60 s. A message is *fresh* if all of these are true, with all times in milliseconds:

```text
issuedAt <= now + S
now      <  issuedAt + T + S
now      <  expiresAt + S
```

A sender can make the time shorter with `expiresAt`, but not longer than the receiver allows.

### 5.7 When both start at once

Two nodes may each send the other an offer at the same time. Two traversals would come of it, and they could
end up with sockets that do not belong together. So only the one of the node with the smaller node address
goes on, compared as in FRC-1201:

- A node SHOULD NOT answer an offer from a node to which it is itself making a traversal, if its own node
  address is the smaller. It is making one from the moment it sets out to, even before its offer is sent,
  until it is over.
- If it is waiting for the answer to its own offer, it SHOULD send that offer again, unchanged, in a new
  wrap. The first may not have arrived. Once is enough for each traversal.
- The node with the larger node address answers. If it already had the first offer, it knows the `sessionId`
  and discards the second.

The smaller node's traversal can still fail before it has sent an offer. The other node then has to try
again.

A node that has answered an offer should not start a traversal to the same node until that one is over. And
it should answer the offers of every node to which it starts traversals. Otherwise two nodes can keep each
other waiting.

## 6. Punching

### 6.1 The outside address

Each side opens a new UDP socket for the traversal, and uses it for everything that follows, because a NAT
gives each socket an address and port of its own. Before it sends its offer or answer, it finds out its
*reflexive address*: the address and port at which the socket is seen from the Internet. How it does that is
its own choice. Usually it asks a STUN server [RFC8489] from this socket, which answers with the address and
port that the question came from.

If it does not find it out, it leaves the address out. It MAY list others in `localAddresses`, such as its
address on a private network, for a node that is on the same one. If a message has no address at all, the
other side has nothing to send to, and the traversal cannot succeed.

A socket may be for IPv4 only or for IPv6 only. The two nodes then need addresses of the same kind. The
reference implementation uses only IPv4, so a node should list an IPv4 address if it can.

### 6.2 Where to send

A node picks its *targets* from the addresses that the other side has sent:

- It SHOULD NOT have more than 8.
- It SHOULD NOT take one with port 0, or whose address is unspecified, loopback, link-local, multicast,
  `255.255.255.255`, or in `100.64.0.0/10`. An IPv4 address in an IPv6 form (`::ffff:0:0/96`) counts as the
  IPv4 address.
- Which of the others it takes is its own choice. The other side could name addresses in the node's private
  network to have packets sent there. The reference implementation therefore takes a private address only if
  an address that it has listed itself, or its reflexive one, is on the same network. So two nodes that want
  to meet on a private network both have to list their addresses.

### 6.3 When to send

A node listens (Section 6.5) from the moment it has its targets: the responder when it has sent the answer,
and the initiator when it has checked the answer.

It SHOULD send punch packets in *rounds*. In each round, one goes to each target. The rounds are numbered
from 0.

| | Responder | Initiator |
| - | --------- | --------- |
| First round | At `startAtMs`, or at once if that has passed. It chooses a time soon after the answer, 2 s are common | After a time of its own, counted from when it has checked the answer. Also 2 s |
| Time between rounds | `intervalMs`, 200 ms are common | Its own choice |
| No new round, counted from the first, after | `durationMs`, 10 s are common | Its own choice |

The two do not have to start at the same moment. The time between two rounds MUST NOT be less than 20 ms. If
a node takes an address (Section 6.5), it sends no more rounds and answers no more probes.

If nothing comes, a node can give up, but MUST NOT do so within 10 s of when it began to listen, unless it
has no targets.

### 6.4 The punch packet

A *probe* asks for an answer, and an *ack* is the answer. Both are UDP datagrams of 24 bytes:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  |             magic             |
      +-------------------------------+
   4  |           sequence            |
      +-------------------------------+
   8  :       discriminator (16)      :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `magic` | 0 | `u32be` | `0x4E505443` for a probe, `0x4E505441` for an ack. FRC-1301 reserves both |
| `sequence` | 4 | `u32be` | The number of the round. In an ack, that of the probe |
| `discriminator` | 8 | `bytes[16]` | The first 16 bytes of the SHA-256 of `sessionId` in UTF-8 |

The discriminator tells one traversal from another. It proves nothing: everyone on the way can read and copy
it.

### 6.5 What to do with one that arrives

A node SHOULD treat each datagram on this socket like this:

1. If its IP address is not that of a target, it silently discards it.
2. If it is shorter than 24 bytes, or its `magic` or discriminator is wrong, it discards it. More bytes are
   ignored.
3. If it is a probe, it sends an ack with the same `sequence` back to where it came from. The other side may
   need it, since this node can now stop sending.
4. Whether probe or ack, if address and port are those of a target, it takes this address (Section 6.6).
5. If only the port is different, the other side's NAT has given it a new port for this node. That is worth
   trying, but one that fits exactly is better. The node remembers it and waits a little longer, counted
   from the first such packet and not past the end of its listening. If nothing better comes, it takes the
   last one it has remembered.

Packets of the handshake can already arrive in this time, if the other side was faster. They are lost, and
FRC-1201 has them sent again. If no probe or ack of a node gets through before it takes an address and
stops, the other side hears nothing that it can use, and the traversal fails.

### 6.6 Taking the path

When a node has taken an address, it SHOULD NOT use the path if:

- it has no room for another peer;
- it already has a link with this node.

It then closes the socket. Otherwise it SHOULD make the socket a UDP transport (FRC-1301), and dial the
other over it, with the node key that it expects (FRC-1201). Both do that, so the two handshakes cross, and
FRC-1201 says which one stays. If the node is already dialing the other in another way, it uses the path all
the same, since it cannot know whether that attempt will succeed. Everything else is as for any other link.

## 7. Conformance

Nostr rendezvous is optional. An implementation of FIPS version 1 conforms without it. One that has it MUST
conform to this document.

It has four parts: publishing an advertisement, using those of others, starting traversals, and answering
offers. Which of them a node has, or has turned on, is its own choice, and what is said about a part binds
only a node that has it. Section 2 binds all of them, and Sections 4 to 6 every node that starts traversals
or answers offers.

Times and limits that are called common are only a recommendation. Those with a MUST are in Appendix A.

## 8. Security considerations

**An advertisement proves who wrote it, and not that it is true.** Anyone can make keys without number and
publish an advertisement with each. A node that dials everyone whom it finds can so be led to addresses of
the attacker's choice. Section 3.4 only keeps out those that are never right. Many advertisements can also
name the same address, and then everyone who dials them sends there. So a node does well to limit how many
attempts it has at a time to one IP address that it knows only from advertisements, as FRC-1201 demands for
nodes found with mDNS. A node may limit how many advertisements it keeps. A flood of new ones can then keep
out real ones that it does not know yet.

**A name can lead into the node's own network,** if it is dialed without the check of Section 3.5.

**Relays** can hold back or delay everything. Using several helps. They can read neither offers nor answers,
and can forge no event of a node. If they send something that was not asked for, the checks find it out. If
they send an advertisement that has been replaced but has not expired, a receiver that has not seen the
newer one cannot tell.

**An old message.** Only the recipient can open a wrap and get at the seal, so nobody else can put it into a
new one. Someone who has kept a wrap can send it again. It is fresh for only a few minutes, and in that time
the responder knows its `sessionId`. The answer goes to the real initiator in any case.

**A node key stolen later opens old messages.** The frames of a link and the messages of a session stay
closed to someone who has recorded them and steals a node key later. Offers and answers do not, since the
recipient's node key is all it takes to read them. Someone who has kept the wraps then learns who sent them,
when, and at which addresses.

**Punch packets can be aimed at others.** Whoever sends an offer chooses where the responder sends its
probes, before anything has shown that those addresses are theirs. That is why a node has few targets and
leaves time between rounds. How long it sends, how many offers it handles at a time and whom it answers is
its own choice, and it should be careful with all three. A node sends acks only to the IP address of a
target, so it cannot be used against others. Whoever can forge the answer of a STUN server can also choose
an address to which the other side sends.

**Punch packets prove nothing.** Someone on the way can forge them. Someone who is not cannot, as long as
the `sessionId` cannot be guessed. The worst that comes of it is that the node takes a wrong port at the
right address. The handshake then fails, and the traversal has been in vain.

**Clocks.** A node whose clock is wrong by more than a minute may discard real messages, or have its own
discarded.

**A relay can choose when a node signs a login,** and part of what it signs. FRC-1101 says how to sign so
that this is safe.

**Common mistakes:**

- Taking the `pubkey` of the wrap for the sender.
- Taking the discriminator for a proof.
- Answering or taking a punch packet from an IP address that is not a target.
- Letting `expiresAt` make a message valid for longer.
- Judging an advertisement by a `created_at` in the future.
- Using the key of a wrap twice.

## 9. Privacy considerations

**An advertisement is public,** and is meant to be. It ties the addresses of a node to its public key, by
which everyone knows it in the mesh, too. It shows which relays and STUN servers it uses, and when it is
running. An onion address is no longer anonymous then.

**The list of inbox relays is public too.** A node that takes part in traversals publishes it, even if it
does not publish an advertisement. It shows the key, the relays, and when the node was there.

**The relays** see who gets messages and when. They see from which address a node connects and which public
key it is waiting for, and so can often tell who sent a message, although it does not say so. When a node
asks for the advertisement or list of another, they learn whom it wants to reach.

**The other side** learns the node's outside address, those on its private network if it lists them, and how
its clock is set. A node that answers every offer tells that to everyone who knows its public key.

**On the way,** everyone can see that the two addresses are trying to reach each other.

## 10. Registries

This document creates one registry. The registry page has its current content and the rules that apply to
it. Its policy is FRC Required.

The kinds 37195 and 21059 are not registered with Nostr. They are from the ranges that NIP-01 gives for
events of which only the newest is kept, and for those that are not stored.

### 10.1 Advertised transports

- **What the values identify**: the form of an address in an advertisement, by the text in `transport`
  (Section 3.2).
- **Unknown values**: the receiver ignores the endpoint and uses the others, so transports can be added.

| Value | Name | Defined in |
| ----- | ---- | ---------- |
| `udp` | UDP, directly or by a traversal | Section 3.2 |
| `tcp` | TCP | Section 3.2 |
| `tor` | Tor | Section 3.2 |

## 11. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1101, "Identity and Addressing Version 1", for keys, npubs and node addresses.
- FRC-1201, "FIPS Mesh Protocol Version 1", for the handshake on a new path.
- FRC-1301, "Transports Version 1", for UDP and the forms of addresses.
- [NIP01], [NIP09], [NIP17], [NIP40], [NIP42], [NIP44], [NIP59] The Nostr Implementation Possibilities:
  basic protocol; deletion; private messages; expiration; login to relays; encryption, version 2; gift wrap.
- [RFC4291] "IP Version 6 Addressing Architecture", RFC 4291.
- [RFC8259] "The JavaScript Object Notation (JSON) Data Interchange Format", RFC 8259.
- [TORV3] The Tor Project, "Tor Rendezvous Specification - Version 3".
- [UAX44] "Unicode Character Database", Unicode Standard Annex #44.
- [FIPS180-4] "Secure Hash Standard (SHS)", FIPS PUB 180-4, for SHA-256.

For context:

- [BIP340] "Schnorr Signatures for secp256k1", Bitcoin Improvement Proposal 340, for the keys in Appendix B.
- [RFC8489] "Session Traversal Utilities for NAT (STUN)", RFC 8489.

## Appendix A. Values

Fixed values are the same for every node. A bound limits what a node may choose for itself.

| Value | What it is | Kind |
| ----- | ---------- | ---- |
| 128 bytes | Longest `sessionId` and `nonce` of an offer (Section 5.2) | Fixed |
| 100 tags | Most that a receiver has to accept in an event (Section 2.2) | Bound |
| 8192 bytes, 32 entries | Size up to which a receiver has to accept an advertisement (Section 3.2) | Bound |
| 30 days | Least age at which a list of inbox relays may be ignored (Section 4) | Bound |
| 120 s | Least time for which a message is valid, and for which the initiator waits (Sections 5.5 and 5.6) | Bound |
| 60 s | Least difference between two clocks that a receiver accepts (Section 5.6) | Bound |
| 5 a second | Wraps that a node opens before it discards any (Section 5.4) | Bound |
| 16, and 4 from one sender | Offers that a node handles at a time before it discards any (Section 5.4) | Bound |
| 8 | Most targets (Section 6.2) | Bound, recommended |
| 20 ms | Least time between two rounds (Section 6.3) | Bound |
| 10 s | Least time that a node listens for punch packets (Section 6.3) | Bound |

## Appendix B. Test vectors

Signatures and encrypted values are different each time, so most of them are left out. The `id` of an event
does not depend on its signature. JSON is sent on one line, without white space outside of texts and in the
order shown.

### B.1 Nodes and values

The keys are those of the first two test vectors of [BIP340].

| Quantity | Value |
| -------- | ----- |
| Secret key of A | `0000000000000000000000000000000000000000000000000000000000000003` |
| Public key of A | `f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9` |
| Node address of A | `7c79f3071e28344e8153bf6c73c294eb` |
| Secret key of B | `b7e151628aed2a6abf7158809cf4f3c762e7160f38b4da56a784d9045190cfef` |
| Public key of B | `dff1d77f2a671c5f36183726db2341be58feae1da2deced843240f7b502ba659` |
| Node address of B | `4fbdbf30768ac87343fc0ebf5a5ed37c` |
| `created_at` | 1830297600, the beginning of 2028 |
| `sessionId` | `1830297600000-0123456789abcdef` |

Their npubs are in Sections 5.2 and 5.3.

### B.2 Advertisement

A publishes the content of Section 3.2, valid for an hour. The tags are:

```text
[["d","fips-overlay-v1"],["protocol","fips-overlay-v1"],["version","1"],
 ["expiration","1830301200"]]
```

- The `id` is `8f7476a38d5f5ea8c139b8cef70a215f9733a5ee36dd2fab0f164e7123c9436e`.
- With only the TCP endpoint, and without `signalRelays` and `stunServers`, it is
  `2125115451bf9f6ea8b4b77005d0581d48a10c9519f027e55f5ce37f79fd8348`.

How long an advertisement is valid, for a receiver with an `a` of 60 s, one minute after B.2 was published:

| Advertisement | `b` | `created` | `until` |
| ------------- | --- | --------- | ------- |
| B.2 | 7200 s | 1830297600 | 1830301200, its expiration |
| B.2 | 1800 s | 1830297600 | 1830299400 |
| `created_at` 1830301200, `expiration` 1830304800 | 3600 s | 1830297720 | 1830301320 |
| As B.2, but the first `expiration` tag is `abc` and a second one is 1830298200 | 7200 s | 1830297600 | 1830304800 |

### B.3 List of inbox relays

B publishes the relays `wss://relay.damus.io` and `wss://nos.lol`. The `id` is
`22f5a40a97c6afa71c2f93119f0dedaaf11e58cf6207bbd6b04f6fd6da7c0f1b`.

### B.4 Offer and answer

The offer of Section 5.2 is from A to B, and the answer of Section 5.3 from B to A. The `id` of the rumor
with the offer, with the `created_at` of B.1, is
`e9ebb384ff7b36f0ea8503e3cfded1b14c7b3d3a8e04d5f5074f0050981d6bd3`.

An answer that says no:

```text
{"type":"answer","sessionId":"1830297600000-0123456789abcdef",
 "issuedAt":1830297601500,"expiresAt":1830297721500,
 "nonce":"1830297601500-fedcba9876543210",
 "senderNpub":"npub1mlcawle2vuw97dscxundkg6phev0atsa5t0vakzrys8hk5pt5evssm7a0a",
 "recipientNpub":"npub1lycg5qvjtrp3qjf5f7zl382j9x6nrjz9sdhenvyxq8c3808qxmus6gq266",
 "inReplyTo":"1830297600000-0123456789abcdef","accepted":false,
 "reflexiveAddress":null,"localAddresses":[],"stunServer":null,
 "punch":null,"reason":"no-usable-addresses","offerReceivedAt":1830297600800}
```

If A and B start at the same time, B has the smaller node address. B does not answer A's offer, A answers
that of B, and B's traversal goes on.

### B.5 Fresh or not

With a `T` of 120 s and an `S` of 60 s, in milliseconds from 1830297600000:

| `issuedAt` | `expiresAt` | Now | Fresh |
| ---------- | ----------- | --- | ----- |
| 0 | 120000 | 1000 | Yes |
| 0 | 120000 | 179999 | Yes |
| 0 | 120000 | 180000 | No |
| 0 | 10000 | 69999 | Yes |
| 0 | 10000 | 70000 | No |
| 60000 | 180000 | 0 | Yes |
| 60001 | 180001 | 0 | No |

### B.6 Punch packets

| Packet | Bytes |
| ------ | ----- |
| Probe, round 0 | `4e50544300000000d4bf9bd274d1dba5ac253c5842680c5f` |
| Its ack | `4e50544100000000d4bf9bd274d1dba5ac253c5842680c5f` |
| Probe, round 5 | `4e50544300000005d4bf9bd274d1dba5ac253c5842680c5f` |

### B.7 Addresses

These pass Section 3.4:

| Transport | `addr` |
| --------- | ------ |
| `udp` | `nat`, `NAT`, `8.8.8.8:+2121`, `198.18.0.1:2121`, `[2600::1]:2121`, `[::ffff:8.8.8.8]:2121`, `[64:ff9b::8.8.8.8]:2121`, `example.com:+080` |
| `tcp` | `fips.example.com:8443`, `example.com.:443`, `my_container:2121`, `123.example:80`, `0xdeadbeef.example:443`, a name of 253 characters with parts of at most 63 |
| `tor` | `fipsopendiscoveryseedxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.onion:443`, although its checksum is wrong |

These do not:

| Why | `addr` |
| --- | ------ |
| No address at all | `tcp` or `tor` with `nat`, an empty text, `example.com` without a port, `example.com:0`, `2600::1:2121` without brackets, `exa mple.com:80`, `bücher.de:443` |
| An address that is not used | `10.0.0.1:2121`, `100.64.0.1:2121`, `0.1.2.3:2121`, `192.0.2.1:2121`, `240.0.0.1:2121`, `[fd00::1]:2121`, `[2001:db8::1]:2121` |
| The same in another form | `[::ffff:10.0.0.1]:2121`, `[64:ff9b::10.0.0.1]:2121`, `[::8.8.8.8]:2121`, `[::ffff:0:8.8.8.8]:2121` |
| A number as a name | `127.1:2121`, `2130706433:2121`, `0x7f000001:2121`, `010.0.0.1:2121`, `10.0.0.1.:2121` |
| This machine by name | `localhost:80`, `localhost.:80`, `foo.localhost:80` |
| Something else in the brackets | `[2600::1%0]:2121`, `[fe80::1%eth0]:2121`, `[ 10.0.0.1]:2121`, `[localhost]:80`, `[example.com]:443`, `[]:80` |
| A name that is too long | a part of 64 characters, a name of 254 characters |
| `tor`, but no onion address of version 3 | `abc.onion:443`, `abcdefghij234567.onion:443`, 55 letters and a `1` before `.onion:443`, `example.com:443`, `10.0.0.1:443` |

`nat` with a space before or after it passes for `udp`, but is not a NAT endpoint.

### B.8 A whole message

This wrap contains the rumor of B.4, from A to B. The lines of `content` and `sig` belong together without
anything between them.

```text
{"id":"14c912bc75f4dcffcc8d8b4ab2a4daf933fa4f048c8c796a9877bd28255ef7ad",
 "pubkey":"425dc7e2c315780981f2945b7d8aa73ef4560fb504aa2a6c625a0df805c45123",
 "created_at":1830297600,"kind":21059,
 "tags":[["p","dff1d77f2a671c5f36183726db2341be58feae1da2deced843240f7b502ba659"],
         ["expiration","1830297720"]],
 "content":"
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",
 "sig":"d8c26443cc9393338bfa0c52d7a8d5a5102834fd05a95022fb2e137383bc392a
336ccb481798f1f30c98cb5b5029af56c294e8a8220bf10cb5e3d6964841ae0a"}
```

B opens it with its secret key. The seal is of kind 13, from A, with the `id`
`2679ed7d8ba6b376a80c5e039021d2d69aae276b7682bb8f58de23445cee11a9`. In it is the rumor of B.4.
