---
name: dmlex
description: >-
  OASIS DMLex 1.0: model and serialize dictionaries and lexicographic resources across XML, JSON, RDF and relational databases. Covers DMLex 1.0 (OASIS Standard). Use when designing, validating or serializing lexicographic resources, dictionary entries, senses, crosslingual translations, controlled values, linking relations, inline annotations or etymology with DMLex. Triggers: DMLex, Data Model for Lexicography, LEXIDMA, lexicographicResource.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# DMLex

Data Model for Lexicography (DMLex) Version 1.0 is an OASIS Standard published by the OASIS Lexicographic Infrastructure Data Model and API (LEXIDMA) Technical Committee. It defines a serialization-independent abstract data model for dictionaries (lexicographic resources) with a required Core, five optional modules, and four normative serializations (XML, JSON, RDF, and relational databases).

**Follow the workflow below step by step.** Every rule here comes from the pinned specification in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: DMLex Creator, Writer, Modifier, Enricher, or general Agent (§ 1.4).
- Target serialization: XML (§ 5.1), JSON (§ 5.2), RDF (§ 5.3), or relational database (§ 5.4).
- Optional modules: Crosslingual (§ 4.1), Controlled Values (§ 4.2), Linking (§ 4.3), Annotation (§ 4.4), Etymology (§ 4.5).
- Target version: DMLex 1.0 (default). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS LEXIDMA TC page for a newer revision or version line, and update the pins.

## Invariants

1. **Conformant instances require a normative serialization** (§ 2). Conformant DMLex Instances MUST be well formed and valid instances according to one of the four normative DMLex Serialization Specifications (XML, JSON, RDF, or relational database); an instance cannot be conformant without conforming to a specific serialization.
2. **Non-recursive tree structure with single parents** (§ 1.3.3, § 1.3.4). Every object has at most one parent and can never be an ancestor of another object of the same type; subentries, subsenses, variants, and cross-references MUST be modelled as non-tree `relation` objects via the Linking Module (§ 4.3), not nested trees.
3. **Unique identifiers and `listingOrder` fallback** (§ 1.3.5). Properties marked UNIQUE must be unique (individually or as an ordered tuple) within their parent object type; when all unique properties are missing, `listingOrder` MUST be used to verify uniqueness.
4. **Custom extensions must not duplicate DMLex features** (§ 2). DMLex Instances MAY contain custom extensions only if they do not provide features or parts of features already provided by DMLex Core or any DMLex Module, and extensions MUST be serialized conformantly with the chosen serialization. Agents SHOULD preserve existing custom extensions when processing conformant instances.
5. **Same-serialization interoperability** (§ 2). A conformant DMLex application MUST accept DMLex Instances Created, Modified, or Enriched by another application in the same serialization when compliant with all relevant Processing Requirements; cross-serialization exchange is out of scope of DMLex 1.0.
6. **Core structure and normalised strings** (§ 1.3.2, § 3.3–§ 3.12). Every `lexicographicResource` requires a `langCode` (IETF language code); every `entry` requires a `headword` (normalised string: non-empty, no newlines, no leading/trailing whitespace, no ASCII whitespace run longer than one space); every `pronunciation` requires at least one of `soundFile` or `transcription`.
7. **Serialization-specific structural rules** (§ 5.1–§ 5.4). In XML, document elements MUST be `<lexicographicResource>`, `<entry>`, or an arbitrary root concatenating one of those types, and child elements MUST follow specification order except inline Annotation markers (§ 5.1, § 5.1.3). In JSON, files contain a `lexicographicResource`, an `entry`, or JSON Lines of one of those types, with plural keys for arrays (§ 5.2, § 5.2.1). In RDF, vocabulary terms live in `https://docs.oasis-open.org/lexidma/dmlex/v1.0/schemas/RDF/dmlex.ttl#` and map to OntoLex-Lemon (§ 5.3.1).
8. **Namespace and normative artifacts** (Front matter). The core and modules namespace is `http://docs.oasis-open.org/lexidma/ns/dmlex-1.0`. Where machine-readable schemas differ from prose narrative, the separate plain-text schema files prevail.

## Workflow

1. **Pick the version and serialization.** Confirm DMLex 1.0, the target serialization (XML, JSON, RDF, or relational database), and which optional modules apply.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version (DMLex 1.0), serialization, and module set are recorded.
2. **Apply the pinned requirements.** Walk [`references/requirements.md`](references/requirements.md) for Core object types, selected optional modules, fragment identification, and the chosen serialization's normative rules.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable requirement is satisfied or explicitly recorded as out of scope for the role.
3. **Validate structure, uniqueness, and extensions.** Confirm normalised string formatting, UNIQUE constraints, required properties, element/member naming, and that no custom extension duplicates a Core or Module feature.
   ✓ The output conforms to the chosen normative DMLex 1.0 serialization and passes its declarative validation schema.

## Verify before done

- [ ] The artifact targets DMLex 1.0 and uses one of the four normative serializations (XML, JSON, RDF, or relational database).
- [ ] Every required property and UNIQUE constraint in [`references/requirements.md`](references/requirements.md) holds for Core and any enabled modules.
- [ ] All normalised string values contain no newlines, no leading/trailing whitespace, and no repeated ASCII spaces.
- [ ] No custom extension duplicates features already defined by DMLex Core or any DMLex Module.
- [ ] XML child element order (§ 5.1.3), JSON singular/plural naming (§ 5.2.1), RDF namespace/OntoLex-Lemon alignment (§ 5.3.1), or SQL table/FK rules (§ 5.4) are respected for the chosen serialization.

## Reference index

- **`references/versions.md`**: DMLex version line status, revision pin, and upgrade/preview notes. Load for step 1.
- **`references/requirements.md`**: normative requirements from DMLex 1.0 organized by Conformance, Metamodel, Core, Optional Modules, and Required Serializations with section citations. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>` (for example `rdf`, `owl`, `language-tags`, `uri`, `json`).

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Data Model for Lexicography (DMLex) Version 1.0](https://docs.oasis-open.org/lexidma/dmlex/v1.0/os/dmlex-v1.0-os.html): OASIS Standard, DMLex 1.0 (29 April 2025), checked 2026-12-10.
