# Requirements from the pinned text

These normative requirements and rules were read from the pinned OASIS DITA 1.3 sources on 2026-12-10. Section numbers refer to the published OASIS HTML documents listed in [Sources](../SKILL.md#sources).

## DITA 1.3 Part 0: Overview

Source: https://docs.oasis-open.org/dita/dita/v1.3/os/part0-overview/dita-v1.3-os-part0-overview.html

- **§ 1 Introduction to DITA 1.3.** The Darwin Information Typing Architecture (DITA) specification defines a set of document types for authoring and organizing topic-oriented information, as well as a set of mechanisms for combining, extending, and constraining document types.
- **§ 1.1 About the DITA specification: Overview (Editions).** The DITA specification is delivered in three editions: Base edition (`topic`, `map`, and `subjectScheme` map), Technical content edition (adds `concept`, `task`, `reference`, machine industry task, troubleshooting, `bookmap`, glossaries, and classification map), and All-inclusive edition (adds learning and training specializations).
- **§ 1.1 About the DITA specification: Overview (XML grammar files).** DITA markup for vocabulary modules and document types is available in RELAX NG (RNG), XML DTD, and W3C XML Schema (XSD). While the files should define the same DITA elements, the RELAX NG grammars are normative if there is a discrepancy.
- **§ 1.1 About the DITA specification: Overview (DITA written specification).** Among the published written specification formats (XHTML, CHM, PDF, DITA source), the XHTML version is authoritative.

## DITA 1.3 Part 1: Base Edition

Source: https://docs.oasis-open.org/dita/dita/v1.3/os/part1-base/dita-v1.3-os-part1-base.html

### Terminology and Conformance

- **§ 1.2 Terminology.** The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" are to be interpreted as described in RFC 2119.
- **§ 4.1 Conformance of DITA implementations.** Conforming DITA implementations MUST include a conformance statement that gives the version of the DITA specification that is supported and either lists the supported DITA features or states that all features are supported except a specific list of unsupported features.
- **§ 4.1 Conformance of DITA implementations.** An implementation that does not include a particular optional feature MUST be prepared to interoperate with implementations that do include the feature (possibly with reduced functionality), and vice versa.
- **§ 4.2 Conformance of DITA documents.** A conforming DITA document meets all of the following criteria: (1) it is a well-formed XML document; (2) its elements are DITA elements or non-DITA elements contained within `<foreign>` or `<unknown>` elements; (3) its content conforms to all DITA requirements for element content and attribute values.
- **§ 4.2 Conformance of DITA documents.** If using non-DITA-conforming grammar files for conforming DITA documents, those grammar files MUST NOT be structured in a way that affects the ability of processors to process those documents.
- **§ 4.3 Conformance of DITA processors.** A DITA-aware processor MUST support at least one map or topic type, whether defined by the DITA standard or defined as a custom vocabulary module.
- **§ 4.3 Conformance of DITA processors.** For processors that produce final-form output, all features relevant to the type of processing performed MUST be implemented (except vocabulary-specific features); in particular, such processors MUST implement address resolution and content reference resolution, and SHOULD implement filtering.
- **§ 4.3 Conformance of DITA processors.** Processors that store, manage, or edit DITA documents MUST enable the creation or storage of DITA documents that use all DITA features, even if the processor is not aware of the DITA semantics for those features.

### Topics, Maps, IDs, and Addressing

- **§ 2.2.1.6 Topic structure.** All DITA topics must have an XML identifier (the `@id` attribute) and a title.
- **§ 2.3.1 ID attribute.** All values for `@id` must be XML name tokens. The `@id` attributes on `<topic>` and `<map>` elements are XML attribute type `ID` and must be unique within the containing XML document (`@id` is required on `<topic>` and optional on `<map>`).
- **§ 2.3.1 ID attribute.** Non-topic element `@id` values within topics are `NMTOKEN` and must be unique within the context of the nearest-ancestor topic. Within a map document, `@id` values for all elements SHOULD be unique; when two elements within a map share an `@id`, processors MUST resolve references to that ID to the first element with the given ID value in document order.
- **§ 2.3.3 URI-based (direct) addressing.** URI references that are URLs must conform to URL and URI rules; Windows paths containing a backslash (`\`) are not valid URLs. DITA processors MAY ignore query components (`?`) on URI references to DITA resources.
- **§ 2.3.3 URI-based (direct) addressing.** Fragment identifiers address DITA elements (`#topicid/elementid` for sub-topic elements, `#topicid` for topics, `#mapId` for map elements). The same-topic fragment identifier `.` (`#.`) MAY be used to address the containing topic, but cannot be used in URI references to elements within maps.

### Key-Based Addressing and Key Scopes

- **§ 2.3.4.1 Core concepts for working with keys.** A key definition is a `<topicref>` (or specialization) that binds one or more key names to zero or more resources (a URI-addressed resource via `@href`/`@keyref`, metadata attributes, or `<topicmeta>` content). A key definition with neither `@href`/`@keyref` nor `<topicmeta>` is still valid and resolvable, producing no link or transclusion.
- **§ 2.3.4.2 Key scopes.** A key scope is defined by a `<map>` or `<topicref>` specifying `@keyscope` (space-separated scope names). The root element of a root map always defines a key scope, even without `@keyscope`. If `@keyscope` is specified on both a map reference and the referenced submap's root element, only one key scope is created whose names are the union of both `@keyscope` values.
- **§ 2.3.4.6 Processing key references.** If both `@keyref` and `@href` are specified on an element, `@href` MUST be used as a fallback address when the key name is undefined. If both `@conkeyref` and `@conref` are specified, `@conref` MUST be used as a fallback when the key name is undefined.
- **§ 2.3.4.6 Processing key references.** Processors SHOULD perform conditional processing (filtering) before determining effective key definitions.
- **§ 2.3.4.6 Processing key references.** If a topic containing key references is reused in multiple key scopes within a root map such that its references resolve differently in each use context, processors MUST produce multiple copies of the source topic in resolved output for each distinct set of effective key definitions referenced by the topic.

### Content References (Conref) and Filtering

- **§ 2.4.2.2 Processing conrefs.** Except where allowed by weak constraints, a conref processor MUST NOT permit resolution of a reuse relationship that could be rendered invalid under the rules of either the reused or reusing content.
- **§ 2.4.2.2 Processing conrefs.** When pulling via conref, the referenced topic or map's `@domains` set must be the same as or a subset of the referencing document's `@domains` (reversed when pushing). Processors resolving conrefs SHOULD tolerate specializations of valid elements and generalize elements in the pushed or pulled fragment as needed.
- **§ 2.4.3.2 Filtering.** Values in conditional processing attributes not defined in a DITAVAL profile evaluate to `include` by default (unless overridden by the DITAVAL default). An empty attribute or one with only empty groups is treated as `include`. Within an attribute, each group (including the implicit group of ungrouped tokens) evaluates to `exclude` only if every token in the group evaluates to `exclude`; the attribute evaluates to `exclude` if any group evaluates to `exclude`; the element is excluded if any single conditional attribute evaluates to `exclude`.

### Specialization, Constraints, and Grammars

- **§ 2.5.3.4 Specialization rules for element types.** A specialized element type must declare a properly-formed `@class` attribute and have a content model, attribute set, and attribute value ranges that are the same as or a subset of its base element. DITA elements are never in a namespace; only `@DITAArchVersion` is in a DITA-defined namespace (descendants of `<foreign>` may be in any namespace).
- **§ 2.5.3.6 `@class` attribute rules and syntax.** `@class` values must begin with `-` (structural module) or `+` (domain module) followed by one or more spaces, a sequence of `modulename/typename` tokens ordered left-to-right from most general to most specialized (including intermediate modules), and at least one trailing space.
- **§ 2.5.3.6 `@class` attribute rules and syntax.** When declared in an XML grammar, `@class` MUST have a default value and MUST NOT be fixed (to support generalization round-tripping). A vocabulary module MUST NOT change `@class` for elements it merely reuses without specializing. Authors SHOULD NOT modify `@class`.
- **§ 2.5.3.7 `@domains` attribute rules and syntax.** Declared on the root element of each topic or map type. Each domain and constraint module MUST provide a value for `@domains`; each structural module SHOULD provide one and MUST do so if it depends on elements from a module outside its specialization ancestry.
- **§ 2.5.5.2 Constraint rules.** Each constraint integrated into a DITA document type MUST be declared in `@domains` for each integrated structural type. A constrained content model must be at least as restrictive as the unconstrained model. An element's content model and attributes may be constrained by only one constraint module; a domain module may be constrained by only one constraint module; each structural constraint module may constrain elements from only one vocabulary module.
- **§ 2.6.2 Normative versions of DITA grammar files.** The OASIS DITA Technical Committee uses RELAX NG XML syntax for the normative versions of the DITA XML grammar files.

## DITA 1.3 Errata 02

Source: https://docs.oasis-open.org/dita/dita/v1.3/errata02/os/dita-v1.3-errata02-os.html

- **§ 1 Introduction & § 2 Change list.** Errata 02 incorporates Errata 01 and Errata 02 corrections to DITA 1.3 across the written specification (§ 2.1), non-normative content models (§ 2.2), and grammar files (§ 2.3).
- **§ 2.1 Written specification (revising § 2.4.3.1 Conditional processing values and groups).** Groups in conditional processing attributes consist of a name immediately followed by a parenthetical group of zero or more space-delimited string values (revising "one or more" to "zero or more").
- **§ 2.1 Written specification (revising § 2.2.3.4 Processing controlled attribute values).** If `"therapist"` is flagged and `"novice-therapist"` is not explicitly flagged, processors automatically should flag `"novice-therapist"` since it is a type of therapist.
