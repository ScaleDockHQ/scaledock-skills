# Requirements from the pinned specifications

Normative rules and conformance conditions extracted from the pinned OASIS NIEMOpen specifications (checked 2026-12-10). Cite the specification, section, and rule number when applying or auditing a requirement.

## NIEM Naming and Design Rules (NDR) Version 6.0

Source: https://docs.oasis-open.org/niemopen/ndr/v6.0/os/niem-ndr-v6.0-os.html

### Conformance targets (§ 6)

- **§ 6.1**: NDR 6.0 defines four conformance target families: **Namespace** (§§ 7–8, applying to both CMF and XSD), **Schema document** (§ 9, XSD only), **Model** (§ 10, CMF model file or XSD schema document set), and **Message** (§§ 11–13, message type/format, XML message, JSON message). NIEM does not define conformance for applications, systems, databases, or tools (§ 6).
- **§ 6.2**: XSD schema documents assert conformance targets via `{https://docs.oasis-open.org/niemopen/ns/specification/conformanceTargets/6.0/}conformanceTargets`; CMF `Namespace` objects assert them via `<ConformanceTargetURI>`.

### Model component naming (§ 7.1)

- **Rule 7-1 (§ 7.1)**: A namespace MUST NOT include two components with the same uncased name.
- **Rule 7-2 (§ 7.1.1)**: Class and Datatype components MUST have a name ending in `"Type"`; Property components MUST NOT.
- **Rule 7-3 (§ 7.1.1)**: A component MUST NOT have a name ending in `"Augmentation"`, `"AugmentationPoint"`, or `"AugmentationType"`.
- **Rule 7-4 (§ 7.1.1.1)**: An adapter class MUST have a name ending in `"AdapterType"`; all other components MUST NOT.
- **Rule 7-5 (§ 7.1.1.1)**: An association class MUST have a name ending in `"AssociationType"`; all other components MUST NOT.
- **Rule 7-6 (§ 7.1.1.1)**: A literal class with a literal property that has a code list datatype MUST have a name ending in `"CodeType"`; all other literal classes MUST NOT.
- **Rule 7-7 (§ 7.1.1.2)**: A component with a name ending in `"SimpleType"` MUST be a Datatype.
- **Rule 7-8 & Rule 7-9 (§ 7.1.1.2)**: A Datatype ending in `"CodeSimpleType"` MUST be a code list datatype; a code list datatype MUST end in `"CodeType"` or `"CodeSimpleType"` and all other Datatype components MUST NOT.
- **Rule 7-10 (§ 7.1.1.3)**: A Property with `AbstractIndicator` = `true` SHOULD end in `"Abstract"` or `"Representation"`; all other components SHOULD NOT.
- **Rule 7-11 (§ 7.1.1.3)**: A Property with an association class MUST end in `"Association"`; all other components MUST NOT.
- **Rule 7-12 (§ 7.1.1.3)**: A Property with a Class or Datatype representing a code list MUST end in `"Code"`; all other components MUST NOT.
- **Rule 7-13 (§ 7.1.1.3)**: The literal property of a literal class (CMF) MUST end in `"Literal"`; all other components MUST NOT.
- **Rule 7-14 (§ 7.1.1.3)**: A reference attribute property MUST end in `"Ref"`; all other components MUST NOT.
- **Rule 7-15 (§ 7.1.2, Manual)**: Component names MUST use English words in prevalent U.S. spelling (OED), except as otherwise provided.
- **Rule 7-16 (§ 7.1.2)**: Component names MUST consist solely of `A-Z`, `a-z`, `0-9`, `_`, `-`, and `.`.
- **Rule 7-17, Rule 7-18, Rule 7-19 (§ 7.1.2)**: Component names MUST use camel case; an attribute property MUST begin with a lowercase character; all other model components MUST begin with an uppercase character.

### Namespaces (§ 8)

