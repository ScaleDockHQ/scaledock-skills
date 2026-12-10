# Normative requirements from OASIS searchRetrieve v1.0

Requirements below come directly from the pinned OASIS Standard `searchRetrieve` Version 1.0 texts (30 January 2013), checked 2026-12-10. Section numbers cite each part.

## Part 0: Overview and Namespaces

Source: https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part0-overview/searchRetrieve-v1.0-os-part0-overview.html

- **§ 1.1 Terminology.** RFC 2119 key words (`MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`, `SHOULD`, `SHOULD NOT`, `RECOMMENDED`, `MAY`, `OPTIONAL`) apply across the specification suite.
- **§ 1.3 Declared XML namespaces.** Standard OASIS `search-ws` XML namespaces:
  - `http://docs.oasis-open.org/ns/search-ws/sruRequest`
  - `http://docs.oasis-open.org/ns/search-ws/sruResponse`
  - `http://docs.oasis-open.org/ns/search-ws/diagnostic`
  - `http://docs.oasis-open.org/ns/search-ws/facetedResults`
  - `http://docs.oasis-open.org/ns/search-ws/searchResultAnalysis`
  - `http://docs.oasis-open.org/ns/search-ws/scan`
  - `http://docs.oasis-open.org/ns/search-ws/soap`
  - `http://docs.oasis-open.org/ns/search-ws/xcql`
- **§ 3.3 SRU Operations.** SRU defines three operations: `SearchRetrieve` (Part 2 / Part 3), `Scan` (Part 6), and `Explain` (Part 7).

## Part 3: SRU 2.0 (`sru-2.0`, current)

Source: https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part3-sru2.0/searchRetrieve-v1.0-os-part3-sru2.0.html

### Model and Result Sets

- **§ 2.4 Protocol Model.** Interactions flow `CA <-> SRU/C <-> HTTP <-> SRU/S <-> SE`.
- **§ 2.8 Result Set Model.** Support for result sets is optional. When supported, a result set is an immutable, ordered list of references to abstract records addressed by 1-based ordinal position. Sorting or modifying creates a new result set. If an abstract record is deleted or becomes unavailable while a result set still exists, this MUST NOT cause re-ordering; if that position is requested, the server SHOULD supply a surrogate diagnostic in place of the record. Requests in SRU are by record (not by group).

### Request Parameters and Query Parameters

- **§ 3.1 Actual Request Parameters.** Non-repeatable optional parameters: `query`, `queryType`, `startRecord`, `maximumRecords`, `recordXMLEscaping`, `recordSchema`, `recordPacking`, `resultSetTTL`, `sortKeys`, `stylesheet`, `renderedBy`, `httpAccept`, `responseType`, individual facet parameters, and `x-*` extension parameters.
- **§ 6.1 Parameter `queryType`.** Optional; if omitted, the default value is `cql`. Must occur if `query` is omitted (§ 3.1).
- **§ 6.2 Parameter `query`.** Contains the query for reserved query types or when the query type specifies `query`; MUST occur if `queryType` is omitted (carrying a CQL query).

### Pagination and Result Set Elements

- **§ 7.1 `startRecord` and `maximumRecords`.** `startRecord` is a positive integer defaulting to `1`. `maximumRecords` is a non-negative integer; if omitted, the server chooses. The server may return fewer records than `maximumRecords`, but MUST NOT return more.
- **§ 7.2 `numberOfRecords`.** Reports the size of the result set in `<numberOfRecords>`. If the query fails, its value MUST be zero.
- **§ 7.3 `nextRecordPosition`.** When the last returned record is not the last record in the result set, `<nextRecordPosition>` holds the ordinal position of the next record. If there are no remaining records, this element MUST be omitted.

### Facets

- **§ 8.1.3 `facetSort` Parameter.** If the server cannot honor the requested facet sort, it MUST supply an appropriate diagnostic.
- **§ 8.2 `facetedResults`.** If the sole facet parameter in the request is `facetLimit=0`, the server MUST NOT supply any faceted results. Otherwise, if facet parameters are supplied, the server SHOULD attempt to supply `<facetedResults>` accordingly.

