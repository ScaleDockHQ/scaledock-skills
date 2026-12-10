# Versions and upgrades

Read this when choosing a target version, reading a document written for an older DITA release, migrating to DITA 1.3, or checking whether a newer version line exists. Sources: the pinned OASIS DITA 1.3 specification texts listed in [Sources](../SKILL.md#sources).

## Version lines

| Id         | Line     | Status  | Revision                                                        | Posture | Summary                                                     |
| ---------- | -------- | ------- | --------------------------------------------------------------- | ------- | ----------------------------------------------------------- |
| `dita-1.3` | DITA 1.3 | current | OASIS Standard (17 December 2015) with Errata 02 (19 June 2018) |         | Default target; includes Part 0, Part 1 Base, and Errata 02 |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `dita-1.3` (DITA 1.3 OASIS Standard incorporating Approved Errata 02).
- Choose the edition that matches your scope (Part 0 § 1.1): Base edition (`topic`, `map`, `subjectScheme`), Technical Content edition (`concept`, `task`, `reference`, `troubleshooting`, `bookmap`, glossaries), or All-Inclusive edition (adds learning and training specializations).
- Treat older DITA 1.2 documents as upgrade inputs when modernizing to DITA 1.3.

## What changed

### DITA 1.3 (Part 1 § B.2.1)

- **Key scopes and cross-deliverable addressing**: added `@keyscope` for branch-scoped key spaces and key-based cross-deliverable addressing.
- **RELAX NG grammars**: added RELAX NG XML syntax as the normative grammar format alongside DTD and XSD (Part 0 § 1.1, Part 1 § 2.6.2).
- **Conditional processing**: added branch filtering (`<ditavalref>`), grouped values on `@audience`, `@platform`, `@product`, and `@otherprops`, and `@deliveryTarget` to replace the deprecated `@print` attribute.
- **Same-topic addressing**: added the abbreviated `#.` fragment syntax for addressing elements within the same DITA topic (Part 1 § 2.3.3).
- **Base markup and metadata**: added `<div>`, `@cascade` on maps, `@orient` / `@rotate` / `@scope` / `@headers` on tables, `trouble` on `<note/@type>`, `<ux-window>`, and user-assistance attributes on `<resourceid>`.
- **Specialization reuse**: enabled individual element types of structural specializations to be reused by other structural specializations.

### DITA 1.3 Errata 02 (19 June 2018)

- Consolidates Errata 01 and Errata 02 corrections across the written specification, content models, and grammar files (Errata 02 § 1, § 2).
- Clarifies conditional processing groups in § 2.4.3.1 so that a group consists of a name immediately followed by a parenthetical group of **zero or more** (previously "one or more") space-delimited string values (Errata 02 § 2.1).
- Fixes typos and examples in subject scheme processing (§ 2.2.3.4, § 2.2.3.8.2) and grammar files (Errata 02 § 2.1, § 2.3).

## Upgrading

### DITA 1.2 to DITA 1.3 (Part 1 § B.4.1)

1. Update document-type shells to DITA 1.3 (preferring RELAX NG as the normative source if generating DTD or XSD grammars).
2. Replace deprecated `@print` usage with `@deliveryTarget` and bind controlled values in a subject scheme map where needed.
3. If using the Learning and Training specializations and migrating to `learningInteractionBase2Domain` / `learning2Domain` for multi-paragraph questions, answers, and feedback, update custom shells to integrate the new domains and rename legacy `lc*` interaction elements to their `lc*2` equivalents (for example, `lcQuestion` to `lcQuestion2`, `lcSingleSelect` to `lcSingleSelect2`) before removing the old domains from shells.
4. Validate all topics, maps, and grammars against DITA 1.3 and verify that key resolution, filtering, and output semantics remain unchanged.

## Preview

No preview line is tracked. As checked on 2026-12-10, `https://docs.oasis-open.org/dita/dita/` publishes only `v1.3/` and `https://docs.oasis-open.org/dita/dita/v2.0/` returns HTTP 404.