- **Rule 8-1 & Rule 8-2 (§ 8.1)**: A namespace MUST have an identifier matching RFC 3986 `<absolute-URI>` (`NamespaceURI` in CMF, `@targetNamespace` in XSD) and MUST be a URI owned by the namespace author (Manual).
- **Rule 8-3, Rule 8-4, Rule 8-5 (§ 8.1)**: Non-URN namespace identifiers SHOULD end in `/`; URLs SHOULD end in `/version/` and URNs in `:version`; the version identifier SHOULD follow SemVer (Manual).
- **Rule 8-6, Rule 8-7, Rule 8-8 (§ 8.1)**: A namespace MUST have a defined prefix matching XML Namespaces `<NCName>`, a non-empty version (`@version`), and a well-formed RFC 4646 default language tag (`@xml:lang`).
- **Rule 8-9 (§ 8.2)**: A reference namespace MUST assert `https://docs.oasis-open.org/niemopen/ns/specification/NDR/6.0/#ReferenceSchemaDocument`; all other namespaces MUST NOT.
- **Rule 8-10 (§ 8.2)**: A reference namespace MUST NOT contain `AnyPropertyAssociation` (CMF) or `xs:any`/`xs:anyAttribute` (XSD).
- **Rule 8-11 & Rule 8-14 (§§ 8.2–8.3)**: If a Class/ObjectProperty (CMF) or type/element (XSD) in a reference or extension namespace specifies `ReferenceCode` / `@appinfo:referenceCode`, its value MUST be `ANY`.
- **Rule 8-12 (§ 8.2)**: Every component used in a reference namespace MUST be defined in a reference namespace.
- **Rule 8-13 (§ 8.3)**: An extension namespace MUST assert `https://docs.oasis-open.org/niemopen/ns/specification/NDR/6.0/#ExtensionSchemaDocument`; all other namespaces MUST NOT.
- **Rule 8-15 (§ 8.4)**: A subset namespace MUST assert `https://docs.oasis-open.org/niemopen/ns/specification/NDR/6.0/#SubsetSchemaDocument`.
- **Rule 8-16 to Rule 8-19 (§ 8.4, Subset rule, Manual)**: A reference or extension namespace with the same identifier MUST exist; a subset namespace MUST NOT extend the valid range of a component, MUST NOT add components other than augmentation properties, and MUST NOT alter component data definitions.

### Schema documents (§ 9)

- **Rule 9-1 & Rule 9-2 (§ 9)**: A conforming schema document MUST be a conformant document per CTAS 3.0, and the document element—and only the document element—MUST own `{https://docs.oasis-open.org/niemopen/ns/specification/conformanceTargets/6.0/}conformanceTargets`.
- **Rule 9-3 & Rule 9-4 (§ 9.1)**: The XSD representation of a namespace MUST be an XML Schema document whose document element is `xs:schema`.
- **Rule 9-5 (§ 9.1)**: A schema document MUST NOT contain `xs:notation`, `xs:all`, `xs:unique`, `xs:key`, `xs:keyref`, or `xs:group`.
- **Rule 9-6 to Rule 9-9 (§ 9.1)**: Forbidden XSD types:
  - `@base` MUST NOT be `xs:ID`, `xs:IDREF`, `xs:IDREFS`, `xs:anyType`, `xs:anySimpleType`, or `xs:NOTATION`.
  - `@itemType` MUST NOT be `xs:ID`, `xs:IDREF`, `xs:anySimpleType`, or `xs:ENTITY`.
  - `@memberTypes` MUST NOT include `xs:ID`, `xs:IDREF`, `xs:IDREFS`, `xs:anySimpleType`, `xs:ENTITY`, or `xs:ENTITIES`.
  - `@type` MUST NOT be `xs:ID`, `xs:IDREF`, `xs:anySimpleType`, `xs:ENTITY`, or `xs:ENTITIES` (and `xs:IDREFS` is restricted to reference attribute properties).
- **Rule 9-10 (§ 9.1)**: A complex type definition MUST NOT have mixed content.
- **Rule 9-11 & Rule 9-12 (§ 9.1)**: A complex type definition MUST have an explicit `xs:complexContent` or `xs:simpleContent` child element, and the base type of a complex type with complex content MUST have complex content.
- **Rule 9-13 (§ 9.1)**: An untyped element or an element of type `xs:anySimpleType` MUST be abstract.

