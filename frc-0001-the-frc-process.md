---
FRC: "0001"
Title: The FRC Process
Category: Best Current Practice
Status: Draft
Editor: Johnathan Corgan
---

## Abstract

FIPS Requests for Comments (FRCs) are the specification of FIPS. This document says what they are,
how one is written and published, and what happens when one turns out to be wrong. It follows the
IETF's RFC process [RFC2026] [RFC6410], cut down to fit a small project with one editor.

## 1. What an FRC is

An FRC says what some part of FIPS is, how it behaves and what is required of an implementation, well
enough that a person can build it without reading the code of the reference implementation. FRCs are
free to read and copy, and nobody needs permission to implement them.

A standard specifies two things, and both are required:

- **Wire format**: exactly what the messages between nodes look like.
- **Behavior**: what a node has to do that others can see, such as what it answers, forwards, accepts or
  refuses, and when.

A node that gets every byte right and responds wrongly does not conform. How a node works inside is its
own business.

Test vectors in an FRC cover the wire format. Behavior is checked by a conformance test program, which
is not an FRC, so that it can grow and be corrected after an FRC is frozen. If the two disagree, the FRC
is right. The [index](README.md) links to the program once there is one.

FRCs are for everyone who builds on FIPS. The FIPS project maintains the reference implementation, which
follows the FRCs like any other.

## 2. Stages

**Draft.** Every document starts as a draft. A draft is public work in progress: it can change in any
way, or be dropped, and nobody should rely on it.

**Published.** When a draft is finished, the editor publishes it as an FRC in one of these categories:

| Category | What it is |
| -------- | ---------- |
| Proposed Standard | A part of the protocol, in wire format and behavior: implementations that follow it work together |
| Standard | A Proposed Standard that has proved itself, with at least two independent implementations working together and in wide use |
| Informational | Useful to know, with nothing an implementation has to do |
| Experimental | Something to try out, not part of the standard protocol |
| Best Current Practice | How the project does something, such as this document |

A document is published only after the documents it depends on, or together with them.

**Obsolete or Historic.** An FRC is obsolete when a newer one replaces it, and historic when what it
describes is no longer used. Both stay available.

The [index](README.md) shows the current status of every FRC and links to its errata. When a status
changes, the index changes and the FRC does not.

## 3. Published means frozen

The text of a published FRC never changes. A copy made today will match the original in ten years.

- **Mistakes** are listed as errata, with the correct reading. Check the index for them before you
  implement an FRC.
- **Changes** need a new FRC with a new number, which replaces the old one as a whole. A reader never
  has to piece the rules together from several documents.

## 4. When an FRC and the reference implementation disagree

The published FRC is right, and the reference implementation has a bug.

There is one exception. If following the FRC would stop a node from working with releases of the
reference implementation that were already out when it was published, then the FRC is wrong. An erratum
warns readers, and a new FRC corrects it.

While a document is a draft, neither side is right by default. The editor decides which one to change.

## 5. Numbers

An FRC gets its number when it is published. A draft may have a number held for it. A number is
written with four digits, as in FRC-0001, and is never used for a second document.

| Range | Contents |
| ----- | -------- |
| 0001 to 0999 | Documents that belong to no version of FIPS |
| 1000 to 1999 | FIPS version 1 |
| 2000 to 2999 | FIPS version 2 |

The first number of a version's range, such as FRC-1000, lists the documents that make up that version
and what a node must implement. When an FRC is replaced, its replacement takes its place in that list and
wherever else the old one is cited. A new version of FIPS does not make the older version's FRCs obsolete.

## 6. Assigned values

Message types, port numbers and similar values are kept on the [registry page](registries.md), because
the list keeps growing and an FRC does not. The FRC that introduces a set of values gives the first ones
and says how more are added. After that, the registry page is the current list.

The assignments on that page, and its rules for using them, are part of the standards. A conforming
implementation uses the assigned value for each function it implements, and for nothing else.

## 7. Taking part

Anyone can propose a new FRC, comment on a draft or report a mistake. The FRC repository's
[contributing guide](CONTRIBUTING.md) says how.

The editor decides what is accepted, when a draft is published and with which status, and what goes on
the registry page. The [index](README.md) names the editor.

## 8. License

The text of an FRC is under the Creative Commons Attribution 4.0 license, and code and test vectors in
it are under the MIT License. The repository's [LICENSE](LICENSE) file has the details.

## 9. Security considerations

This document defines no protocol. Freezing published text protects implementers: a security
requirement cannot be weakened without a new document that people can see.

## 10. References

- FRC-0002, "How to Read an FRC".
- [RFC2026] "The Internet Standards Process, Revision 3", BCP 9.
- [RFC6410] "Reducing the Standards Track to Two Maturity Levels", BCP 9.
