---
name: niem
description: >-
  NIEM 6.0: model and validate NIEMOpen XML and JSON-LD exchanges, schemas, and conformance targets. Covers NIEM NDR 6.0, NIEM Model 6.0, and CTAS 3.0. Use when authoring or validating NIEM schemas, subsets, extensions, CMF models, XML or JSON-LD messages, or conformance target assertions. Triggers: NIEM, NIEMOpen, NDR 6.0, NIEM Model, CTAS, conformanceTargets, IEPD, CMF.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# NIEM

The OASIS NIEMOpen Open Project publishes the National Information Exchange Model (NIEM) framework for scalable, reusable machine-to-machine data exchange across public and private sectors. With this skill the agent authors, subsets, extends, and validates NIEM models, XML Schema documents, XML and JSON-LD messages, and conformance target assertions against NIEM NDR 6.0, NIEM Model 6.0, and CTAS 3.0.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section and rule number it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: model designer, schema author, message producer, or message/schema validator.
- Artifact kind: namespace (reference, extension, or subset), XSD schema document or schema document set, CMF model file, XML message, or JSON-LD message.
- Target version: NIEM NDR 6.0 (default), NIEM Model 6.0 (default), and CTAS 3.0 (default). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revisions in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS NIEMOpen index for a newer revision or version line, and update the pins.

## Invariants

Every implementation must satisfy these requirements from the pinned OASIS NIEMOpen specifications:

1. **Component naming and casing** (NIEM NDR 6.0 § 7.1, Rules 7-1, 7-2, 7-3, 7-16 to 7-19). A namespace MUST NOT include two components with the same uncased name; Class and Datatype names MUST end in `Type` and Property names MUST NOT; no component name may end in `Augmentation`, `AugmentationPoint`, or `AugmentationType`; attribute properties MUST start with a lowercase letter and all other components with an uppercase letter in camelCase.
2. **Namespace identity and conformance targets** (NIEM NDR 6.0 §§ 8.1–8.4, Rules 8-1, 8-6 to 8-9, 8-13, 8-15). Every conforming namespace MUST have an absolute-URI identifier owned by the author, an `<NCName>` prefix, a non-empty version, a valid RFC 4646 default language, and the exact NDR 6.0 conformance target IRI for its kind (`#ReferenceSchemaDocument`, `#ExtensionSchemaDocument`, or `#SubsetSchemaDocument`).
3. **Subset rule and NIEM Model reuse** (NIEM NDR 6.0 § 8.4, Rules 8-17 to 8-19; NIEM Model 6.0 § 3). Any schema document sharing a target namespace with a NIEM Model 6.0 reference schema MUST be a subset of it; an implementation MUST reuse matching NIEM Model components without changing their business semantics and MUST NOT needlessly duplicate them.
4. **NIEM XSD profile and CTAS assertions** (NIEM NDR 6.0 § 9, Rules 9-1 to 9-13; CTAS 3.0 § 3.3, Rules 3-1 to 3-6). Conforming schema documents MUST be valid XML Schema documents with `xs:schema` as the document element, carry `ct:conformanceTargets` only on the document element with absolute IRI references, forbid `xs:notation`, `xs:all`, `xs:unique`, `xs:key`, `xs:keyref`, `xs:group`, forbid mixed content, and require explicit `xs:complexContent` or `xs:simpleContent` on every complex type.
5. **Complete, unambiguous schema document sets** (NIEM NDR 6.0 § 10, Rules 10-1 to 10-9). A model MUST maintain a one-to-one mapping between namespace prefix and namespace URI, MUST NOT contain conflicting `xs:import` targets or `appinfo:externalImportIndicator` values, MUST be complete with no unresolved references, and MUST include the NDR 6.0 `structures` namespace unmodified.
6. **Type-safe XML message validity and references** (NIEM NDR 6.0 § 12, Rules 12-1 to 12-15; NIEM Model 6.0 § 3). An XML message MUST be schema-valid against its message format's schema document set, MUST NOT rely on `structures` `xs:anyAttribute` wildcards, MUST enforce effective `referenceCode` rules for `structures:id`/`ref`/`uri`, MUST ensure `structures:ref` targets a `structures:id` of a validly derived type, MUST consolidate duplicate augmentation elements, and MUST use `xsi:nil="true"` only with `structures:ref` or `structures:uri`.
7. **JSON-LD message conformance** (NIEM NDR 6.0 § 13, Rules 13-1 to 13-8; NIEM Model 6.0 § 3). A NIEM JSON message MUST be an RFC 8259 JSON `<object>` conforming to JSON-LD and its message format JSON Schema, MUST provide a `@context` mapping every model namespace prefix to its URI, MUST expand all non-keyword keys to model property URIs, MUST NOT emit `@id` when effective `referenceCode` is `NONE`, and MUST satisfy the NIEM Model XML-equivalence conformance conditions.
8. **CTAS effective attribute semantics** (CTAS 3.0 §§ 3.3, 4, Rules 3-2 to 3-5). A CTAS-conformant XML document MUST NOT use any element, attribute, or `xsi:type` from the CTAS namespace other than `ct:conformanceTargets`, MUST use only absolute IRI references as items, and treats only the first `ct:conformanceTargets` attribute in document order as effective.

