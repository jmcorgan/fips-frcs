---
FRC: "0002"
Title: How to Read an FRC
Category: Best Current Practice
Status: Draft
Editor: Johnathan Corgan
---

## Abstract

This document explains the notation FRCs share: which words are requirements, how numbers and data
types are written, and how messages are drawn.

## 1. Requirements

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED, NOT
RECOMMENDED, MAY and OPTIONAL in FRCs are to be interpreted as described in BCP 14 [RFC2119] [RFC8174]
when, and only when, they appear in all capitals.

In short: MUST is an absolute requirement, SHOULD is a requirement unless there is a good reason not to,
and MAY is a free choice.

Message layouts, tables of assigned values and definitions of terms are requirements too, without a
key word in every line. Examples, notes and explanations of why are not.

## 2. Numbers

- Numbers are decimal. `0x` marks hexadecimal and `0b` binary.
- In `0x4X`, the `X` is any digit: `0x40` to `0x4F`.
- A byte is eight bits. Bit 7 is the highest and bit 0 the lowest, so `0x80` is bit 7.
- Sizes are in bytes, and times carry a unit: `us`, `ms` or `s`.
- Keys, hashes and other raw data are written as lowercase hexadecimal with no prefix.

## 3. Data types

| Type | Meaning |
| ---- | ------- |
| `u8` | Unsigned 8-bit integer |
| `u16le`, `u32le`, `u64le` | Unsigned integer, least significant byte first |
| `u16be`, `u32be`, `u64be` | Unsigned integer, most significant byte first |
| `i8`, `i16le`, `i16be` and so on | The same, signed (two's complement) |
| `varint` | Unsigned integer of variable length (unsigned LEB128). The FRC gives the largest value, and says whether a longer encoding than needed is accepted |
| `bytes[n]` | Exactly `n` bytes |
| `bytes[field]` | As many bytes as the named field says |
| `bytes[rest]` | Everything up to the end of the message |

**FIPS uses both byte orders.** Look at the type each time: there is no default.

`a || b` means `a` followed by `b`, and `len(a)` is the length of `a` in bytes.

In calculations, `a^b` is `a` to the power of `b`, `a mod b` is the remainder of `a` divided by `b`,
`floor(a)` is `a` rounded down, and `|a|` is `a` without its sign. `a << b` is `a * 2^b`, and `a >> b` is
`floor(a / 2^b)`.

## 4. Messages

A message is shown as a drawing, four bytes to a row, and a table of its fields:

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  | type  | flags |    length     |
      +-------+-------+-------+-------+
   4  |        receiver_index         |
      +-------+-------+-------+-------+
   8  :            payload            :
      +-------------------------------+
```

| Field | Offset | Type | Description |
| ----- | ------ | ---- | ----------- |
| `type` | 0 | `u8` | Message type |
| `flags` | 1 | `u8` | Flags |
| `length` | 2 | `u16le` | Length of `payload` |
| `receiver_index` | 4 | `u32le` | The receiver's session index |
| `payload` | 8 | `bytes[length]` | Message body |

This message is an example and is not part of FIPS. If a drawing and its table disagree, the table is
right.

For a reserved field, the FRC says what to send and what to do on receiving something else.

## 5. Procedures

Where an FRC gives a procedure, the result is what counts. An implementation can get there any way it
likes, as long as the outcome is the same for every input.

## 6. Test vectors

Test vectors in an FRC cover the bytes. Each gives the contents of a message, or the inputs to a
calculation, and the exact bytes that must result. If a test vector and the text disagree, the text is
right.

Behavior is checked by a separate test program (FRC-0001, Section 1).

## 7. References in the text

"FRC-1201, Section 5" is that section of another FRC. "Section 5" alone is in the same document.
Documents outside the series have a label in brackets, such as [RFC8174], and are listed at the end.

## 8. Security considerations

This document defines no protocol. Misreading a byte order or a requirement can still produce an
insecure implementation, which is why Sections 1 and 3 leave no defaults to guess.

## 9. References

- FRC-0001, "The FRC Process".
- [RFC2119] "Key words for use in RFCs to Indicate Requirement Levels", BCP 14.
- [RFC8174] "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14.
