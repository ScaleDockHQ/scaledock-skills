---
name: legalruleml
description: >-
  LegalRuleML 1.0: model legal norms and rules in XML/RDF. Covers LegalRuleML 1.0. Use when encoding statutes, regulations, contracts, or legal policies in OASIS LegalRuleML XML or RDF. Triggers: LegalRuleML, lrml, legal norms, defeasible rules, deontic logic, OASIS LegalRuleML.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# LegalRuleML

The OASIS LegalRuleML Core Specification Version 1.0 extends RuleML with formal XML and RDF constructs for legal norms, deontic operators, defeasibility, provenance, temporal parameters, and legal reasoning. With this skill the agent authors, validates, or transforms LegalRuleML-XML documents (Basic Dialect, Compact, or Normalized serializations) and RDF abstract syntax representations.

**Follow the workflow below step by step.** Every rule here comes from the pinned OASIS Standard in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: producer, validator, or consumer of LegalRuleML-XML (Basic Dialect, Compact, or Normalized serialization) and optionally LegalRuleML RDF graphs.
- Target version: LegalRuleML 1.0 (default). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill, re-read every URL in [Sources](#sources) and check the OASIS LegalRuleML TC index for a newer revision or version line.

## Invariants

1. **Namespaces** (§ 3.3). Use `http://docs.oasis-open.org/legalruleml/ns/v1.0/` for LegalRuleML elements, `http://docs.oasis-open.org/legalruleml/ns/mm/v1.0/` for the LegalRuleML metamodel, and `http://ruleml.org/spec` for RuleML elements (alongside XML and XML Schema namespaces where needed).
2. **Root element and schema validity** (§ 7 #1). A compliant LegalRuleML-XML file MUST be well-formed XML whose root is `<lrml:LegalRuleML>` and MUST validate against at least one official schema: `xsd-schema/basic/lrml-basic.xsd` (Basic Dialect), `xsd-schema/compact/lrml-compact.xsd` and/or `relaxng/lrml-compact.rnc` (Compact), or `xsd-schema/normal/lrml-normal.xsd` and/or `relaxng/lrml-normal.rnc` (Normalized).
3. **Striped vs. compact serialization** (§ 3.8). In the normalized serialization, children of Node elements can only be edge elements (empty leaf edges or containing one Node element). In the compact serialization, only leaf edge elements in the LegalRuleML namespace are allowed, and RuleML elements MUST also be compactified by omitting tags for skippable RuleML edges (`ruleml:arg`, `ruleml:op`, `ruleml:torso`, `ruleml:left`, `ruleml:right`, `ruleml:formula`, `ruleml:declare`, `ruleml:weak`, `ruleml:strong`).
4. **Prefix mapping invariance** (§ 7 #2.1). Every conformance claim MUST hold for both the original document and the modified document after applying the Prefix mapping (`<lrml:Prefix>` CURIE expansion).
5. **Sequential `@index` on RuleML collection edges** (§ 7 #2.2). RuleML collection edges with `@index` attributes MUST have `@index` values agreeing with their position in the node set of sibling collection edges.
6. **RFC 3987 IRI conformance** (§ 7 #2.3). IRIs occurring as attribute values—whether written as an IRI or expanded from a CURIE via prefix mapping—are REQUIRED to be fully conformant to RFC 3987.
7. **Document-wide unique `@key` values** (§ 7 #2.4). Every `@key` on LegalRuleML and RuleML elements MUST have a value (after deleting the leading colon on `@key` within RuleML elements) that is unique within the document.
8. **RDF abstract syntax constraints** (§ 7 #2.5, § 7 #3). Triples whose properties correspond to skippable edges in the concrete syntax MUST NOT be reified with `@rdf:id`, and the RDF graph MUST be RDFS-entailed by the graph produced by applying the normative XSLT (`xslt/lrml-rdf/triplifyMerger-ids.xsl`) to a LegalRuleML-XML manifestation.

## Workflow

1. **Pick the version and serialization.** Use LegalRuleML 1.0 and choose Basic Dialect, Compact, or Normalized serialization (and optional RDF output) based on the consumer.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version (`legalruleml-1.0`) and serialization profile are recorded.
2. **Apply the pinned requirements.** Author or inspect the `<lrml:LegalRuleML>` document (prefixes, metadata, associations, contexts, alternatives, statements) and verify every schema and non-schema compliance rule in [`references/requirements.md`](references/requirements.md).
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Each applicable normative requirement from § 1.1, § 3.3, § 3.8, and § 7 is satisfied or recorded as out of scope for the role.
3. **Upgrade** (only when asked). Check [`references/versions.md`](references/versions.md) for any newer line before migrating.
   -> [`references/versions.md`](references/versions.md)
   ✓ Confirmed LegalRuleML 1.0 is the sole released OASIS Standard line.

## Verify before done

- [ ] The root element is `<lrml:LegalRuleML>` using `http://docs.oasis-open.org/legalruleml/ns/v1.0/` and `http://ruleml.org/spec` (§ 3.3, § 7 #1).
- [ ] The XML validates against the chosen LegalRuleML 1.0 XSD and/or Relax NG schema both before and after Prefix mapping (§ 7 #1, § 7 #2.1).
- [ ] All `@key` values are document-wide unique (ignoring a leading colon on RuleML `@key`), `@index` values match sibling positions, and all attribute IRIs/expanded CURIEs conform to RFC 3987 (§ 7 #2.2–#2.4).
- [ ] If emitting Compact serialization, all skippable LegalRuleML and RuleML edge tags are omitted (§ 3.8).
- [ ] If emitting RDF, no skippable-edge triples are reified with `@rdf:id` and the graph is RDFS-entailed by the normative XSLT output (§ 7 #2.5, § 7 #3).

## Reference index

- **`references/versions.md`**: version line table, status, and upgrade notes for `legalruleml-1.0`. Load for steps 1 and 3.
- **`references/requirements.md`**: normative vocabulary, namespace, serialization, and conformance rules quoted from the pinned specification. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [LegalRuleML Core Specification Version 1.0](https://docs.oasis-open.org/legalruleml/legalruleml-core-spec/v1.0/os/legalruleml-core-spec-v1.0-os.html): OASIS Standard, LegalRuleML Core Specification Version 1.0 (OASIS Standard, 30 August 2021), checked 2026-12-10.
