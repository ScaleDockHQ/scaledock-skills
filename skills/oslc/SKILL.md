---
name: oslc
description: >-
  OSLC 3.0: linked lifecycle APIs over HTTP, LDP and RDF. Covers OSLC Core 3.0
  (Overview, Discovery, Resource Shape), OSLC Change Management 3.0 and OSLC
  PROMCODE 1.0. Use when building, consuming or reviewing OSLC servers, clients,
  LDP discovery endpoints, Resource Shapes, Change Requests or PROMCODE project
  management services. Triggers: OSLC, Open Services for Lifecycle
  Collaboration, OSLC-Core-Version, ResourceShape, ServiceProviderCatalog,
  OSLC CM, PROMCODE.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# OSLC

OASIS Open Services for Lifecycle Collaboration (OSLC) defines HTTP, Linked Data Platform (LDP) and RDF patterns for integrating software and systems lifecycle tools across domains. This skill covers **OSLC Core 3.0** (Overview, Discovery and Resource Shape), **OSLC Change Management 3.0** and **OSLC PROMCODE 1.0**.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the specification part, section number and conformance clause ID it cites. When a rule and the pinned source disagree, the source wins; when a source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: server (provider) or client (consumer).
- Target family and version: OSLC Core 3.0 (default base), plus OSLC Change Management 3.0 or OSLC PROMCODE 1.0 when implementing a domain service. See [`references/versions.md`](references/versions.md).
- Revision: the pinned OASIS Standard revisions in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill, re-read every URL in [Sources](#sources) and check the OASIS OSLC Open Project index for a newer revision or version line.

## Invariants

1. **HTTP + RDF foundation** (Core Part 1 § 4.1.3 `[CORE-6]`, § 4.1.5 `[CORE-14]` `[CORE-15]`). OSLC servers MUST comply with HTTP/1.1, MUST at least support HTTP `GET` returning an RDF serialization format, and SHOULD support Turtle (`text/turtle`) and JSON-LD (`application/ld+json`) via content negotiation (`[CORE-7]`).
2. **`OSLC-Core-Version` header** (Core Part 1 § 4.2.2 `[CORE-43]` `[CORE-44]` `[CORE-46]`). When returning an RDF response, an OSLC server MUST return `OSLC-Core-Version` set to the Core version the representation complies with (e.g., `OSLC-Core-Version: 3.0`); the major version MUST be `>= 2`.
3. **Optimistic concurrency and unknown properties** (Core Part 1 § 4.1.5 `[CORE-18]` `[CORE-20]` `[CORE-21]`). Servers MUST return `412 Precondition Failed` when `If-Match` does not match, SHOULD preserve unknown properties (or return `4xx` if not persisted), and clients MUST preserve unknown properties across non-`PATCH` updates.
4. **Resource Paging** (Core Part 1 § 4.1.10.3 `[CORE-27]` `[CORE-28]`, § 4.1.10.4 `[CORE-32]` `[CORE-36]`, § 4.1.10.5 `[CORE-40]`). Paged responses MUST include `oslc:ResponseInfo` with subject equal to the request (or redirected) URI, MUST NOT split a property value across pages, and server-initiated paging redirects MUST use HTTP `302` to a URL containing `oslc.paging` and/or `oslc.pageSize`.
5. **Well-known discovery discipline** (Core Part 2 § 4.2 `[DIS-3]` `[DIS-4]` `[DIS-7]`, § 5.7 `[DIS-24]`). Servers SHOULD expose a Service Provider Catalog at `/.well-known/oslc/sp-catalog`, SHALL NOT serve vendor-specific documents under `/.well-known/oslc/`, and Service Providers MUST provide a `PrefixDefinition` for every supported prefix.
6. **LDP creation and constraint discovery** (Core Part 2 § 4.3 `[DIS-9]` `[DIS-10]` `[DIS-11]`, § 4.4 `[DIS-14]`). Creation Factory LDPC responses advertise `Accept-Post`, `Link: <http://www.w3.org/ns/ldp#Container>; rel="type"`, and SHOULD include `Link` headers with `rel="http://open-services.net/core#resourceType"` and `rel="http://open-services.net/core#constrainedBy"`.
7. **Resource Shape constraints** (Core Part 6 § 4.2 `[RS-2]`–`[RS-5]`, § 6 `[RS-10]` `[RS-19]` `[RS-20]` `[RS-22]`). Each `oslc:property` object MUST be an `oslc:Property` contained in the shape document; `oslc:range` MUST NOT be used on datatype properties; `oslc:representation` MUST be `oslc:Either`, `oslc:Inline` or `oslc:Reference`; `oslc:valueType` for object properties MUST be `oslc:AnyResource`, `oslc:LocalResource` or `oslc:Resource`; unchanged read-only triples in `PUT` MUST NOT fail `oslc:readOnly`.
8. **Machine-readable precedence** (Core Part 1 § 4.2.2 `[CORE-54]`). In OSLC Core 3.0, machine-readable vocabulary and shape artifacts SHALL take precedence over specification prose if a discrepancy is found.
9. **Change Management domain conformance** (CM Part 1 § 2.1 `[CM-1]` `[CM-2]`, § 2.4 `[CM-21]` `[CM-24]`, § 2.8.1–2.8.2 `[CM-29]` `[CM-32]`, § 2.12.1–2.12.4 `[CM-36]` `[CM-40]` `[CM-42]` `[CM-46]`). CM servers MUST comply with OSLC Core 3.0, MUST provide and accept Turtle and JSON-LD, MUST support `oslc.properties`/`oslc.prefix` (returning `409 Conflict` for invalid properties on partial update), MUST declare `oslc:domain` = `http://open-services.net/ns/cm#`, and MUST support Discovery, Creation Factories and Delegated UIs.
10. **PROMCODE domain conformance** (PROMCODE Part 1 § 5.1 `[promcode-1]` `[promcode-2]`, § 5.3 `[promcode-22]` `[promcode-25]`, § 5.7.2 `[promcode-31]`, § 5.8.2 `[promcode-35]`, § 5.9.1 `[promcode-38]` `[promcode-42]`). PROMCODE servers and clients MUST comply with OSLC Core 3.0; servers MUST implement the PROMCODE vocabulary (excluding abstract classes `ManagedItem` and `ManagedItemCollection`), MUST provide and accept Turtle and JSON-LD, MUST support HTTP `GET` and OSLC Discovery, and MUST set `oslc:domain` = `http://open-services.net/ns/promcode` when serving Core v2-compatible `oslc:Service` or `oslc:ServiceProviderCatalog` resources.

## Workflow

1. **Pick the target family and version.** Default to OSLC Core 3.0 plus the applicable domain specification (OSLC Change Management 3.0 or OSLC PROMCODE 1.0).
   -> [`references/versions.md`](references/versions.md)
   ✓ The target family and pinned OASIS Standard revision are recorded.
2. **Design or verify Core HTTP, discovery and shape behavior.** Apply the Core Part 1, Part 2 and Part 6 requirements that match the role (server or client).
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Media types, `OSLC-Core-Version`, `If-Match`, unknown-property preservation, discovery endpoints/headers and Resource Shape definitions satisfy the cited clauses.
3. **Apply domain requirements** (when implementing CM or PROMCODE). Walk the CM 3.0 or PROMCODE 1.0 section of [`references/requirements.md`](references/requirements.md).
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Mandatory representations, `oslc:domain` URI, partial property rules, Creation Factories, Query Capabilities and Delegated UIs match the domain specification.
4. **Upgrade from OSLC 2.0** (only when asked). Follow the Core 2.0 compatibility and migration notes in [`references/versions.md`](references/versions.md).
   -> [`references/versions.md`](references/versions.md)
   ✓ The upgraded service emits `OSLC-Core-Version: 3.0`, supports Turtle and JSON-LD, and uses LDP-based discovery.

## Verify before done

- [ ] Every RDF response from an OSLC server sets `OSLC-Core-Version: 3.0` (or the negotiated Core version `>= 2`).
- [ ] Turtle (`text/turtle`) and JSON-LD (`application/ld+json`) representations are produced and accepted (mandatory for CM 3.0 and PROMCODE 1.0; recommended for Core 3.0).
- [ ] Discovery exposes no vendor-specific paths under `/.well-known/oslc/`, and `oslc:domain` uses the exact domain URI (`http://open-services.net/ns/cm#` or `http://open-services.net/ns/promcode`).
- [ ] Resource Shapes use valid `oslc:occurs`, `oslc:representation`, `oslc:valueType` and omit `oslc:range` on datatype properties.
- [ ] Every applicable requirement in [`references/requirements.md`](references/requirements.md) is satisfied or documented as out of scope for the role.

## Reference index

- **`references/versions.md`**: version lines (`oslc-core-3.0`, `oslc-cm-3.0`, `oslc-promcode-1.0`), statuses, revisions and Core 2.0 upgrade notes. Load for steps 1 and 4.
- **`references/requirements.md`**: normative requirements extracted with section numbers and clause IDs from all five pinned OASIS OSLC specifications. Load for steps 2 and 3.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>` (for example `http-semantics`, `well-known-uris`, `oauth-2-1` or `oidc`).

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [OSLC Core Version 3.0. Part 1: Overview](https://docs.oasis-open-projects.org/oslc-op/core/v3.0/os/oslc-core.html): OASIS Standard, 26 August 2021, checked 2026-12-10.
- [OSLC Core Version 3.0. Part 2: Discovery](https://docs.oasis-open-projects.org/oslc-op/core/v3.0/os/discovery.html): OASIS Standard, 26 August 2021, checked 2026-12-10.
- [OSLC Core Version 3.0. Part 6: Resource Shape](https://docs.oasis-open-projects.org/oslc-op/core/v3.0/os/resource-shape.html): OASIS Standard, 26 August 2021, checked 2026-12-10.
- [OSLC Change Management Version 3.0. Part 1: Specification](https://docs.oasis-open-projects.org/oslc-op/cm/v3.0/errata01/os/change-mgt-spec.html): OASIS Standard with Approved Errata 01, 06 July 2023, checked 2026-12-10.
- [OSLC PROMCODE Version 1.0. Part 1: Specification](https://docs.oasis-open.org/oslc-promcode/promcode/v1.0/os/promcode-spec.html): OASIS Standard, 11 March 2022, checked 2026-12-10.
