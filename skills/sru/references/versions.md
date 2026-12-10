# Versions and upgrades

Read this when choosing a target version, reading a service or client written for SRU 1.2, upgrading to SRU 2.0, or checking CQL conformance. Sources: OASIS `searchRetrieve` Version 1.0 (30 January 2013), listed in [Sources](../SKILL.md#sources).

## Version lines

| Id        | Line    | Status  | Revision                                               | Posture | Summary                                                               |
| --------- | ------- | ------- | ------------------------------------------------------ | ------- | --------------------------------------------------------------------- |
| `sru-2.0` | SRU 2.0 | current | OASIS Standard searchRetrieve v1.0 Part 3 (2013-01-30) |         | Default SRU binding: adds facets, sorting, `httpAccept`, `queryType`. |
| `sru-1.2` | SRU 1.2 | legacy  | OASIS Standard searchRetrieve v1.0 Part 2 (2013-01-30) |         | Earlier binding compatible with LOC SRU 1.2; upgrade to SRU 2.0.      |
| `cql-1.0` | CQL 1.0 | current | OASIS Standard searchRetrieve v1.0 Part 5 (2013-01-30) |         | Contextual Query Language with Levels 0, 1, and 2 conformance.        |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `sru-2.0` with `cql-1.0` for all new SRU servers and clients.
- Treat `sru-1.2` implementations as legacy inputs to read or upgrade from; do not author new SRU 1.2 endpoints.
- Both `sru-2.0` and `sru-1.2` use CQL (`cql-1.0`) as their default query model (Part 0 § 3.3.1, § 3.3.2).

## What changed

### SRU 2.0 (Part 3)

- **Removed `operation` and `version` parameters and `<version>` response element** (Part 3 Appendix F.1). SRU 2.0 assumes distinct endpoints per version and distinguishes `searchRetrieve` from `scan` heuristically (`query` or `queryType` vs `scanClause`).
- **Renamed `recordPacking` to `recordXMLEscaping`** (Part 3 § 3.1, § 13.1, Appendix F.3). Both the request parameter and `<recordXMLEscaping>` response subelement replace SRU 1.2's `recordPacking` (`xml` or `string`), while a new `recordPacking` parameter is introduced with different semantics.
- **Replaced `<resultSetIdleTime>` with `<resultSetTTL>`** (Part 3 § 4.1, § 7.5, Appendix F.2). Response element now matches the `resultSetTTL` request parameter.
- **Added new request parameters** (Part 3 § 3.1): `queryType` (defaults to `cql`), `sortKeys`, facet parameters (`facetLimit`, `facetStart`, `facetSort`, `facetCount`), `renderedBy`, `httpAccept`, `responseType`, and the new `recordPacking`.
- **Added new response elements** (Part 3 § 4.1): `<resultSetTTL>`, `<resultCountPrecision>`, `<facetedResults>`, and `<searchResultAnalysis>`.
- **Content negotiation and media types** (Part 3 § 13.4, § 13.5): formalizes `application/sru+xml` as the default response media type, supports `httpAccept` and HTTP `Accept` headers with HTTP `406` on mismatch, and recommends `Content-Location`.

## Upgrading

### `sru-1.2` to `sru-2.0`

1. **Expose SRU 2.0 on its own endpoint** (Part 3 Appendix F.1.1.2). Remove `version` and `operation` from client requests; SRU 2.0 clients SHOULD send neither parameter (Appendix F.1.2). On servers, if a legacy client sends `operation=searchRetrieve`, it may be ignored; if an unsupported `version` parameter is received, reject with a fatal diagnostic.
2. **Rename XML escaping parameter and response element** (Part 3 § 13.1, Appendix F.3). Change request parameter `recordPacking` (`xml` | `string`) to `recordXMLEscaping`, and update response parsing/emission from `<recordPacking>` to `<recordXMLEscaping>`.
3. **Replace `<resultSetIdleTime>` with `<resultSetTTL>`** (Part 3 Appendix F.2). Stop emitting `<resultSetIdleTime>` in SRU 2.0 responses and emit/parse `<resultSetTTL>` instead.
4. **Update XML namespaces** (Part 0 § 1.3). Use the OASIS `search-ws` namespaces (`http://docs.oasis-open.org/ns/search-ws/sruResponse`, `http://docs.oasis-open.org/ns/search-ws/sruRequest`, `http://docs.oasis-open.org/ns/search-ws/diagnostic`, `http://docs.oasis-open.org/ns/search-ws/facetedResults`, `http://docs.oasis-open.org/ns/search-ws/searchResultAnalysis`, `http://docs.oasis-open.org/ns/search-ws/xcql`).
5. **Add media type negotiation** (Part 3 § 13.4, § 13.5). Default responses to `application/sru+xml`, honor `httpAccept` and HTTP `Accept`, return HTTP `406` on unsupported media types, and return `Content-Location` when negotiating.
6. **Verify conformance** (Part 3 § 15). Confirm Explain is served at the base URL, CQL Level 0+ is supported, and diagnostic handling matches Part 3 § 11.

## Preview

No preview line is listed. OASIS `searchRetrieve` Version 1.0 (30 January 2013) is the latest published OASIS Standard for SRU 2.0 and CQL 1.0.
