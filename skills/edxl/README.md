# edxl

An agent skill for the OASIS Emergency Data Exchange Language (EDXL) messaging suite: Distribution Element (DE), Situation Reporting (SitRep), Hospital AVailability Exchange (HAVE), and Tracking of Emergency Patients (TEP).

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill edxl
```

Then ask your agent to produce, route, or validate EDXL-DE, EDXL-SitRep, EDXL-HAVE, or EDXL-TEP XML messages. For OASIS Common Alerting Protocol (CAP) alerts, install `common-alerting-protocol`.

## What it covers

- Routing emergency payloads in an `EDXL-DE 2.0` distribution envelope (`<EDXLDistribution>`, `<contentObject>`, `<contentXML>`, `<otherContent>`, confidentiality rollup).
- Authoring and validating `EDXL-SitRep 1.0` situation reports across all five concrete report types.
- Publishing `EDXL-HAVE 2.0` hospital and health-facility status, bed capacity, services, and resource availability.
- Exchanging `EDXL-TEP 1.1` emergency patient tracking messages across EMS and hospital workflows.
- The version lines in the table below, pinned to the Committee Specification 02 revisions in `metadata.json`.

## Versions

| Line            | Status  |
| --------------- | ------- |
| EDXL-DE 2.0     | current |
| EDXL-SitRep 1.0 | current |
| EDXL-HAVE 2.0   | current |
| EDXL-TEP 1.1    | current |

`references/versions.md` lists each family's version ID, target namespace, and selection guidance.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Emergency Data Exchange Language (EDXL) Distribution Element Version 2.0](https://docs.oasis-open.org/emergency/edxl-de/v2.0/cs02/edxl-de-v2.0-cs02.html): Committee Specification 02, 2.0 CS02 (2013-09-19).
- [Emergency Data Exchange Language Situation Reporting (EDXL-SitRep) Version 1.0](https://docs.oasis-open.org/emergency/edxl-sitrep/v1.0/cs02/edxl-sitrep-v1.0-cs02.html): Committee Specification 02, 1.0 CS02 (2016-10-06).
- [Emergency Data Exchange Language (EDXL) Hospital AVailability Exchange (HAVE) Version 2.0](https://docs.oasis-open.org/emergency/edxl-have/v2.0/cs02/edxl-have-v2.0-cs02.html): Committee Specification 02, 2.0 CS02 (2019-03-18).
- [Emergency Data Exchange Language (EDXL) Tracking of Emergency Patients (TEP) Version 1.1](https://docs.oasis-open.org/emergency/edxl-tep/v1.1/cs02/edxl-tep-v1.1-cs02.html): Committee Specification 02, 1.1 CS02 (2018-09-21).

## License

MIT
