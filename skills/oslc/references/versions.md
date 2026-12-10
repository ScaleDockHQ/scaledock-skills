# Versions and upgrades

Read this when choosing a target OSLC specification family and version, maintaining OSLC 2.0 interoperability, or checking pinned OASIS Standard revisions. Sources are listed in [Sources](../SKILL.md#sources), checked on 2026-12-10.

## Version lines

| Id                  | Line                       | Status  | Revision                                            | Posture | Publisher                                            |
| ------------------- | -------------------------- | ------- | --------------------------------------------------- | ------- | ---------------------------------------------------- |
| `oslc-core-3.0`     | OSLC Core 3.0              | current | OASIS Standard (2021-08-26)                         |         | OASIS Standard, 26 August 2021                       |
| `oslc-cm-3.0`       | OSLC Change Management 3.0 | current | OASIS Standard with Approved Errata 01 (2023-07-06) |         | OASIS Standard with Approved Errata 01, 06 July 2023 |
| `oslc-promcode-1.0` | OSLC PROMCODE 1.0          | current | OASIS Standard (2022-03-11)                         |         | OASIS Standard, 11 March 2022                        |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `oslc-core-3.0` as the base specification for all new OSLC servers and clients.
- Add `oslc-cm-3.0` when implementing Change Management (`http://open-services.net/ns/cm#`) services or clients.
- Add `oslc-promcode-1.0` when implementing PROMCODE (`http://open-services.net/ns/promcode`) project management services or clients.
- Drop to OSLC 2.0 compatibility behaviors (such as `OSLC-Core-Version: 2.0`, XML/JSON representations guidance, or `ServiceProviderCatalog`/`ServiceProvider` resources) only when a named legacy consumer requires them.

## What changed

### OSLC Core 3.0 (`oslc-core-3.0`)

- Publisher status on 2026-12-10: OASIS Standard (26 August 2021), published under the OASIS OSLC Open Project.
- Pinned texts:
  - Part 1 Overview: https://docs.oasis-open-projects.org/oslc-op/core/v3.0/os/oslc-core.html
  - Part 2 Discovery: https://docs.oasis-open-projects.org/oslc-op/core/v3.0/os/discovery.html
  - Part 6 Resource Shape: https://docs.oasis-open-projects.org/oslc-op/core/v3.0/os/resource-shape.html
- Builds directly on W3C Linked Data Platform (LDP 1.0), recommends Turtle (`text/turtle`) and JSON-LD (`application/ld+json`), standardizes `/.well-known/oslc/` discovery, and establishes that machine-readable content takes precedence over specification prose (Part 1 § 4.2.2 `[CORE-54]`, reversing OSLC 2.0 precedence).

### OSLC Change Management 3.0 (`oslc-cm-3.0`)

- Publisher status on 2026-12-10: OASIS Standard with Approved Errata 01 (06 July 2023).
- Pinned text: https://docs.oasis-open-projects.org/oslc-op/cm/v3.0/errata01/os/change-mgt-spec.html
- Builds on OSLC Core 3.0; mandates Turtle and JSON-LD representations, `oslc.properties`/`oslc.prefix` subset operations, Discovery, Creation Factories and Delegated UIs.

### OSLC PROMCODE 1.0 (`oslc-promcode-1.0`)

- Publisher status on 2026-12-10: OASIS Standard (11 March 2022).
- Pinned text: https://docs.oasis-open.org/oslc-promcode/promcode/v1.0/os/promcode-spec.html
- Builds on OSLC Core 3.0 for acquirer-supplier software project management data exchange; mandates Turtle and JSON-LD representations and the PROMCODE vocabulary (excluding abstract classes `ManagedItem` and `ManagedItemCollection`).

## Upgrading

### OSLC Core 2.0 to OSLC Core 3.0

1. Update the `OSLC-Core-Version` response header on RDF responses to `3.0` (Core Part 1 § 4.2.2 `[CORE-44]`), while still rejecting major versions below `2` with `400 Bad Request` (`[CORE-46]` `[CORE-47]`).
2. Add Turtle (`text/turtle`) and JSON-LD (`application/ld+json`) content negotiation alongside any legacy RDF/XML or OSLC 2.0 XML/JSON representations (Core Part 1 § 4.1.3 `[CORE-6]` `[CORE-7]`).
3. Expose LDP Containers (`Link: <http://www.w3.org/ns/ldp#Container>; rel="type"`, `Accept-Post`) and `/.well-known/oslc/sp-catalog` for discovery while retaining `ServiceProviderCatalog` / `ServiceProvider` resources if OSLC 2.0 clients still rely on them (Core Part 2 § 4.2–4.4).
4. Validate shapes and vocabulary against the machine-readable OASIS artifacts, which take precedence over specification prose in Core 3.0 (Core Part 1 § 4.2.2 `[CORE-54]`).

## Preview

No preview line is tracked. All three families are pinned to their current OASIS Standard publications.
