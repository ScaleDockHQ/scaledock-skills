# opendocument

An agent skill for the OASIS Open Document Format for Office Applications (OpenDocument / ODF) specification.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill opendocument
```

Then ask your agent to build, parse, validate or upgrade OpenDocument (`.odt`, `.ods`, `.odp`, `.odg`, `.odf`, `.odb`) packages, XML schemas or OpenFormula expressions.

## What it covers

- OpenDocument package structure: ZIP container, uncompressed `mimetype` entry, `META-INF/manifest.xml`, encryption, digital signatures and relative IRI resolution (Part 2).
- OpenDocument XML document conformance, single-file and packaged root elements, `office:version` and document types (Part 3).
- Recalculated Formula (OpenFormula) expression syntax, evaluator conformance groups (Small, Medium, Large), evaluation model and error handling (Part 4).
- Upgrading documents from OpenDocument 1.3 to OpenDocument 1.4.

## Versions

| Line             | Status    |
| ---------------- | --------- |
| OpenDocument 1.4 | current   |
| OpenDocument 1.3 | supported |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [OpenDocument 1.4 Part 1: Introduction](https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part1-introduction/OpenDocument-v1.4-os-part1-introduction.html): OASIS Standard, OpenDocument v1.4, 2025-10-06.
- [OpenDocument 1.4 Part 2: Packages](https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part2-packages/OpenDocument-v1.4-os-part2-packages.html): OASIS Standard, OpenDocument v1.4, 2025-10-06.
- [OpenDocument 1.4 Part 3: OpenDocument Schema](https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part3-schema/OpenDocument-v1.4-os-part3-schema.html): OASIS Standard, OpenDocument v1.4, 2025-10-06.
- [OpenDocument 1.4 Part 4: Recalculated Formula (OpenFormula) Format](https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part4-formula/OpenDocument-v1.4-os-part4-formula.html): OASIS Standard, OpenDocument v1.4, 2025-10-06.
- [OpenDocument 1.3 Part 1: Introduction](https://docs.oasis-open.org/office/OpenDocument/v1.3/os/part1-introduction/OpenDocument-v1.3-os-part1-introduction.html): OASIS Standard, OpenDocument v1.3, 2021-04-27.

## License

MIT
