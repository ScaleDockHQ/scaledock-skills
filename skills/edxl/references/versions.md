# Versions and upgrades

Read this when choosing an EDXL specification family and target version, checking target namespaces, or verifying pinned OASIS revisions. Sources: the four Committee Specification 02 texts listed in [Sources](../SKILL.md#sources), checked on 2026-12-10.

## Version lines

| Id                | Family   | Line            | Status  | Revision                                | Target namespace                                   |
| ----------------- | -------- | --------------- | ------- | --------------------------------------- | -------------------------------------------------- |
| `edxl-de-2.0`     | `de`     | EDXL-DE 2.0     | current | Committee Specification 02 (2013-09-19) | `urn:oasis:names:tc:emergency:EDXL:DE:2.0`         |
| `edxl-sitrep-1.0` | `sitrep` | EDXL-SitRep 1.0 | current | Committee Specification 02 (2016-10-06) | `urn:oasis:names:tc:emergency:EDXL:SitRep:1.0:msg` |
| `edxl-have-2.0`   | `have`   | EDXL-HAVE 2.0   | current | Committee Specification 02 (2019-03-18) | `urn:oasis:names:tc:emergency:edxl:have:2.0`       |
| `edxl-tep-1.1`    | `tep`    | EDXL-TEP 1.1    | current | Committee Specification 02 (2018-09-21) | `urn:oasis:names:tc:emergency:edxl:tep:1.1`        |

Statuses: **current** is the default target for its family; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- **`edxl-de-2.0` (`EDXL-DE 2.0`)**: use as the routing envelope whenever distributing one or more XML or non-XML emergency payloads with sender metadata, distribution status/kind, target areas, explicit addressing, or confidentiality controls.
- **`edxl-sitrep-1.0` (`EDXL-SitRep 1.0`)**: use for operational situation reporting across incidents (`FieldObservation`, `SituationInformation`, `ResponseResourcesTotals`, `CasualtyAndIllnessSummary`, `ManagementReportingSummary`). Typically carried as a `<contentXML>` payload inside `EDXL-DE 2.0`.
- **`edxl-have-2.0` (`EDXL-HAVE 2.0`)**: use to report hospital and health-facility status, bed capacity, emergency department offload, services, and resource availability. Can be carried inside `EDXL-DE 2.0` or delivered over REST/web services.
- **`edxl-tep-1.1` (`EDXL-TEP 1.1`)**: use to exchange emergency patient tracking data across EMS encounters, hospital admissions, evacuations, and patient transfers. Designed to be routed via `EDXL-DE 2.0`.
- **CAP alerts**: OASIS Common Alerting Protocol (CAP) is maintained in a separate skill (`common-alerting-protocol`), not in this skill.

## Pinned revisions

### EDXL-DE 2.0 (`edxl-de-2.0`)

- Publisher status on 2026-12-10: OASIS Committee Specification 02 (19 September 2013).
- Pinned text: https://docs.oasis-open.org/emergency/edxl-de/v2.0/cs02/edxl-de-v2.0-cs02.html
- Shared supporting namespaces referenced: `urn:oasis:names:tc:emergency:edxl:ct:1.0`, `urn:oasis:names:tc:emergency:edxl:gsf:1.0`, `urn:oasis:names:tc:emergency:edxl:extension:1.0`.

### EDXL-SitRep 1.0 (`edxl-sitrep-1.0`)

- Publisher status on 2026-12-10: OASIS Committee Specification 02 (06 October 2016).
- Pinned text: https://docs.oasis-open.org/emergency/edxl-sitrep/v1.0/cs02/edxl-sitrep-v1.0-cs02.html
- Conformance namespace: `urn:oasis:names:tc:emergency:EDXL:SitRep:1.0:msg` (§ 5.3.1).

### EDXL-HAVE 2.0 (`edxl-have-2.0`)

- Publisher status on 2026-12-10: OASIS Committee Specification 02 (18 March 2019).
- Pinned text: https://docs.oasis-open.org/emergency/edxl-have/v2.0/cs02/edxl-have-v2.0-cs02.html
- Conformance namespace: `urn:oasis:names:tc:emergency:edxl:have:2.0` (§ 5.2).

### EDXL-TEP 1.1 (`edxl-tep-1.1`)

- Publisher status on 2026-12-10: OASIS Committee Specification 02 (21 September 2018).
- Pinned text: https://docs.oasis-open.org/emergency/edxl-tep/v1.1/cs02/edxl-tep-v1.1-cs02.html
- Conformance namespace: `urn:oasis:names:tc:emergency:edxl:tep:1.1` (§ 5; note Appendix B schema prints `urn:oasis:names:tc:emergency:EDXL:TEP:1.1` — verify against the authoritative `edxl-tep-v1.1.xsd` artifact).

## Upgrading

No older legacy lines are pinned in this skill. When migrating payloads from earlier EDXL 1.0 lines (such as EDXL-DE 1.0, EDXL-HAVE 1.0, or EDXL-TEP 1.0), update the target namespace, adopt the shared EDXL Common Types (`edxl:ct:1.0`) and EDXL Extensions (`edxl:extension:1.0`) mechanisms where required, and validate against the pinned Committee Specification 02 schema.

## Preview

No preview line is listed. The four pinned Committee Specification 02 texts are the current lines this skill tracks.
