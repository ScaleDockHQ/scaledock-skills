# Versions and upgrades

Read this when choosing a target version, checking revision status, or evaluating whether a newer DMLex line exists. Sources: the specification text listed in [Sources](../SKILL.md#sources).

## Version lines

| Id          | Line      | Status  | Revision                       | Posture | Summary                                            |
| ----------- | --------- | ------- | ------------------------------ | ------- | -------------------------------------------------- |
| `dmlex-1.0` | DMLex 1.0 | current | OASIS Standard (29 April 2025) |         | First and current OASIS Standard release of DMLex. |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `dmlex-1.0` (DMLex 1.0, OASIS Standard, 29 April 2025).
- There are no earlier or supported older lines; Section 2 explicitly marks Backwards Compatibility as `N/A (no previous versions)`.

## What changed

### DMLex 1.0

- First OASIS Standard published by the OASIS LEXIDMA TC on 29 April 2025 (superseding Committee Specification 01).
- Defines the serialization-independent abstract metamodel (§ 1.3), Conformance (§ 2), Core (§ 3), five optional modules (Crosslingual § 4.1, Controlled Values § 4.2, Linking § 4.3, Annotation § 4.4, Etymology § 4.5), and four normative serializations (XML § 5.1, JSON § 5.2, RDF § 5.3, relational databases § 5.4) plus an informative NVH serialization.
- Declares core and modules namespace `http://docs.oasis-open.org/lexidma/ns/dmlex-1.0` and RDF vocabulary namespace `https://docs.oasis-open.org/lexidma/dmlex/v1.0/schemas/RDF/dmlex.ttl#`.

## Upgrading

There is no older version line to upgrade from.

## Preview

No preview line is listed. Check the OASIS LEXIDMA TC technical work page (`https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=lexidma#technical`) when refreshing this skill for any future version line.