### Diagnostics and Extensions

- **§ 11.1 Diagnostic List.** Uses namespace `info:srw/diagnostic/1` (for example, `info:srw/diagnostic/1/10` for "Query syntax error"). Non-surrogate diagnostics are fatal and returned in top-level `<diagnostics>`; surrogate diagnostics are non-fatal and returned in place of an individual record.
- **§ 12.1 Extension Request Parameter.** Extension parameter names must begin with `x-` (lowercase `x` followed by hyphen). An extension definition MUST supply a namespace. Extension names of the form `x-infoNNN-XXX` MUST NEVER be assigned except by the proper authority for that `info` namespace.

### Record and Response Serialization

- **§ 13.1 `recordXMLEscaping`.** Applies when response records are transferred in XML. Values are `string` (escape `<`, `>`, `&`) or `xml` (default, embed XML directly). If the server cannot comply with the requested escaping, it MUST return a diagnostic.
- **§ 13.3 `recordSchema`.** Identifies the requested record schema by the short name listed in the server's Explain file. The server MUST supply records in the requested schema only. If the schema is unknown or a record cannot be rendered in that schema, the server MUST return a diagnostic:
  - Unknown schema: SHOULD return a non-surrogate (fatal) diagnostic, e.g. `info:srw/diagnostic/1/66` ("Unknown schema for retrieval").
  - Individual record unavailable in schema: SHOULD return a surrogate (non-fatal) diagnostic in place of the record, e.g. `info:srw/diagnostic/1/67` ("Record not available in this schema").
- **§ 13.4 `httpAccept`.** Indicates the preferred response Internet media type; default is `application/sru+xml`. Servers SHOULD support both `httpAccept` and the HTTP `Accept` header. If the server does not support the requested media type, it MUST respond with HTTP `406` and SHOULD return an HTML message with pointers to supported media types. When using content negotiation across multiple media types, the server SHOULD return a `Content-Location` header with the direct URL (including `httpAccept=...`).
- **§ 13.5 `responseType`.** Pairs with the media type (`httpAccept` or `Accept`) to identify the response schema (bound to a URI via Explain). On any mismatch or incompatibility between `responseType` and media type, the server SHOULD return HTTP `406` ("Not Acceptable").
- **§ 13.7.1 Client Rendering (`stylesheet` / `renderedBy`).** When `renderedBy=client`, the server returns the `stylesheet` URL in an `<?xml-stylesheet ...?>` processing instruction before the response XML; if the server cannot fulfill this request, it MUST supply a non-surrogate diagnostic.

### Conformance and Bindings

- **§ 15.1 Client Conformance.** A conforming SRU 2.0 client must implement the protocol model and at least one lower-level protocol binding (§ 15.1.1), send CQL queries at least at Level 0 (§ 15.1.2), support `application/sru+xml` (§ 15.1.3), support the diagnostic schema and present diagnostics to the client application (§ 15.1.4), and be able to retrieve the Explain record (§ 15.1.5).
- **§ 15.2 Server Conformance.** A conforming SRU 2.0 server must implement the protocol model and at least one lower-level protocol binding (§ 15.2.1), support CQL queries at least at Level 0 (§ 15.2.2), support `application/sru+xml` (§ 15.2.3), support the diagnostic schema (§ 15.2.4), and make the Explain record describing the server available at the base URL (§ 15.2.5).
- **Appendix B.1 HTTP GET Binding (Normative).** Requests are RFC 3986 HTTP URLs of the form `<base URL>?<searchpart>` with `&`-separated `key=value` pairs. For characters beyond `U+007F`, convert values to UTF-8 and percent-encode per RFC 3986 § 2.1 (B.1.2).
- **Appendix B.2 / B.3 HTTP POST and SOAP Bindings (Normative).** Defines `application/x-www-form-urlencoded` POST and SOAP message rules (Content-Type `text/xml` / `application/soap+xml`, inline messages with no multirefs, `stylesheet` request parameter MUST NOT be sent over SOAP).
- **Appendix F.1.2 Interoperation.** A client operating under SRU 2.0 SHOULD include neither `operation` nor `version` request parameters.