### Models and schema document sets (§ 10)

- **Rule 10-1 (§ 10)**: Every namespace in a model MUST be a conforming namespace (reference, extension, or subset), an external namespace, the `structures` namespace, the XML namespace (`http://www.w3.org/XML/1998/namespace`), or the XSD namespace (`http://www.w3.org/2001/XMLSchema`).
- **Rule 10-2 & Rule 10-3 (§§ 10, 10.1)**: A model MUST NOT contain two namespaces with the same prefix or two namespaces with the same identifier.
- **Rule 10-4 (§ 10.2)**: A schema document set MUST be assembled transitively from initial schema documents by following every `<xs:import>`.
- **Rule 10-5 & Rule 10-6 (§ 10.2)**: Members of a schema document set MUST NOT contain two `xs:import` elements with the same `namespace` pointing to different schema documents or having different `appinfo:externalImportIndicator` values.
- **Rule 10-7 (§ 10.2)**: There MUST be a one-to-one match between namespace prefix and namespace URI across all members of a schema document set.
- **Rule 10-8 (§ 10.2)**: A schema document set MUST be complete—containing the definition of every schema component referenced anywhere in the set.
- **Rule 10-9 (§ 10.2)**: A schema document set MUST include the `structures` namespace exactly as defined in NDR 6.0 Appendix B.

### Message types, XML messages, and JSON messages (§§ 11–13)

- **Rule 11-1 & Rule 11-2 (§ 11)**: A message type MUST declare the initial property of conforming messages; the schema for a message format MUST validate exactly those messages that conform to the message type (Manual).
- **Rule 12-1 & Rule 12-2 (§ 12)**: An XML message MUST contain one instance of the initial message property element (with all message content as its descendants) and MUST be schema-valid against the message type's schema document set.
- **Rule 12-3 (§ 12)**: An XML message MUST NOT contain an attribute that is schema-valid only via an `xs:anyAttribute` wildcard in the `structures` namespace.
- **Rule 12-4 to Rule 12-7 (§ 12)**: Reference attributes must obey effective `referenceCode`:
  - `structures:id` MUST NOT appear when effective `referenceCode` is `NONE`.
  - `structures:ref` MUST NOT appear when effective `referenceCode` is `ANYURI`, `RELURI`, or `NONE`.
  - `structures:uri` MUST NOT appear when effective `referenceCode` is `IDREF` or `NONE`.
  - An element MUST NOT carry more than one of `structures:id`, `structures:ref`, or `structures:uri`.
- **Rule 12-8 to Rule 12-10 (§ 12)**: Every `structures:ref` MUST match a `structures:id` in the same XML message within the same validation root, and the target element's type MUST be validly derived from the referencing element's type.
- **Rule 12-11 (§ 12)**: The target of a reference attribute property MUST have a type whose QName is the property's QName with capitalized local part and trailing `"Ref"` replaced by `"Type"` (or a derived type).
- **Rule 12-12 (§ 12)**: Any attribute of or derived from `xs:anyURI` MUST satisfy RFC 3986 `<URI-reference>`.
- **Rule 12-13 (§ 12)**: An element MUST NOT contain two instances of the same augmentation element (consolidate properties into a single augmentation element).
- **Rule 12-14 (§ 12)**: An element with `xsi:nil="true"` MUST have `structures:ref` or `structures:uri`.
- **Rule 12-15 (§ 12)**: Descendants of the message object element MUST NOT carry `xml:base`.
- **Rule 13-1 to Rule 13-3 (§ 13)**: A JSON message MUST be an RFC 8259 JSON `<object>`, MUST conform to JSON-LD, and MUST be valid against its message format's JSON Schema.
- **Rule 13-4 (§ 13)**: A JSON message MUST have an embedded, remote (absolute URI), or HTTP-header `@context` mapping every namespace prefix in the message model to its namespace URI.
- **Rule 13-5 (§ 13)**: Every key in a JSON object MUST be a JSON-LD keyword or a term expanding to the URI of a property in the message model.
- **Rule 13-6 to Rule 13-8 (§ 13)**: Two JSON objects sharing an `@id` MUST represent the same message object and MUST have the same class or a common class ancestor; a JSON object for a property with effective `referenceCode` `NONE` MUST NOT contain `@id`.

