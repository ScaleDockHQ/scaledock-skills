# docbook

An agent skill for the OASIS DocBook XML schema specification: authoring, validating, assembling, customizing, and upgrading DocBook documents.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill docbook
```

Then ask your agent to author, validate, assemble, customize, or upgrade a DocBook 5.2 document.

## What it covers

- Normative RELAX NG and Schematron conformance for DocBook XML documents
- Core DocBook, DocBook Assemblies (topic-based authoring), DocBook ITS 2.0, and XInclude schema profiles
- Document identification, namespace, root `version` attribute, media type (`application/docbook+xml`), customization patterns, and upgrades across the 5.x series

## Versions

| Line        | Status                |
| ----------- | --------------------- |
| DocBook 5.2 | current               |
| DocBook 5.1 | supported             |
| DocBook 5.0 | legacy (upgrade from) |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [The DocBook Schema Version 5.2](https://docs.oasis-open.org/docbook/docbook/v5.2/os/docbook-v5.2-os.html): OASIS Standard, 06 February 2024.
- [DocBook Version 5.1](https://docs.oasis-open.org/docbook/docbook/v5.1/os/docbook-v5.1-os.html): OASIS Standard, 22 November 2016.
- [The DocBook Schema Version 5.0](https://docs.oasis-open.org/docbook/specs/docbook-5.0-spec-os.html): OASIS Standard, 01 November 2009.

## License

MIT
