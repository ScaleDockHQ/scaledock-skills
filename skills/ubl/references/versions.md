# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, upgrading, or deciding whether to use a preview. Sources: the specification text of each line, listed in [Sources](../SKILL.md#sources).

## Version lines

| Id        | Line    | Status    | Revision                                                 | Posture | Publisher                 |
| --------- | ------- | --------- | -------------------------------------------------------- | ------- | ------------------------- |
| `ubl-2.5` | UBL 2.5 | current   | UBL 2.5 (12 August 2026)                                 |         | OASIS Standard 2026-08-12 |
| `ubl-2.4` | UBL 2.4 | supported | UBL 2.4, fetched 2026-10-06 (OASIS Standard, 2026-10-06) |         | OASIS Standard 2024-06-20 |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `ubl-2.5` (UBL 2.5) for new documents and integrations.
- Drop to `ubl-2.4` (UBL 2.4) only when a named trading partner or profile requires UBL 2.4 schemas.
- Treat older UBL 2.x or 1.0 documents as input to an upgrade.

## What changed

### UBL 2.5

- Publisher status: OASIS Standard (approved 12 August 2026).
- Pinned text: https://docs.oasis-open.org/ubl/os-UBL-2.5/UBL-2.5.html
- Backward-compatible minor release in the UBL 2 series adding new document types and library components while keeping the UBL 2.x XML instance rules (`[IND1]`–`[IND9]`).

### UBL 2.4

- Publisher status: OASIS Standard (approved 20 June 2024).
- Pinned text: https://docs.oasis-open.org/ubl/os-UBL-2.4/UBL-2.4.html

## Upgrading

### UBL 2.4 to UBL 2.5

1. Update the schema set to UBL 2.5 and set `cbc:UBLVersionID` to `2.5` where present.
2. Validate every instance document against the UBL 2.5 XSD schemas (`[IND1]`). Because UBL 2.x minor releases preserve backward compatibility, valid UBL 2.4 instances validate under UBL 2.5.

## Preview

No preview line is listed. UBL 2.5 is the newest OASIS Standard line.