## Part 5: CQL 1.0 (`cql-1.0`, current)

Source: https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part5-cql/searchRetrieve-v1.0-os-part5-cql.html

### Syntax Rules

- **§ 3.1 Basic Structure.** A CQL query is either a single search clause or multiple search clauses connected by boolean operators, optionally followed by `sortBy` and a sort specification.
- **§ 3.2 Search Clause.** Must consist of either all three components (`index relation searchTerm`) or `searchTerm` alone; no other combination is allowed.
- **§ 3.4 Search Term.** MAY be enclosed in double quotes, and MUST be enclosed in double quotes if it contains `<`, `>`, `(`, `)`, `=`, `\`, `"`, or whitespace. May be an empty string `""`. Backslash (`\`) escapes `"` and `\`.
- **§ 3.5 Relation.** If no relation is supplied, the index MUST also be omitted; the relation defaults to `=` and the index defaults to `cql.serverChoice`. The default context set for relations is `cql`.
- **§ 3.7 Boolean Operators.** Operators are `and`, `or`, `not`, and `prox`. `not` is binary only (cannot be unary). All boolean operators have equal precedence and are evaluated left-to-right; parentheses override evaluation order.
- **§ 3.11 Case Sensitivity.** All parts of CQL are case-insensitive except user-supplied search terms, modifier values, and prefix map identifiers, which may or may not be case-sensitive.
- **Appendix B CQL Context Set (Normative).** Reserved short name `cql`, identifier `info:srw/cql-context-set/1/cql-v2.0`, defining utility indexes including `cql.serverChoice` and `cql.resultSetId`.

### Conformance Levels

- **§ 6.1 Client Conformance.** Must support at least Level 0:
  - **Level 0 (§ 6.1.1):** Form a term-only query (quoting multi-word terms and escaping internal `"` with `\`).
  - **Level 1 (§ 6.1.2):** Support Level 0 plus at least one of (a) `index relation searchTerm` clauses or (b) term-only clauses combined with booleans.
  - **Level 2 (§ 6.1.3):** Support Level 1 and formulate all queries in the standard, including the CQL context set.
- **§ 6.2 Server Conformance.** Must support at least Level 0:
  - **Level 0 (§ 6.2.1):** Process a term-only query and inform the protocol when a query is unsupported (so a diagnostic can be issued).
  - **Level 1 (§ 6.2.2):** Support Level 0, parse both (a) `index relation searchTerm` and (b) term-only boolean queries, and process at least one of (a) or (b).
  - **Level 2 (§ 6.2.3):** Support Level 1 and be able to parse all of CQL, returning appropriate error notifications to the protocol for unsupported features.

## Part 2: SRU 1.2 (`sru-1.2`, legacy — read and upgrade from only)

Source: https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part2-sru1.2/searchRetrieve-v1.0-os-part2-sru1.2.html

- **§ 2.6 Result Set Model.** Record unavailability MUST NOT cause re-ordering.
- **§ 5.1, § 5.3, § 5.4 Pagination.** Server MUST NOT return more than `maximumRecords`; `<numberOfRecords>` MUST be `0` on query failure; `<nextRecordPosition>` MUST be omitted when no records remain.
- **§ 6.1 `recordPacking`.** In SRU 1.2, `recordPacking` (`xml` or `string`) controls XML escaping; if the server cannot comply, it MUST return a diagnostic. (Renamed to `recordXMLEscaping` in SRU 2.0.)
- **§ 6.2 `recordSchema`.** Server MUST supply records in the requested schema only, or return a diagnostic.
- **§ 9.1 Extension Request Parameter.** Extension definition MUST supply a namespace; `x-infoNNN-XXX` MUST NEVER be assigned except by the proper authority.
- **§ 10.1–10.2 Conformance & Appendix B.** Requires `version=1.2` and `operation=searchRetrieve` on HTTP GET (omitted over SOAP, where `operation` and `stylesheet` MUST NOT be sent), CQL Level 0+, diagnostic schema, and Explain at base URL.
