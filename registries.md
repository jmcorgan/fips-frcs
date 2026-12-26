# FIPS Registries

A registry is a set of assigned values: message types, flag bits, port numbers, error codes and similar
code points, or a list of names that later FRCs may add to. This page holds every registry in FIPS and the
current assignments in each. It serves the role the IANA registries serve for the RFC series. No FRC that
creates a registry is published yet. Until one is, its values are in the draft, and Section 6 says where.

This page is not an FRC, because an FRC is frozen and a registry grows. FRC-0001, Section 6, makes its
assignments part of the FIPS standards.

## 1. Requirement language

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED, NOT
RECOMMENDED, MAY and OPTIONAL on this page are to be interpreted as described in BCP 14 [RFC2119]
[RFC8174] when, and only when, they appear in all capitals.

## 2. Conformance

These rules apply to an implementation of any FRC that uses a registry.

1. For each function it implements, an implementation MUST use the value assigned to that function here.
2. An implementation MUST NOT use an assigned value for any other purpose.
3. An implementation MUST NOT send a value that is unassigned or reserved. The exceptions are values for
   experimental and private use, within the limits of Section 4, and what the registry itself allows.
4. On receiving a value that is unassigned, or that it does not implement, an implementation MUST do what
   the registry says for unknown values.

Which functions an implementation has to provide is set by the FRCs, not by this page. A new assignment
therefore never makes a conforming implementation non-conforming: until it implements the new function, it
treats the value as unknown.

## 3. What a registry states

An FRC that creates a registry MUST state, in one section:

1. the registry's name;
2. what its values identify, and where they appear in a message;
3. the size and type of a value, and any ranges;
4. the assignment policy of each range (Section 4);
5. what a receiver does with an unknown value;
6. the first assignments.

Some registries hold names that are never sent, such as the permitted uses of a key. Such a registry has no
size, type or ranges. Instead of item 5, it states what an implementation may not do without an entry.

The registry is added to this page when that FRC is published. Until then, its values are in the draft and
can still change.

Item 5 decides whether a registry can grow. Where receivers ignore unknown values, new ones can be added
without harm to nodes already running. Where receivers reject them, they cannot.

## 4. Assignment policies

Each range of values has one of these policies. The names follow [RFC8126] where the meaning is close.

| Policy | Meaning |
| ------ | ------- |
| FRC Required | Assigned to a published FRC that defines the value's use |
| Editor Review | Assigned by the editor on request, with a description of the use |
| Experimental Use | Never assigned. For trials, where another trial may be using the same value |
| Private Use | Never assigned. For use among nodes that have agreed on its meaning |
| Reserved | Not available |

A standard MUST NOT depend on a value for experimental or private use.

## 5. Assigning a value

A request names the registry, the value or range wanted, and its use, with the FRC that defines it where
the policy requires one. It is made as an issue or a pull request on this page. The editor decides it by
the policy of the range.

An assigned value MUST NOT be assigned again for a different use. A value no longer in use is marked
deprecated and stays assigned.

If this page and the FRC that defines a value disagree about what it means, the FRC is right. For which
values are assigned, this page is.

## 6. Registries

### 6.1 No protocol version

None.

### 6.2 FIPS version 1

Proposed in drafts. The entries of each are in its draft, and move to this page when that is published:

| Registry | Proposed in |
| -------- | ----------- |
| Uses of the node key | [FRC-1101](frc-1101-identity-and-addressing-version-1.md), Section 9.1 |
| FMP message types | [FRC-1201](frc-1201-fips-mesh-protocol-version-1.md), Section 16.1, and [FRC-1203](frc-1203-fips-multipath-version-1.md), Section 13.1 |
| FMP frame flags | [FRC-1201](frc-1201-fips-mesh-protocol-version-1.md), Section 16.2 |
| FMP disconnect reasons | [FRC-1201](frc-1201-fips-mesh-protocol-version-1.md), Section 16.3 |
| FMP versions and phases | [FRC-1201](frc-1201-fips-mesh-protocol-version-1.md), Section 16.4 |
| Path flags | [FRC-1203](frc-1203-fips-multipath-version-1.md), Section 13.2 |
| Path capabilities | [FRC-1203](frc-1203-fips-multipath-version-1.md), Section 13.3 |
| Path close reasons | [FRC-1203](frc-1203-fips-multipath-version-1.md), Section 13.4 |
| Path extension types | [FRC-1203](frc-1203-fips-multipath-version-1.md), Section 13.5 |
| Transports | [FRC-1301](frc-1301-transports-version-1.md), Section 13.1 |
| Ethernet frame types | [FRC-1301](frc-1301-transports-version-1.md), Section 13.2 |
| Ethernet beacon versions | [FRC-1301](frc-1301-transports-version-1.md), Section 13.3 |
| Reserved UDP prefixes | [FRC-1301](frc-1301-transports-version-1.md), Section 13.4 |
| mDNS TXT keys | [FRC-1301](frc-1301-transports-version-1.md), Section 13.5 |
| TreeAnnounce versions | [FRC-1401](frc-1401-spanning-tree-protocol-version-1.md), Section 11.1 |
| FSP versions and phases | [FRC-1501](frc-1501-fips-session-protocol-version-1.md), Section 16.1 |
| FSP flags | [FRC-1501](frc-1501-fips-session-protocol-version-1.md), Section 16.2 |
| FSP inner flags | [FRC-1501](frc-1501-fips-session-protocol-version-1.md), Section 16.3 |
| FSP message types | [FRC-1501](frc-1501-fips-session-protocol-version-1.md), Section 16.4 |
| FSP signal types | [FRC-1501](frc-1501-fips-session-protocol-version-1.md), Section 16.5 |
| FSP ports | [FRC-1501](frc-1501-fips-session-protocol-version-1.md), Section 16.6 |
| Advertised transports | [FRC-1601](frc-1601-nostr-rendezvous-version-1.md), Section 10.1 |
| IPv6 shim formats | [FRC-1701](frc-1701-ipv6-over-fips-version-1.md), Section 10.1 |

### 6.3 FIPS version 2

None yet.

## 7. Form of an entry

Each registry is listed in this form. The example is not part of FIPS.

> **Example message types**
>
> - Created by: FRC-NNNN, Section N
> - Identifies: the type of an example message, in its first byte (`u8`)
> - Unknown values: the receiver discards the message and keeps the link
>
> | Range | Policy |
> | ----- | ------ |
> | `0x00` | Reserved |
> | `0x01` to `0x7F` | FRC Required |
> | `0x80` to `0xFF` | Private Use |
>
> | Value | Name | Defined in | Notes |
> | ----- | ---- | ---------- | ----- |
> | `0x01` | `Hello` | FRC-NNNN, Section N | |
> | `0x02` | `Goodbye` | FRC-NNNN, Section N | Deprecated |

## 8. References

- FRC-0001, "The FRC Process".
- [RFC2119] "Key words for use in RFCs to Indicate Requirement Levels", BCP 14.
- [RFC8126] "Guidelines for Writing an IANA Considerations Section in RFCs", BCP 26.
- [RFC8174] "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14.
