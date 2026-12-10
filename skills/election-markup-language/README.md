# election-markup-language

An agent skill for the OASIS Election Markup Language (EML) specification.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill election-markup-language
```

Then ask the agent to produce, validate, or upgrade EML XML messages.

## What it covers

- Producing, validating, localizing, and upgrading OASIS EML messages across election processes (event setup, nominations, voter registration, ballot delivery, voting, counting, results, and auditing).
- The version lines in the table below, pinned to the revisions in `metadata.json`.

## Versions

| Line    | Status                |
| ------- | --------------------- |
| EML 7.0 | current               |
| EML 6.0 | legacy (upgrade from) |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Election Markup Language (EML) Specification Version 7.0](https://docs.oasis-open.org/election/eml/v7.0/cs01/eml-v7.0-cs01.html): Committee Specification 01, EML v7.0 CS01 (2011-10-27).
- [Election Markup Language (EML) Specification Version 6.0](https://docs.oasis-open.org/election/eml/v6.0/cs01/EML-Specification-v6.0-cs01.html): Committee Specification 01, EML v6.0 CS01 (2010-08-19).

## License

MIT
