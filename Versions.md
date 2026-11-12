# Supported Versions

> Current release branches, compatibility guarantees, and end-of-life history.

## Current releases

Xpra usually supports two released versions alongside one development branch.

| Version | Status | Planned EOL |
| --- | --- | --- |
| [v5.1.x](https://github.com/Xpra-org/xpra/tree/v5.1.x) | LTS+1 | Q1 2027 |
| [v6.5.x](https://github.com/Xpra-org/xpra/tree/v6.5.x) | Current | Q4 2026 |
| [v7.x](https://github.com/Xpra-org/xpra/tree/master) | new LTS - release planned Q4 2026 | ~ 2030 |
| [master](https://github.com/Xpra-org/xpra/tree/master) | Development; planned as v8.0 | To be confirmed |

New major versions are generally released at least once a year when ready, with
minor updates published as needed. Historical project statistics are available
from [Open Hub](https://www.openhub.net/p/xpra).

## Compatibility

> [!WARNING]
> Versions older than 5.0 are no longer supported. Some
> [platforms](./Platforms) have additional restrictions.

The [HTML5 client](https://github.com/Xpra-org/xpra-html5) works with all
currently supported versions, although some features may require a newer server.

Clients and servers can use different versions when both are reasonably current:

- Xpra 5.x is compatible with versions back to v3.1, except Python 2 builds of
  v3.1.x.
- Xpra 6.x and 7.x are not compatible with versions older than 5.1.x.
- Xpra 7.x is compatible with all current versions (from 5.1.x to the latest beta builds)
- Xpra 8.x is only compatible with 7.x onwards

If a distribution ships an obsolete or end-of-life version, use the
[official Xpra packages](https://xpra-org.github.io/xpra/Download/). See
[Distribution Packages](./Distribution-Packages) for the risks of outdated
downstream builds.

## Binaries

- [Tagged release binaries](https://xpra.org/dists/)
- [Beta builds](https://xpra.org/beta/)
- [Installation and repository instructions](https://xpra-org.github.io/xpra/Download/)

## Lifecycle

<img width="900" height="809" alt="xpra-versions" src="https://github.com/user-attachments/assets/6b161d4f-1d10-436f-8778-e49a85ab47b6" />

Note that 3.0.x and 3.1.x, 5.0.x and 5.1.x are effectively the same overlapping branch.

## End-of-life releases

<details>
<summary>Show unsupported versions</summary>

| Version | EOL date |
| --- | --- |
| v0.14.x LTS | 2017-01 |
| v0.15.x | 2016-02 |
| v0.16.x | 2016-03 |
| v0.17.x | 2016-10 |
| v1.0.x LTS | 2020 |
| v2.0.x | 2017-07 |
| v2.1.x | 2017-12 |
| v2.2.x | 2018-05 |
| v2.3.x | 2018-10 |
| v2.4.x | 2019-03 |
| v2.5.x | 2019-09 |
| v3.0.x LTS | 2021-10 |
| v3.1.x LTS | 2023-08 |
| v4.0.x | 2021-02 |
| v4.1.x | 2021-05 |
| v4.2.x | 2021-12 |
| v4.3.x | 2022-10 |
| v4.4.x | 2023-08 |
| v5.0.x LTS | 2025-04 |
| v6.0.x | 2024-07 |
| v6.1.x | 2024-10 |
| v6.2.x | 2025-04 |
| v6.3.x | 2025-12 |
| v6.4.x | 2026-06 |

</details>

---

[← Wiki home](./Home) · [Supported platforms](./Platforms) · [Download Xpra](https://xpra-org.github.io/xpra/Download/)
