# xmile

An agent skill for the OASIS XML Interchange Language for System Dynamics (XMILE) Version 1.0 specification.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill xmile
```

Then ask your agent to author, validate, parse, or simulate an XMILE 1.0 System Dynamics model.

## What it covers

- Overall XMILE XML file structure, UTF-8 encoding, namespaces, header metadata, options, behaviors, styles, data connections, and includes.
- Core System Dynamics equation language (stocks, flows, auxiliaries, graphical functions, identifiers, expressions, simulation specifications, and built-in functions).
- Model equation XML encoding, optional extensions (arrays, conveyors, queues, submodels, macros, event posters), and diagram/interface view objects.
- Conformance Clause 1 (XMILE File) and Conformance Clause 2 (XMILE Simulator) requirements.

## Versions

| Line      | Status  |
| --------- | ------- |
| XMILE 1.0 | current |

`references/versions.md` says which line to use and notes upgrade status.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [XML Interchange Language for System Dynamics (XMILE) Version 1.0](https://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html): OASIS Standard, Version 1.0 (14 December 2015).

## License

MIT
