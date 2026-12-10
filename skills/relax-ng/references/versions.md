# Versions and upgrades

Read this when choosing a target specification line or checking how the three RELAX NG Committee Specifications fit together. Sources: the OASIS specification texts listed in [Sources](../SKILL.md#sources), last checked 2026-12-10.

## Version lines

| Id                               | Line                           | Status  | Revision                                  | Posture | Family            |
| -------------------------------- | ------------------------------ | ------- | ----------------------------------------- | ------- | ----------------- |
| `relax-ng-1.0`                   | RELAX NG 1.0                   | current | Committee Specification, 3 December 2001  |         | core              |
| `relax-ng-compact-1.0`           | RELAX NG Compact Syntax 1.0    | current | Committee Specification, 21 November 2002 |         | compact-syntax    |
| `relax-ng-dtd-compatibility-1.0` | RELAX NG DTD Compatibility 1.0 | current | Committee Specification, 3 December 2001  |         | dtd-compatibility |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Always apply `relax-ng-1.0` as the normative semantic and validation foundation: both XML schemas (`.rng`) and translated Compact Syntax schemas (`.rnc`) are judged for correctness and validity against it.
- Use `relax-ng-compact-1.0` when authoring, reading, or translating non-XML `.rnc` schemas.
- Add `relax-ng-dtd-compatibility-1.0` when a schema uses attribute default values (`a:defaultValue`), DTD-style `ID`/`IDREF`/`IDREFS` constraints, or `a:documentation` annotations.

## What changed

### RELAX NG 1.0

- Publisher status: OASIS Committee Specification (3 December 2001), superseding the 11 August 2001 Committee Specification.
- Pinned text: https://www.oasis-open.org/committees/relax-ng/spec-20011203.html

### RELAX NG Compact Syntax 1.0

- Publisher status: OASIS Committee Specification (21 November 2002).
- Pinned text: https://www.oasis-open.org/committees/relax-ng/compact-20021121.html

### RELAX NG DTD Compatibility 1.0

- Publisher status: OASIS Committee Specification (3 December 2001), superseding the 7 September 2001 Committee Specification.
- Pinned text: https://www.oasis-open.org/committees/relax-ng/compatibility-20011203.html

## Upgrading

There are no older supported or legacy version lines tracked by this skill; all three OASIS 1.0 Committee Specifications are the current lines for their respective families.

## Preview

No preview line is listed. The pinned OASIS Committee Specifications are the current lines this skill tracks.
