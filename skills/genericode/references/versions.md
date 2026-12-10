# Versions and upgrades

Read this when choosing a target version, reading a document written for an older publication, or checking which OASIS specifications apply. Sources: the specification text of each line, listed in [Sources](../SKILL.md#sources).

## Version lines

| Id               | Line                          | Status  | Revision                                      | Posture | Summary                                                                               |
| ---------------- | ----------------------------- | ------- | --------------------------------------------- | ------- | ------------------------------------------------------------------------------------- |
| `genericode-1.0` | genericode 1.0                | current | OASIS Standard (2023-01-31)                   |         | Core tabular code list model and XML schema (`ColumnSet`, `CodeList`, `CodeListSet`). |
| `cva-1.0`        | Context/value association 1.0 | current | OASIS Committee Specification 01 (2010-04-15) |         | Companion vocabulary binding genericode lists and value tests to XML contexts.        |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `genericode-1.0` (OASIS Standard, 31 January 2023) for all code list, column set, and code list set documents.
- Pair `cva-1.0` (OASIS Committee Specification 01, 15 April 2010) whenever you need to bind genericode code lists, masquerading list-level metadata, or boolean value tests to specific XPath/query document contexts.

## What changed

### genericode 1.0

- Publisher status on 2026-12-10: OASIS Standard (31 January 2023).
- Target namespace: `http://docs.oasis-open.org/codelist/ns/genericode/1.0/` (§ 2.6, § 3.1).
- Auxiliary rules namespace: `http://docs.oasis-open.org/codelist/ns/rule/1.0/` (§ 2.6).
- Pinned text: https://docs.oasis-open.org/codelist/genericode/v1.0/os/genericode-v1.0-os.html

### Context/value association 1.0

- Publisher status on 2026-12-10: OASIS Committee Specification 01 (15 April 2010).
- Target namespace: `http://docs.oasis-open.org/codelist/ns/ContextValueAssociation/1.0/` (§ 3, § 4).
- Pinned text: https://docs.oasis-open.org/codelist/cs01-ContextValueAssociation-1.0/doc/context-value-association.html

## Upgrading

There is no older major version line to upgrade from. Both specifications are on their 1.0 line.

## Preview

No preview line is listed. The pinned current specifications are the newest lines published by the OASIS Code List Representation TC as of 2026-12-10.
