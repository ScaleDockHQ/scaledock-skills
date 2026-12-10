# genericode

An agent skill for OASIS Code List Representation (genericode) Version 1.0 and Context/value association using genericode 1.0.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill genericode
```

Then ask your agent to author, validate, or process a genericode code list (`.gc`) or context/value association (`.cva`) file.

## What it covers

- Genericode 1.0 tabular model, XML serialization (`ColumnSet`, `CodeList`, `CodeListSet`), and all document-level and application-level auxiliary conformance rules (§ 2–4).
- Context/value association (CVA) 1.0 XML vocabulary, instance-level metadata masquerading, context and `<Include>` precedence, and document/application conformance (§ 3–5).

## Versions

| Line                          | Status  |
| ----------------------------- | ------- |
| genericode 1.0                | current |
| Context/value association 1.0 | current |

`references/versions.md` says which line to use and summarizes the pinned publications.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Code List Representation (genericode) Version 1.0](https://docs.oasis-open.org/codelist/genericode/v1.0/os/genericode-v1.0-os.html): OASIS Standard, 1.0 (2023-01-31).
- [Context/value association using genericode 1.0](https://docs.oasis-open.org/codelist/cs01-ContextValueAssociation-1.0/doc/context-value-association.html): OASIS Committee Specification 01, 1.0 CS01 (2010-04-15).

## License

MIT