## NIEM Model Version 6.0

Source: https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/niem-model-v6.0-ps02.html

### Model structure (§ 2.1)

- Namespaces are organized by governance into **NIEM Core** (§ 2.1.1), **Domains** (§ 2.1.2), **Codes** (§ 2.1.3), **Adapters** (§ 2.1.4), **Auxiliary** (§ 2.1.5), **External** (§ 2.1.6), and **Utility** (§ 2.1.7). External standard properties are wrapped by NIEM adapter types to avoid NDR conformance violations (§§ 2.1.4, 2.1.6).

### Model conformance conditions (§ 3)

An implementation conforms to NIEM Model Version 6.0 only if it satisfies all six conditions in § 3:

1. **Subset requirement**: Every XML Schema document whose target namespace equals a NIEM Model reference schema target namespace MUST be a subset of that reference schema (every instance valid against the subset is valid against the reference schema).
2. **Import requirement**: Every XML Schema document referencing a component with a namespace and local name matching a reference schema component MUST import that reference schema or a subset of it.
3. **XML validity requirement**: In every XML document produced, every element and attribute in a reference schema target namespace MUST be valid against that reference schema.
4. **XML semantic requirement**: In every XML document produced, the content of every element and attribute in a reference schema target namespace MUST have a meaning consistent with the business semantics defined in the reference schema.
5. **Consistent component use**: Every reference schema component used MUST be used consistently with its structural definition and business semantics.
6. **Mandatory reuse / no needless duplication**: If a reference schema component matches the required business semantics, the implementation MUST use it (directly or as a base for derived components) and MUST NOT needlessly duplicate its business semantics (applies even to non-XML implementations).
7. **JSON and other serializations**: An implementation MAY use reference schema structure and semantics in JSON (or other serializations); the XML equivalent of every such message component MUST satisfy conditions 3 and 4 above (generating the XML is not required, only that it would conform).

## Conformance Targets Attribute Specification (CTAS) Version 3.0

Source: https://docs.oasis-open.org/niemopen/ctas/v3.0/ps01/ctas-v3.0-ps01.html

### Syntactic conformance (§ 3.3)

- **Rule 3-1 (§ 3.3)**: A conformant document MUST be an XML document.
- **Rule 3-2 (§ 3.3)**: Every occurrence of `{http://release.niem.gov/niem/conformanceTargets/3.0/}conformanceTargets` MUST be locally schema-valid to the schema in Appendix B (`xs:list` of `xs:anyURI`).
- **Rule 3-3 (§ 3.3)**: A conformant document MUST NOT contain any element or attribute in namespace `http://release.niem.gov/niem/conformanceTargets/3.0/` other than `conformanceTargets`.
- **Rule 3-4 (§ 3.3)**: A conformant document MUST NOT contain an `xsi:type` attribute whose value has namespace `http://release.niem.gov/niem/conformanceTargets/3.0/`.
- **Rule 3-5 (§ 3.3)**: Each item in `ct:conformanceTargets` MUST be an absolute IRI reference (RFC 3987).
- **Rule 3-6 (§ 3.3)**: A conformant document MAY contain any number of `ct:conformanceTargets` attributes (only the first in document order is effective).

### Semantics and validator behavior (§ 4)

- **Effective conformance targets attribute (§ 4)**: The first occurrence of `ct:conformanceTargets` in document order establishes the document's conformance claims; each IRI item in it is an **effective conformance target identifier**.
- **Suggested validator behavior (§ 4.1, non-normative)**: Treat the attribute as an unordered set of hints, inspect only the effective (first) occurrence, validate only against known conformance target IRIs, and ignore unknown IRIs.
- **Namespace prefix independence (§ 2.2)**: Namespace prefixes (such as `ct`) are immaterial to conformance; matching is by expanded namespace URI and local name.
