# FIPS Requests for Comments

The FRC series is the specification of FIPS, the Free Internetworking Peering System: what its messages
look like and how a node has to behave.

The series works like the IETF's RFCs: a document is a draft until it is published, and once published
its text does not change. [FRC-0001](frc-0001-the-frc-process.md) describes the process, and
[FRC-0002](frc-0002-how-to-read-an-frc.md) the notation. Assigned values, such as message types, are on
the [registry page](registries.md).

**Nothing is published yet.** Every document here is a draft, and now is the time to comment, before the
text is frozen. [How to take part](CONTRIBUTING.md) is one page.

**Start with [FRC-1000](frc-1000-fips-version-1.md)**. It describes FIPS version 1, the version that nodes
run today: how it works, which documents specify it, and what a node has to implement. One document that it
names, FRC-1801, is still to come.

The reference implementation is [jmcorgan/fips](https://github.com/jmcorgan/fips).

## Index

| FRC | Title | Category | Status |
| --- | ----- | -------- | ------ |
| [0001](frc-0001-the-frc-process.md) | The FRC Process | Best Current Practice | Draft |
| [0002](frc-0002-how-to-read-an-frc.md) | How to Read an FRC | Best Current Practice | Draft |
| [1000](frc-1000-fips-version-1.md) | FIPS Version 1 | Proposed Standard | Draft |
| [1101](frc-1101-identity-and-addressing-version-1.md) | Identity and Addressing Version 1 | Proposed Standard | Draft |
| [1201](frc-1201-fips-mesh-protocol-version-1.md) | FIPS Mesh Protocol Version 1 | Proposed Standard | Draft |
| [1202](frc-1202-metrics-measurement-protocol-version-1.md) | Metrics Measurement Protocol Version 1 | Proposed Standard | Draft |
| [1203](frc-1203-fips-multipath-version-1.md) | FIPS Multipath Version 1 | Proposed Standard | Draft |
| [1301](frc-1301-transports-version-1.md) | Transports Version 1 | Proposed Standard | Draft |
| [1401](frc-1401-spanning-tree-protocol-version-1.md) | Spanning Tree Protocol Version 1 | Proposed Standard | Draft |
| [1402](frc-1402-bloom-filter-reachability-version-1.md) | Bloom Filter Reachability Version 1 | Proposed Standard | Draft |
| [1403](frc-1403-mesh-lookup-version-1.md) | Mesh Lookup Version 1 | Proposed Standard | Draft |
| [1404](frc-1404-mesh-forwarding-version-1.md) | Mesh Forwarding Version 1 | Proposed Standard | Draft |
| [1501](frc-1501-fips-session-protocol-version-1.md) | FIPS Session Protocol Version 1 | Proposed Standard | Draft |
| [1601](frc-1601-nostr-rendezvous-version-1.md) | Nostr Rendezvous Version 1 | Proposed Standard | Draft |
| [1701](frc-1701-ipv6-over-fips-version-1.md) | IPv6 over FIPS Version 1 | Proposed Standard | Draft |
| [1702](frc-1702-ipv6-host-integration-version-1.md) | IPv6 Host Integration Version 1 | Informational | Draft |
| [1703](frc-1703-fips-names-version-1.md) | `.fips` Names Version 1 | Informational | Draft |
| [1704](frc-1704-gateway-version-1.md) | Gateway Version 1 | Informational | Draft |

No errata yet.

## License

FRC text is licensed under [CC BY 4.0](LICENSES/CC-BY-4.0.txt), and code components inside an FRC,
such as sample code, schemas and test vectors, under the [MIT License](LICENSES/MIT.txt).
[LICENSE](LICENSE) defines which is which.

## Editor

Johnathan Corgan edits the series and decides what is published.
