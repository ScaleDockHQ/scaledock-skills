# Versions and upgrades

Read this when choosing a target version, checking declared XML namespaces, reading an older process definition, or deciding whether to include human-task extensions. Sources: the pinned OASIS specifications listed in [Sources](../SKILL.md#sources).

## Version lines

| Id                | Line            | Status  | Revision                                    | Posture | Publisher                               |
| ----------------- | --------------- | ------- | ------------------------------------------- | ------- | --------------------------------------- |
| `ws-bpel-2.0`     | WS-BPEL 2.0     | current | OASIS Standard (11 April 2007)              |         | OASIS Standard, 11 April 2007           |
| `bpel4people-1.1` | BPEL4People 1.1 | current | Committee Specification 01 (17 August 2010) |         | Committee Specification, 17 August 2010 |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `ws-bpel-2.0` (WS-BPEL 2.0 OASIS Standard) for all executable and abstract Web Services business processes.
- Add `bpel4people-1.1` (BPEL4People 1.1 Committee Specification 01) when the process requires human interactions, people activities, or WS-HumanTask coordination.
- Do not author pre-OASIS BPEL4WS 1.1 documents; treat them as legacy inputs to upgrade to WS-BPEL 2.0.

## Declared XML namespaces

### WS-BPEL 2.0 (`ws-bpel-2.0`)

- Executable processes: `http://docs.oasis-open.org/wsbpel/2.0/process/executable`
- Abstract processes: `http://docs.oasis-open.org/wsbpel/2.0/process/abstract`
- Partner link types: `http://docs.oasis-open.org/wsbpel/2.0/plnktype`
- Service references: `http://docs.oasis-open.org/wsbpel/2.0/serviceref`
- Variable properties: `http://docs.oasis-open.org/wsbpel/2.0/varprop`
- Default XPath 1.0 sub-language URI: `urn:oasis:names:tc:wsbpel:2.0:sublang:xpath1.0`

### BPEL4People 1.1 (`bpel4people-1.1`)

- BPEL4People extension (`b4p`): `http://docs.oasis-open.org/ns/bpel4people/bpel4people/200803`
- Related WS-HumanTask 1.1 specification: `http://docs.oasis-open.org/bpel4people/ws-humantask-1.1.html`

## What changed

### WS-BPEL 2.0

- Publisher status checked 2026-12-10: OASIS Standard (11 April 2007).
- Pinned text: https://docs.oasis-open.org/wsbpel/2.0/OS/wsbpel-v2.0-OS.html
- Revision token: Version 2.0, OASIS Standard (11 April 2007).

### BPEL4People 1.1

- Publisher status checked 2026-12-10: Committee Specification 01 (17 August 2010).
- Pinned text: https://docs.oasis-open.org/bpel4people/bpel4people-1.1.html
- Revision token: Version 1.1, Committee Specification 01 (17 August 2010).

## Upgrading

There is no older OASIS Standard line tracked in this skill. When migrating pre-standard BPEL4WS 1.1 artifacts to WS-BPEL 2.0, update all process, partnerLinkType, and property namespaces to the WS-BPEL 2.0 URIs above, replace `<switch>` with `<if>`/`<elseif>`/`<else>`, add explicit `<import>` elements for every WSDL 1.1 and XSD 1.0 dependency (§ 5.4), and verify against Appendix B static analysis rules.

## Preview

No preview line is listed. The pinned WS-BPEL 2.0 OASIS Standard and BPEL4People 1.1 Committee Specification 01 are the newest lines this skill tracks.
