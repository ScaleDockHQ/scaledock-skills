# Versions and upgrades

Read this when choosing a target version, reading a document written for an older pre-OASIS draft, or checking whether a newer XMILE line exists. Sources: the specification text listed in [Sources](../SKILL.md#sources).

## Version lines

| Id          | Line      | Status  | Revision                                       | Posture | Summary                                                                  |
| ----------- | --------- | ------- | ---------------------------------------------- | ------- | ------------------------------------------------------------------------ |
| `xmile-1.0` | XMILE 1.0 | current | Version 1.0 (OASIS Standard, 14 December 2015) |         | The OASIS Standard for System Dynamics XML interchange (default target). |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `xmile-1.0` (XMILE 1.0), using XML namespace `http://docs.oasis-open.org/xmile/ns/XMILE/v1.0` and `<xmile version="1.0">`.
- Pre-OASIS drafts (such as the 2013 `XMILEv4` draft using `http://www.systemdynamics.org/XMILE` and `level` attributes) are superseded by OASIS XMILE Version 1.0 (§ 1, Front Matter). Convert them to XMILE 1.0 rather than authoring them.

## What changed

### XMILE 1.0

- Publisher status checked on 2026-12-10: OASIS Standard (14 December 2015).
- Declared XML namespace: `http://docs.oasis-open.org/xmile/ns/XMILE/v1.0`.
- Replaces the pre-OASIS June 2013 XMILE draft with formal OASIS conformance clauses for XMILE Files (§ 7.2) and XMILE Simulators (§ 7.3), explicit `<header><options>` capability flags (§ 2.2.1), and standardized equation, array, conveyor, queue, submodel, macro, and view XML encodings.
- Pinned text: https://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html

## Upgrading

There is no older OASIS Standard line to upgrade from. When migrating pre-OASIS XMILE drafts to XMILE 1.0:

1. Update the root element to `<xmile version="1.0" xmlns="http://docs.oasis-open.org/xmile/ns/XMILE/v1.0">` and remove deprecated `level` attributes.
2. Declare all used optional features under `<header><options>` (§ 2.2.1).
3. Ensure `<header>` includes `<vendor>` and `<product version="…">`, and verify every conformance check in § 7.2.

## Preview

No preview line is published. XMILE 1.0 is the only OASIS Standard line.
