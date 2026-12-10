---
name: sru
description: >-
  OASIS SRU 2.0 and CQL 1.0: build and query Search/Retrieve via URL services with Contextual Query Language. Covers SRU 2.0 (current), CQL 1.0 (current) and SRU 1.2 (legacy upgrade). Use when implementing or reviewing SRU searchRetrieve endpoints, CQL query parsers, faceted search, diagnostics, Explain records, or upgrading from SRU 1.2 to SRU 2.0. Triggers: SRU, SRU 2.0, SRU 1.2, searchRetrieve, CQL, Contextual Query Language, OASIS search-ws.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# OASIS searchRetrieve (SRU 2.0 and CQL 1.0)

OASIS Search Web Services (`searchRetrieve` Version 1.0, OASIS Standard, 30 January 2013) defines the Search/Retrieve via URL (SRU) protocol bindings and the Contextual Query Language (CQL). With this skill the agent implements, reviews, or upgrades SRU 2.0 servers, SRU 2.0 clients, and CQL 1.0 query producers or parsers.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: SRU server (`SRU/S`), SRU client (`SRU/C`), CQL server, or CQL client.
- Target version: SRU 2.0 (default) and CQL 1.0 (default). SRU 1.2 is legacy: read it and upgrade from it, never author it for new endpoints. See [`references/versions.md`](references/versions.md).
- CQL conformance level: Level 0 (minimum), Level 1, or Level 2 (Part 5 § 6.1–6.2).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS `search-ws` index for a newer revision or version line, and update the pins.

## Invariants

