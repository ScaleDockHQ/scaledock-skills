# sru

An agent skill for the OASIS `searchRetrieve` Version 1.0 specification (SRU 2.0, CQL 1.0, and legacy SRU 1.2).

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill sru
```

Then ask your agent to implement or review an SRU 2.0 search endpoint, build a CQL 1.0 query parser, or upgrade an SRU 1.2 service to SRU 2.0.

## What it covers

- SRU 2.0 `searchRetrieve` request parameters, response elements, result set model, facets, diagnostics, content negotiation, and HTTP bindings.
- CQL 1.0 query syntax, quoting and escaping rules, boolean precedence, context sets, and conformance levels 0–2.
- Legacy SRU 1.2 compatibility and upgrading from SRU 1.2 to SRU 2.0.

## Versions

| Line    | Status                |
| ------- | --------------------- |
| SRU 2.0 | current               |
| CQL 1.0 | current               |
| SRU 1.2 | legacy (upgrade from) |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [OASIS searchRetrieve: Part 0. Overview Version 1.0](https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part0-overview/searchRetrieve-v1.0-os-part0-overview.html): OASIS Standard, 30 January 2013.
- [OASIS searchRetrieve: Part 2. searchRetrieve Operation: APD Binding for SRU 1.2 Version 1.0](https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part2-sru1.2/searchRetrieve-v1.0-os-part2-sru1.2.html): OASIS Standard, 30 January 2013.
- [OASIS searchRetrieve: Part 3. searchRetrieve Operation: APD Binding for SRU 2.0 Version 1.0](https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part3-sru2.0/searchRetrieve-v1.0-os-part3-sru2.0.html): OASIS Standard, 30 January 2013.
- [OASIS searchRetrieve: Part 5. CQL: The Contextual Query Language Version 1.0](https://docs.oasis-open.org/search-ws/searchRetrieve/v1.0/os/part5-cql/searchRetrieve-v1.0-os-part5-cql.html): OASIS Standard, 30 January 2013.

## License

MIT
