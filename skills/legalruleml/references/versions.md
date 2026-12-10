# Versions and upgrades

Read this when choosing a target version, reading an older document, upgrading, or deciding whether to use a preview. Sources: the specification text listed in [Sources](../SKILL.md#sources). Statuses follow the OASIS publication checked on 2026-12-10.

## Version lines

| Id                | Line            | Status  | Revision                                                                    | Posture | Publisher                  |
| ----------------- | --------------- | ------- | --------------------------------------------------------------------------- | ------- | -------------------------- |
| `legalruleml-1.0` | LegalRuleML 1.0 | current | LegalRuleML Core Specification Version 1.0 (OASIS Standard, 30 August 2021) |         | OASIS Standard, 2021-08-30 |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `legalruleml-1.0` (LegalRuleML 1.0).
- Choose one of the three conformance serializations defined in § 7:
  - **Basic Dialect** (`xsd-schema/basic/lrml-basic.xsd`): subset of the compact serialization for simpler XSD-only consumers.
  - **Compact** (`xsd-schema/compact/lrml-compact.xsd` and/or `relaxng/lrml-compact.rnc`): omits skippable edge elements for concise authoring.
  - **Normalized** (`xsd-schema/normal/lrml-normal.xsd` and/or `relaxng/lrml-normal.rnc`): explicit striped Node/edge syntax for canonical processing and RDF transformation.

## What changed

### LegalRuleML 1.0

- Publisher status on 2026-12-10: OASIS Standard (30 August 2021).
- Pinned text: https://docs.oasis-open.org/legalruleml/legalruleml-core-spec/v1.0/os/legalruleml-core-spec-v1.0-os.html
- Revision token: LegalRuleML Core Specification Version 1.0 (OASIS Standard, 30 August 2021)

## Upgrading

There is no earlier OASIS Standard version line to upgrade from.

## Preview

No preview line is listed. `legalruleml-1.0` is the newest line this skill tracks.
