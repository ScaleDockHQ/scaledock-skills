---
name: dita
description: >-
  DITA 1.3: author, validate and process OASIS DITA XML topics, maps, keys, conrefs and specializations. Covers DITA 1.3 (Part 0 Overview, Part 1 Base Edition, Errata 02). Use when authoring, validating, specializing or processing DITA documents and processors. Triggers: DITA, Darwin Information Typing Architecture, ditamap, conref, keyref, keyscope, DITAVAL, OASIS DITA.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# DITA

Darwin Information Typing Architecture (DITA) is an OASIS XML specification defining topic-oriented document types, maps, indirect addressing, content reuse, conditional processing, specialization, and constraints. With this skill the agent authors, validates, specializes, or processes conforming DITA 1.3 documents, grammars, and processors.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: document author, grammar/specialization architect, final-form output processor, or editing/CCMS processor.
- Target version: DITA 1.3 (default, OASIS Standard with Errata 02). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS DITA directory for a newer revision or version line, and update the pins.

## Invariants

1. **Conforming DITA documents** (Part 1 § 4.2). A document must be well-formed XML whose elements are DITA elements or non-DITA elements contained within `<foreign>` or `<unknown>`, conforming to all DITA content and attribute rules; any non-DITA-conforming grammar files MUST NOT impede processor handling.
2. **Topic identity and title** (Part 1 § 2.2.1.6, § 2.3.1). Every `<topic>` MUST have a title and an `@id` of XML type `ID` unique within the XML document. Sub-topic `@id` values are `NMTOKEN` and must be unique within their nearest-ancestor topic; within a map, duplicate `@id` references MUST resolve to the first matching element in document order.
3. **RELAX NG is the normative grammar** (Part 0 § 1.1, Part 1 § 2.6.2). While DITA grammars are published in RELAX NG, DTD, and XSD, the RELAX NG XML syntax grammars are normative if there is any discrepancy.
4. **Key scopes and fallback addressing** (Part 1 § 2.3.4.2, § 2.3.4.6). The root element of a root map always defines a key scope. When `@keyref` and `@href` (or `@conkeyref` and `@conref`) are both present and the key is undefined, the `@href` (or `@conref`) value MUST be used as a fallback. When a topic's key references resolve differently across key scopes, processors MUST produce separate resolved copies for each distinct binding set.
5. **Conref domain compatibility** (Part 1 § 2.4.2.2). Except where allowed by weak constraints, a conref processor MUST NOT permit resolution of a reuse relationship that could be rendered invalid under the rules of either the reused or reusing document type.
6. **Conditional processing and filtering** (Part 1 § 2.4.3.2, Errata 02 § 2.1). Unspecified DITAVAL values default to `include`. Attribute groups consist of a name followed by a parenthetical group of zero or more space-delimited string values. A group excludes only if every token in it evaluates to `exclude`; an attribute excludes if any group evaluates to `exclude`; an element is excluded if any single conditional attribute evaluates to `exclude`.
7. **Specialization `@class` and `@domains` rules** (Part 1 § 2.5.3.4, § 2.5.3.6, § 2.5.3.7). DITA elements are never in a namespace (only `@DITAArchVersion` is in a DITA namespace). `@class` starts with `-` (structural) or `+` (domain), lists `module/type` tokens from most general to most specific, ends with a trailing space, and MUST be declared with a non-fixed default value. Each domain and constraint module MUST contribute to `@domains` (and each constraint integrated into a document type MUST be declared in `@domains`, § 2.5.5.2).
8. **Processor conformance** (Part 1 § 4.1, § 4.3). Conforming implementations MUST include a conformance statement naming the supported DITA version and feature set. Final-form output processors MUST implement address resolution and conref resolution, and SHOULD implement filtering. Editing and storage processors MUST allow creating and storing DITA documents that use all DITA features.

## Workflow

1. **Pick the version.** Target DITA 1.3 (with Errata 02) by default. Check whether existing content is being migrated from DITA 1.2.
   -> [`references/versions.md`](references/versions.md)
   ✓ The target version is recorded as DITA 1.3.
2. **Apply the normative requirements.** Walk the role-relevant sections in [`references/requirements.md`](references/requirements.md) covering document conformance, addressing, keys, conrefs, filtering, specialization, constraints, and processor expectations.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Each applicable requirement is satisfied and verified against its cited section.
3. **Upgrade** (only when asked). Follow the DITA 1.2 to DITA 1.3 migration steps (learning2 domains, `@deliveryTarget`, grouped conditional attributes, key scopes, and RELAX NG shells).
   -> [`references/versions.md`](references/versions.md)
   ✓ The upgraded topics, maps, and shells validate against DITA 1.3 grammars with semantics preserved.

## Verify before done

- [ ] Every DITA document is well-formed XML with valid `@id`, `@class`, and `@domains` values (Part 1 § 4.2).
- [ ] URI references use valid URL syntax (no Windows backslashes) and DITA fragment syntax (`#topicid/elementid`, `#mapId`, or `#.` inside topics only) (Part 1 § 2.3.3).
- [ ] Key definitions, key scopes, conrefs, and DITAVAL filtering follow every applicable rule in [`references/requirements.md`](references/requirements.md).
- [ ] Grammar shells and specializations validate against the normative RELAX NG rules (Part 1 § 2.5, § 2.6.2) and incorporate Errata 02 clarifications.

## Reference index

- **`references/versions.md`**: DITA 1.3 version status, Errata 02 summary, what changed from DITA 1.2, migration steps, and preview status. Load for steps 1 and 3.
- **`references/requirements.md`**: normative requirements from the pinned DITA 1.3 Part 0, Part 1 Base Edition, and Errata 02 texts with section numbers. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [DITA Version 1.3 Part 0: Overview](https://docs.oasis-open.org/dita/dita/v1.3/os/part0-overview/dita-v1.3-os-part0-overview.html): OASIS Standard, 17 December 2015, checked 2026-12-10.
- [DITA Version 1.3 Part 1: Base Edition](https://docs.oasis-open.org/dita/dita/v1.3/os/part1-base/dita-v1.3-os-part1-base.html): OASIS Standard, 17 December 2015, checked 2026-12-10.
- [DITA Version 1.3 Errata 02](https://docs.oasis-open.org/dita/dita/v1.3/errata02/os/dita-v1.3-errata02-os.html): OASIS Approved Errata, 19 June 2018, checked 2026-12-10.
