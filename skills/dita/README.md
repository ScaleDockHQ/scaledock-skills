# dita

An agent skill for the OASIS Darwin Information Typing Architecture (DITA) 1.3 specification.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill dita
```

Then ask your agent to author, validate, specialize, or process DITA 1.3 topics, maps, keys, conrefs, and grammars.

## What it covers

- Authoring and validating conforming DITA 1.3 topics, maps, and subject scheme maps
- Direct URI addressing, indirect key-based addressing, key scopes, and content references (`@conref` / `@conkeyref`)
- Conditional processing (DITAVAL filtering and branch filtering)
- Specialization (`@class`, `@domains`), constraints, and RELAX NG / DTD / XSD grammar rules
- DITA implementation and processor conformance requirements

## Versions

| Line     | Status  |
| -------- | ------- |
| DITA 1.3 | current |

`references/versions.md` says which line to use and how to migrate from DITA 1.2.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [DITA Version 1.3 Part 0: Overview](https://docs.oasis-open.org/dita/dita/v1.3/os/part0-overview/dita-v1.3-os-part0-overview.html): OASIS Standard, 17 December 2015.
- [DITA Version 1.3 Part 1: Base Edition](https://docs.oasis-open.org/dita/dita/v1.3/os/part1-base/dita-v1.3-os-part1-base.html): OASIS Standard, 17 December 2015.
- [DITA Version 1.3 Errata 02](https://docs.oasis-open.org/dita/dita/v1.3/errata02/os/dita-v1.3-errata02-os.html): OASIS Approved Errata, 19 June 2018.

## License

MIT
