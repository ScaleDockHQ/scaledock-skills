# Requirements from the pinned text

These rules and quotes were read from the pinned OASIS Standard on 2026-12-10. Apply the ones that match the role. Section numbers refer to the published specification.

## LegalRuleML 1.0

Source: https://docs.oasis-open.org/legalruleml/legalruleml-core-spec/v1.0/os/legalruleml-core-spec-v1.0-os.html

### Terminology and Namespaces

- **1.1 Terminology.** "The key words \"MUST\", \"MUST NOT\", \"REQUIRED\", \"SHALL\", \"SHALL NOT\", \"SHOULD\", \"SHOULD NOT\", \"RECOMMENDED\", \"MAY\", and \"OPTIONAL\" in this document are to be interpreted as described in [RFC2119]."
- **3.3 Namespaces.** The LegalRuleML namespace is `http://docs.oasis-open.org/legalruleml/ns/v1.0/`. The LegalRuleML metamodel namespace is `http://docs.oasis-open.org/legalruleml/ns/mm/v1.0/`. Other namespaces used in LegalRuleML documents are the RuleML namespace (`http://ruleml.org/spec`), the XML namespace (`http://www.w3.org/XML/1998/namespace`), and the XML Schema namespaces (`http://www.w3.org/2001/XMLSchema-instance` and `http://www.w3.org/2001/XMLSchema`).

### Serialization and Skippable Edges

- **3.8 Non-skippable Edges.** "In the LegalRuleML normalized serialization, the children of Node elements can only be edge elements. An edge element MAY be empty (called a leaf element) or it MAY contain one Node element. Together, these requirements give rise to a \"striped\" syntax."
- **3.8 Non-skippable Edges.** "In the LegalRuleML compact serialization, the only edge elements in the LegalRuleML namespace that are allowed are leaf edge elements. To obtain the compact serialization from a normalized serialization of a LegalRuleML document, first delete the tags for any LegalRuleML edge elements that have children."
- **3.8 Non-skippable Edges.** "Further, in the LegalRuleML compact serialization, the elements in the RuleML namespace MUST also be \"compactified\". To accomplish this, delete the tags of the following skippable edge elements in the RuleML namespace: `ruleml:arg`, `ruleml:op`, `ruleml:torso`, `ruleml:left`, `ruleml:right`, `ruleml:formula`, `ruleml:declare`, `ruleml:weak`, `ruleml:strong`."

### Conformance (#1: XML Schema and Relax NG Validity)

- **7 Conformance (#1).** "A XML file is compliant with the LegalRuleML specifications as a LegalRuleML-XML file if it is a well formed XML file whose root is `<lrml:LegalRuleML>` and it is valid against at least one XML LegalRuleML Schema:"
- **7 Conformance (#1.1 Basic Dialect XML File).** "As a Basic Dialect XML File, it MUST be valid against the LegalRuleML XSD Schema for the basic dialect of the compact serialization (`xsd-schema/basic/lrml-basic.xsd`)."
- **7 Conformance (#1.2 Compact XML File).** "2.1. the Compact XML File MUST be valid against the LegalRuleML XSD Schema for the compact serialization (`xsd-schema/compact/lrml-compact.xsd`) OR 2.2. the Compact XML File MUST be valid against the LegalRuleML RelaxNG schema for the compact serialization (`relaxng/lrml-compact.rnc`) OR 2.3. the Compact XML File MUST be valid against both schemas (`xsd-schema/compact/lrml-compact.xsd` and `relaxng/lrml-compact.rnc`)."
- **7 Conformance (#1.3 Normalized XML File).** "3.1. the Normalized XML File MUST be valid against the LegalRuleML XSD schema for the normal serialization (`xsd-schema/normal/lrml-normal.xsd`) OR 3.2. the Normalized XML File MUST be valid against the LegalRuleML RelaxNG schema for the normal serialization (`relaxng/lrml-normal.rnc`) OR 3.3. the Normalized XML File MUST be valid against both schemas (`xsd-schema/normal/lrml-normal.xsd` and `relaxng/lrml-normal.rnc`)."

### Conformance (#2: Conditions Enforced by Neither Relax NG nor XSD)

- **7 Conformance (#2.1).** "Every conformance claim under this section MUST hold for both the original document and the modified document after application of the Prefix mapping."
- **7 Conformance (#2.2).** "RuleML collection edges, i.e. those edges with `@index` attributes, MUST have values of `@index` in agreement with their position in the node set of sibling collection edges."
- **7 Conformance (#2.3).** "IRIs occurring as attribute values, whether originally expressed as an IRI or a CURIE, are REQUIRED to be fully conformant to [RFC 3987]. In the case of CURIEs, this restriction applies after expansion to an IRI according to the prefix."
- **7 Conformance (#2.4).** "Each occurrence within any LegalRuleML document of `@key` on LegalRuleML and RuleML elements MUST have a value (after deletion of the leading colon on values of `@key` within RuleML elements) that is unique within that document."
- **7 Conformance (#2.5).** "In the LegalRuleML RDF abstract syntax representation, triples whose properties correspond to skippable edges in the concrete syntax MUST NOT be reified with `@rdf:id`."

### Conformance (#3 and #4: RDF Entailment and Implementations)

- **7 Conformance (#3).** "The RDF graph MUST be RDFS-entailed by the graph that would be obtained if the normative ... XSLT were applied to the normative LegalRuleML XSLT (`xslt/lrml-rdf/triplifyMerger-ids.xsl`) to an LegalRuleML-XML file that is a manifestation of the LegalRuleML document."
- **7 Conformance (#4).** "An implementation conforms with LegalRuleML specifications if it handles Basic Dialect or Normal or Compact LegalRuleML-XML files that satisfy respectively conditions #1.1 or #1.2 or #1.3, and #2 and optionally RDF files that satisfy condition #3."
