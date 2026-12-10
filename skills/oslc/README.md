# oslc

An agent skill for the OASIS Open Services for Lifecycle Collaboration (OSLC) specifications: Core 3.0, Change Management 3.0 and PROMCODE 1.0.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill oslc
```

Then ask your agent to design, implement or review an OSLC server, client, LDP discovery endpoint, Resource Shape, Change Management service or PROMCODE service.

## What it covers

- OSLC Core 3.0 HTTP/RDF resource operations, `OSLC-Core-Version` versioning, optimistic concurrency, unknown-property preservation and resource paging
- OSLC Core 3.0 Discovery (`/.well-known/oslc/`, LDPC creation factories, `Accept-Post`, `Link` headers, Service Provider Catalogs and Prefix Definitions)
- OSLC Core 3.0 Resource Shapes (`oslc:ResourceShape`, `oslc:Property`, `oslc:occurs`, `oslc:representation`, `oslc:valueType`, `oslc:readOnly`)
- OSLC Change Management 3.0 domain compliance, representations, partial property updates, state predicates and Delegated UIs
- OSLC PROMCODE 1.0 project management data exchange compliance, vocabulary and discovery

## Versions

| Line                       | Status  |
| -------------------------- | ------- |
| OSLC Core 3.0              | current |
| OSLC Change Management 3.0 | current |
| OSLC PROMCODE 1.0          | current |

`references/versions.md` says which line to use and how to handle OSLC 2.0 compatibility.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [OSLC Core Version 3.0. Part 1: Overview](https://docs.oasis-open-projects.org/oslc-op/core/v3.0/os/oslc-core.html): OASIS Standard, 26 August 2021.
- [OSLC Core Version 3.0. Part 2: Discovery](https://docs.oasis-open-projects.org/oslc-op/core/v3.0/os/discovery.html): OASIS Standard, 26 August 2021.
- [OSLC Core Version 3.0. Part 6: Resource Shape](https://docs.oasis-open-projects.org/oslc-op/core/v3.0/os/resource-shape.html): OASIS Standard, 26 August 2021.
- [OSLC Change Management Version 3.0. Part 1: Specification](https://docs.oasis-open-projects.org/oslc-op/cm/v3.0/errata01/os/change-mgt-spec.html): OASIS Standard with Approved Errata 01, 06 July 2023.
- [OSLC PROMCODE Version 1.0. Part 1: Specification](https://docs.oasis-open.org/oslc-promcode/promcode/v1.0/os/promcode-spec.html): OASIS Standard, 11 March 2022.

## License

MIT
