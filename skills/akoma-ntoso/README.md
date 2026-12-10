# akoma-ntoso

An agent skill for the OASIS Akoma Ntoso (LegalDocML) XML specification and Naming Convention for parliamentary, legislative, and judicial documents.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill akoma-ntoso
```

Then ask your agent to author, validate, or upgrade an Akoma Ntoso XML document or construct Level 2 `/akn/` IRIs and `eId`/`wId` identifiers.

## What it covers

- Level 1 (XSD schema) and Level 2 (Naming Convention) conformance for Akoma Ntoso XML documents.
- FRBR metadata (`FRBRWork`, `FRBRExpression`, `FRBRManifestation`), the seven document structures, and Akoma Ntoso 2.0 (AKN 3.1) schema additions.
- Akoma Ntoso Naming Convention 1.0 `/akn/` IRIs, components, portions, Functionally Equivalent Naming Conventions (FENC), and `eId`/`wId`/`GUID` element identifiers.

## Versions

| Line                              | Status    |
| --------------------------------- | --------- |
| Akoma Ntoso 2.0                   | current   |
| Akoma Ntoso 1.0                   | supported |
| Akoma Ntoso Naming Convention 1.0 | current   |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Akoma Ntoso Version 2.0. Part 2: Specifications of AKN 3.1](https://docs.oasis-open.org/legaldocml/akn-core/v2.0/os/part2-specs/akn-core-v2.0-os-part2-specs.html): OASIS Standard, v2.0 OS (AKN 3.1), 2026-10-02.
- [Akoma Ntoso Version 1.0. Part 1: XML Vocabulary](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part1-vocabulary/akn-core-v1.0-os-part1-vocabulary.html): OASIS Standard, v1.0 OS, 2018-08-29.
- [Akoma Ntoso Version 1.0. Part 2: Specifications](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part2-specs/akn-core-v1.0-os-part2-specs.html): OASIS Standard, v1.0 OS, 2018-08-29.
- [Akoma Ntoso Naming Convention Version 1.0](https://docs.oasis-open.org/legaldocml/akn-nc/v1.0/os/akn-nc-v1.0-os.html): OASIS Standard, v1.0 OS, 2019-02-21.

## License

MIT
