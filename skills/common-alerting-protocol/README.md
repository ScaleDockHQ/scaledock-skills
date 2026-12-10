# common-alerting-protocol

An agent skill for the OASIS Common Alerting Protocol (CAP) 1.2 specification for all-hazard emergency alerts and public warnings.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill common-alerting-protocol
```

Then ask your agent to author, validate, parse, or upgrade a CAP 1.2 alert message.

## What it covers

- CAP 1.2 XML message structure (`<alert>`, `<info>`, `<resource>`, `<area>`), required elements, enumerations, and `CAP-v1.2.xsd` schema conformance
- Strict CAP DateTime formatting (`-00:00` for UTC, no `Z`), WGS 84 coordinate pairs, closed polygons, and altitude/ceiling rules
- Enveloped XML Digital Signatures (`[XMLSIG]`), one-way `<derefUri>` handling, and Section 4 conformance targets (Message, Producer, Consumer)
- Upgrading legacy CAP 1.1 messages to CAP 1.2

## Versions

| Line    | Status                |
| ------- | --------------------- |
| CAP 1.2 | current               |
| CAP 1.1 | legacy (upgrade from) |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Common Alerting Protocol Version 1.2](https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html): OASIS Standard, Version 1.2 (2010-07-01).
- [Common Alerting Protocol Version 1.2 XML Schema](https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2.xsd): OASIS Standard, Version 1.2 (2010-07-01).
- [Common Alerting Protocol Version 1.1 Approved Errata](https://docs.oasis-open.org/emergency/cap/v1.1/errata/approved/CAP-v1.1-errata.html): OASIS Standard, Version 1.1 Approved Errata (2007-10-02).

## License

MIT
