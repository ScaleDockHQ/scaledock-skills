# dmlex

An agent skill for the OASIS Data Model for Lexicography (DMLex) Version 1.0 specification.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill dmlex
```

Then ask your agent to model, validate, or serialize a lexicographic resource in DMLex 1.0 (XML, JSON, RDF, or relational database).

## What it covers

- DMLex 1.0 metamodel, conformance rules, agent roles, unique identifiers, and fragment identification strings
- DMLex Core object types (`lexicographicResource`, `entry`, `partOfSpeech`, `inflectedForm`, `sense`, `definition`, `label`, `pronunciation`, `transcription`, `example`)
- All five optional modules: Crosslingual, Controlled Values, Linking, Annotation, and Etymology
- All four normative serializations: XML, JSON, RDF (with OntoLex-Lemon mapping), and relational databases

## Versions

| Line      | Status  |
| --------- | ------- |
| DMLex 1.0 | current |

`references/versions.md` says which line to use and how to check for newer revisions.

## Pinned sources

The skill was written from this source, pinned in `metadata.json`:

- [Data Model for Lexicography (DMLex) Version 1.0](https://docs.oasis-open.org/lexidma/dmlex/v1.0/os/dmlex-v1.0-os.html): OASIS Standard, DMLex 1.0 (29 April 2025).

## License

MIT