## Workflow

1. **Pick the target versions.** Confirm NIEM NDR 6.0, NIEM Model 6.0, and CTAS 3.0 as the target lines, and note the CTAS namespace URI difference between standalone CTAS 3.0 and NDR 6.0 XSD assertions.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version lines and conformance target IRIs are recorded.
2. **Design or subset the model and namespaces.** Reuse existing NIEM Model 6.0 components before defining extension components, apply NDR 6.0 naming and namespace rules, and preserve the subset rule.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every component name, namespace metadata field, and subset constraint matches NDR 6.0 §§ 7–8 and NIEM Model 6.0 § 3.
3. **Author or validate XSD schemas and CTAS claims.** Apply the NIEM XSD profile, schema document set completeness rules, and `ct:conformanceTargets` placement rules.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Schema documents satisfy NDR 6.0 §§ 9–10 and CTAS 3.0 §§ 3–4.
4. **Author or validate XML or JSON-LD messages.** Check message root, schema validity, object references (`structures:id`/`ref`/`uri` or `@id`), augmentations, and JSON-LD `@context` mappings.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Messages satisfy NDR 6.0 §§ 11–13 and NIEM Model 6.0 § 3.

## Verify before done

- [ ] Every schema document carries the exact NDR 6.0 conformance target IRI (`#ReferenceSchemaDocument`, `#ExtensionSchemaDocument`, or `#SubsetSchemaDocument`) on `xs:schema` only.
- [ ] All component names follow NDR 6.0 § 7.1 suffixes (`Type`, `AdapterType`, `AssociationType`, `CodeType`, `CodeSimpleType`, `Association`, `Code`, `Ref`) and casing rules with no uncased collisions.
- [ ] Namespace prefixes map one-to-one to namespace URIs across the entire model and schema document set, and the schema document set is complete.
- [ ] XML messages validate against the message format schema without relying on `structures` `xs:anyAttribute`, duplicate augmentation elements, or invalid `structures:ref` targets.
- [ ] JSON messages are JSON-LD objects with a valid `@context`, JSON Schema validity, and valid `@id` usage.
- [ ] Every NIEM Model 6.0 component used matches its reference schema structure and business semantics, and no existing NIEM Model component is needlessly duplicated.

## Reference index

- **`references/versions.md`**: version lines (`niem-ndr-6.0`, `niem-model-6.0`, `ctas-3.0`), what changed in NIEM 6.0 from 5.x, and namespace/CTAS details. Load for step 1.
- **`references/requirements.md`**: normative rules and conformance requirements extracted with section and rule numbers from NIEM NDR 6.0, NIEM Model 6.0, and CTAS 3.0. Load for steps 2–4.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [NIEM Naming and Design Rules (NDR) Version 6.0](https://docs.oasis-open.org/niemopen/ndr/v6.0/os/niem-ndr-v6.0-os.html): OASIS Standard, Version 6.0 (05 December 2025), checked 2026-12-10.
- [NIEM Model Version 6.0](https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/niem-model-v6.0-ps02.html): OASIS Project Specification 02, Version 6.0 PS02 (10 March 2025), checked 2026-12-10.
- [Conformance Targets Attribute Specification (CTAS) Version 3.0](https://docs.oasis-open.org/niemopen/ctas/v3.0/ps01/ctas-v3.0-ps01.html): OASIS Project Specification 01, Version 3.0 PS01 (22 February 2023), checked 2026-12-10.
