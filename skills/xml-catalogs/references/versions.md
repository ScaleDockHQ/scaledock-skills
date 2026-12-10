# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, or upgrading. Sources: the specification text of each line, listed in [Sources](../SKILL.md#sources).

## Version lines

| Id                 | Line             | Status  | Revision                                 | Posture | Summary                                                      |
| ------------------ | ---------------- | ------- | ---------------------------------------- | ------- | ------------------------------------------------------------ |
| `xml-catalogs-1.1` | XML Catalogs 1.1 | current | OASIS Standard V1.1 (2005-10-07)         |         | Current OASIS Standard; adds `systemSuffix` and `uriSuffix`. |
| `xml-catalogs-1.0` | XML Catalogs 1.0 | legacy  | Committee Specification 1.0 (2001-08-06) |         | Superseded by XML Catalogs 1.1.                              |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `xml-catalogs-1.1` (XML Catalogs 1.1).
- Treat `xml-catalogs-1.0` documents as valid input for reading or upgrading, never as a target for new authoring.

## What changed

### XML Catalogs 1.1

- Publisher status on 2026-12-10: OASIS Standard (7 October 2005).
- Pinned text: https://groups.oasis-open.org/higherlogic/ws/public/download/14809/xml-catalogs.html
- Introduces `systemSuffix` (§ 6.5.6) and `uriSuffix` (§ 6.5.11) catalog entry elements (§ 9).
- Retains the exact same namespace name (`urn:oasis:names:tc:entity:xmlns:xml:catalog`) as XML Catalogs 1.0; semantics of all existing 1.0 elements remain unchanged (§ 9).
- Public identifier for the XML Catalogs DTD is `-//OASIS//DTD XML Catalogs V1.1//EN` (§ 3).

### XML Catalogs 1.0

- Publisher status on 2026-12-10: OASIS Committee Specification (6 August 2001).
- Pinned text: https://www.oasis-open.org/committees/entity/spec-2001-08-06.html

## Upgrading

### 1.0 to 1.1

1. Keep the catalog namespace `urn:oasis:names:tc:entity:xmlns:xml:catalog` unchanged (§ 9).
2. If the catalog declares a `DOCTYPE`, update the public identifier to `-//OASIS//DTD XML Catalogs V1.1//EN` and the system identifier to the 1.1 DTD (or a local copy) (§ 3, § 4.5, § 5.2).
3. In catalog processors, add support for `systemSuffix` (step 4 of § 7.1.2, after `rewriteSystem` and before `delegateSystem`) and `uriSuffix` (step 4 of § 7.2.2, after `rewriteURI` and before `delegateURI`), selecting the matching entry with the longest normalized suffix (§ 6.5.6, § 6.5.11).
4. Existing 1.0 catalog entries retain identical semantics under 1.1 (§ 9).

## Preview

No preview line is listed. XML Catalogs 1.1 (OASIS Standard, 7 October 2005) is the newest line published by the OASIS Entity Resolution Technical Committee.