1. **Result set stability** (Part 3 § 2.8; Part 2 § 2.6). Once created, a result set is an ordered list of references to abstract records starting at ordinal 1; if a record becomes unavailable while the result set exists, this MUST NOT cause re-ordering, and the server SHOULD return a surrogate diagnostic in its place.
2. **Query parameter presence and default query type** (Part 3 § 3.1, § 6.1, § 6.2). `queryType` is optional and defaults to `cql`; `query` MUST occur if `queryType` is omitted (carrying a CQL query), and `queryType` MUST occur if `query` is omitted.
3. **Pagination bounds and completion** (Part 3 § 7.1, § 7.2, § 7.3). `startRecord` defaults to `1`; the server MUST NOT return more records than `maximumRecords`; `<numberOfRecords>` MUST be `0` if the query fails; `<nextRecordPosition>` MUST be omitted when no remaining records follow the last returned record.
4. **Record XML escaping and schema enforcement** (Part 3 § 13.1, § 13.3). `recordXMLEscaping` is `xml` (default) or `string`, and if the server cannot comply it MUST return a diagnostic. The server MUST supply records in the requested `recordSchema` only; if the schema is unknown or a record cannot be rendered in that schema, the server MUST return a diagnostic (SHOULD be non-surrogate such as `info:srw/diagnostic/1/66` for an unknown schema, or surrogate such as `info:srw/diagnostic/1/67` for an individual record).
5. **Media type negotiation and `application/sru+xml`** (Part 3 § 13.4, § 13.5, § 15.1.3, § 15.2.3). Both clients and servers must support `application/sru+xml` (the default response media type). Servers SHOULD support both `httpAccept` and the HTTP `Accept` header; if the requested media type is unsupported, the server MUST respond with HTTP `406` and SHOULD return `Content-Location` when content negotiation selects a media type.
6. **Facet opt-out** (Part 3 § 8.2). If the sole facet parameter in the request is `facetLimit=0`, the server MUST NOT supply any `<facetedResults>`.
7. **Extension parameter naming** (Part 3 § 12.1; Part 2 § 9.1). Extension request parameters must start with `x-`, MUST define a namespace, and MUST NEVER use the `x-infoNNN-XXX` form except by the proper authority for that `info` namespace.
8. **CQL clause structure, quoting, and precedence** (Part 5 § 3.2, § 3.4, § 3.5, § 3.7, § 3.11). A search clause must be either `index relation searchTerm` or `searchTerm` alone (if relation is omitted, index MUST also be omitted, defaulting to `cql.serverChoice` and `=`). A search term MUST be enclosed in double quotes if it contains `<`, `>`, `(`, `)`, `=`, `\`, `"`, or whitespace, with `\` escaping `"` and `\`. Boolean operators (`and`, `or`, `not`, `prox`) have equal precedence and evaluate left-to-right unless parenthesized; `not` is binary only.
9. **Baseline SRU 2.0 and CQL conformance** (Part 3 § 15.1–15.2; Part 5 § 6.1–6.2). Conforming SRU 2.0 clients and servers must support at least one lower-level protocol binding (HTTP GET/POST/SOAP, Appendix B), CQL at least Level 0, `application/sru+xml`, the diagnostic schema (`info:srw/diagnostic/1`), and Explain record retrieval (available at the server's base URL).
10. **No `operation` or `version` parameters in SRU 2.0** (Part 3 Appendix F.1). SRU 2.0 removes the `operation` and `version` request parameters and the `<version>` response element; an SRU 2.0 client SHOULD include neither `operation` nor `version`.

## Workflow

1. **Pick the version.** Use SRU 2.0 and CQL 1.0 unless a named consumer requires reading or migrating an SRU 1.2 endpoint. Do not author new SRU 1.2 endpoints.
   -> [`references/versions.md`](references/versions.md)
   ✓ The target version line (`sru-2.0`, `cql-1.0`) and CQL conformance level (0, 1, or 2) are recorded.
2. **Apply the pinned requirements.** Walk the normative requirements in [`references/requirements.md`](references/requirements.md) for the chosen role (SRU server/client, CQL server/client) and verify each section's rules on request parameters, response elements, result sets, diagnostics, serialization, and CQL syntax.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable requirement is implemented or recorded as out of scope for the role, with its section citation.
3. **Upgrade** (only when asked). When migrating from SRU 1.2 to SRU 2.0, follow the upgrade steps in [`references/versions.md`](references/versions.md) covering `operation`/`version` removal, `<resultSetTTL>`, `recordXMLEscaping` vs `recordPacking`, and `httpAccept`.
   -> [`references/versions.md`](references/versions.md)
   ✓ The upgraded server or client conforms to SRU 2.0 (Part 3 § 15) and no longer emits SRU 1.2-only elements such as `<version>` or `<resultSetIdleTime>`.

## Verify before done

- [ ] Every SRU 2.0 request omits `operation` and `version` and encodes UTF-8 query parameters per RFC 3986 (Part 3 Appendix B.1.2, Appendix F.1.2).
- [ ] Responses use `application/sru+xml` by default, return HTTP `406` for unsupported `Accept`/`httpAccept` media types, set `<numberOfRecords>0</numberOfRecords>` on failed queries, and omit `<nextRecordPosition>` when no records remain (Part 3 § 7.2, § 7.3, § 13.4).
- [ ] Unknown `recordSchema` returns a non-surrogate diagnostic and per-record rendering failures return a surrogate diagnostic (Part 3 § 13.3).
- [ ] CQL parser/generator enforces quoting rules, left-to-right equal-precedence boolean evaluation, and declared CQL conformance level (Part 5 § 3.4, § 3.7, § 6).
- [ ] Explain record is available at the base URL (Part 3 § 15.2.5).

## Reference index

- **`references/versions.md`**: SRU 2.0, SRU 1.2 (legacy), and CQL 1.0 version lines, what changed in SRU 2.0, and SRU 1.2-to-2.0 upgrade steps. Load for steps 1 and 3.
- **`references/requirements.md`**: normative requirements extracted from OASIS `searchRetrieve` v1.0 Parts 0, 2, 3, and 5 with section numbers. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`, for example `uri` or `http-semantics`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [OASIS searchRetrieve: Part 0. Overview Version 1.0](https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part0-overview/searchRetrieve-v1.0-os-part0-overview.html): OASIS Standard, 30 January 2013, checked 2026-12-10.
- [OASIS searchRetrieve: Part 2. searchRetrieve Operation: APD Binding for SRU 1.2 Version 1.0](https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part2-sru1.2/searchRetrieve-v1.0-os-part2-sru1.2.html): OASIS Standard, 30 January 2013, checked 2026-12-10.
- [OASIS searchRetrieve: Part 3. searchRetrieve Operation: APD Binding for SRU 2.0 Version 1.0](https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part3-sru2.0/searchRetrieve-v1.0-os-part3-sru2.0.html): OASIS Standard, 30 January 2013, checked 2026-12-10.
- [OASIS searchRetrieve: Part 5. CQL: The Contextual Query Language Version 1.0](https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part5-cql/searchRetrieve-v1.0-os-part5-cql.html): OASIS Standard, 30 January 2013, checked 2026-12-10.
