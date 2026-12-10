# Requirements from the pinned text

Normative and conformance requirements extracted from the pinned OASIS DocBook specifications, checked 2026-12-10. Apply the sections that match the target version and role.

## DocBook 5.2 (current)

Source: `https://docs.oasis-open.org/docbook/docbook/v5.2/os/docbook-v5.2-os.html` (OASIS Standard, 06 February 2024).

- **Front matter (Additional artifacts / Machine-readable precedence).** Normative Computer Language Definitions are provided as separate plain-text files (`rng/`, `sch/`, `catalog.xml`, NVDL). If a discrepancy exists between a separate plain-text file and prose display content, the separate plain-text file prevails.
- **Front matter (Key words).** Normative key words (`shall`, `shall not`, `should`, `should not`, `may`, `may not`, `can`, `cannot`) are interpreted per Clause 7 of ISO/IEC Directives, Part 2.
- **§ 1 Introduction.** Starting with V5.0, DocBook is normatively available as a RELAX NG Schema (ISO/IEC 19757-2:2008) with additional Schematron assertions (ISO/IEC 19757-3:2006).
- **§ 2 The DocBook RELAX NG Schema.** Six schemas are included:
  - `docbook`: main DocBook V5.2 schema.
  - `docbookxi`: DocBook XInclude V5.2 schema.
  - `assembly`: DocBook Assembly V5.2 schema.
  - `assemblyxi`: DocBook Assembly XInclude V5.2 schema.
  - `dbits`: DocBook Internationalization Tag Set V5.2 schema.
  - `dbitsxi`: DocBook Internationalization Tag Set XInclude V5.2 schema.
- **§ 2.1 DocBook Assemblies.** Topics may be written with `topic` or hierarchical elements (`chapter`, `appendix`, `section`, etc.) and combined using the `assembly` schema. When processed, the assembly outline is filled in with external content to form a valid DocBook document.
- **§ 2.2 DocBook Internationalization Tag Set.** The `dbits` schema adds elements and attributes from the W3C ITS namespace (`http://www.w3.org/2005/11/its`) conforming to the W3C ITS 2.0 Recommendation.
- **§ 2.3 XInclude.** Each schema has an XInclude-enabled variant allowing replacement of many DocBook elements with `xinclude`. To ensure full DocBook conformance, the document **should** be processed to resolve all `xinclude` elements and then validated against the non-XInclude DocBook schema.
- **§ 2.4 Identifying DocBook Documents and Schemas.** RELAX NG does not provide a DTD-style document type declaration. For systems that use public identifiers (such as an informative DTD), the public identifier **should** be `-//OASIS//DTD DocBook V5.2//EN//XML`.
- **§ 3 Conformance.** "This specification normatively defines DocBook V5.2 with a RELAX NG grammar and a set of Schematron assertions. A conformant DocBook V5.2 document must be valid according to both the grammar and the assertions." Additional constraints and processing expectations are defined in _DocBook 5.2: The Definitive Guide_; a conformant document **should** respect those constraints and anticipate those processing expectations. Not all RELAX NG validators evaluate Schematron assertions.
- **Appendix B Security and Privacy Considerations.** Several DocBook elements may refer to arbitrary URIs; consider the security issues of RFC 2396, section 7.

## DocBook 5.1 (supported)

Source: `https://docs.oasis-open.org/docbook/docbook/v5.1/os/docbook-v5.1-os.html` (OASIS Standard, 22 November 2016).

- **Declared XML Namespaces.** `http://docbook.org/ns/docbook`.
- **§ 1.2 Terminology.** Key words (`must`, `must not`, `required`, `shall`, `shall not`, `should`, `should not`, `recommended`, `may`, `optional`) follow RFC 2119.
- **§ 2.1 Distribution.** Includes RELAX NG schemas (`docbook.rnc`, `assembly.rnc`, `dbits.rnc`, `docbookxi.rnc`), Schematron schemas (`docbook.sch`, `assembly.sch`, `docbookxi.sch`), `catalog.xml`, `docbook.nvdl`, and DocBook V4.x conversion tools.
- **§ 3 Identifying DocBook Documents and Schemas.** For systems that use public identifiers, the public identifier **should** be `-//OASIS//DTD DocBook V5.1//EN//XML`.
- **§ 4 Conformance.** "A conformant DocBook V5.1 document must be valid according to both the grammar and the assertions." Schema groups:
  - Plain DocBook and DocBook Assembly documents (normative).
  - DocBook + ITS 2.0 (`dbits`): allows authors to write valid DocBook documents satisfying ITS Conformance Type 1 as defined in W3C ITS 2.0.
  - DocBook + XInclude (`docbookxi`): non-normative authoring schema mixing DocBook and XInclude.

## DocBook 5.0 (legacy — read and upgrade from only)

Source: `https://docs.oasis-open.org/docbook/specs/docbook-5.0-spec-os.html` (OASIS Standard, 01 November 2009).

Core 5.x architectural rules first established in 5.0 and carried forward into 5.1 and 5.2:

- **Declared XML Namespace.** `http://docbook.org/ns/docbook`.
- **§ 2.1 Removing Legacy Elements.** Replaced `*info` with `info`, `authorblurb` with `personblurb`, `corp*`/`collabname` with `orgname`, `graphic*`/`mediaobjectco` with `mediaobject`/`inlinemediaobject`, `isbn`/`issn`/`pubsnumber` with `biblioid`, `lot*`/`toc*` with `tocdiv`, `ulink` with universal linking (`xlink:href`/`link`), and `sgmltag` with `tag`.
- **§ 2.3 Uniform Info Elements.** Uses a single `info` element name with context-specific RELAX NG patterns.
- **§ 2.4 Required Titles.** Titles are required on `article` and other large structures.
- **§ 2.5 Required Version.** A `version` attribute **must** be present on the document root element; mixing versions on descendant elements is explicitly allowed.
- **§ 2.6 Co-Constraints.** Enforces attribute co-constraints such as `class`/`otherclass` on `biblioid`.
- **§ 2.7 Improved HTML and CALS Table Support.** HTML tables and CALS tables are independently specified; mixing the two models is forbidden.
- **§ 2.8 Data Types.** Uses W3C XML Schema Part 2 datatypes (for example, `cols` on `tgroup` must be a positive integer).
- **§ 2.9 Universal Linking.** `linkend` (ID/IDREF) and `xlink:href` (URI) are available on almost all elements; extended links use `extendedlink`, `arc`, and `locator`.
- **§ 2.10 Improved Accessibility.** `alt` supports inline annotations and `annotation` supports block annotations.
- **§ 2.11 Simplified Table of Contents Markup.** Recursive `toc`/`tocdiv`/`tocentry` structure.
- **§ 2.12 Extra-Grammatical Constraints.** Schematron enforces rules not easily expressed in RELAX NG (such as requiring `version` on the root element).
- **§ 2.13 Customization.** Customize by extending named logical-grouping patterns (§ 2.13.1), redefining individual element patterns (`notAllowed` to remove, § 2.13.2), or redefining individual attribute-list patterns (`empty` to remove, § 2.13.3).
- **§ 3 Identifying DocBook Documents and Schemas.** Informative DTD public identifier for 5.0: `-//OASIS//DTD DocBook V5.0//EN//XML`.
- **§ 4 Conformance.** A conformant DocBook V5.0 document **must** be valid according to both the RELAX NG grammar and the Schematron assertions.
- **Appendix A The DocBook Media Type.** Registers MIME media type `application/docbook+xml` (§ A.1) with optional `charset` parameter, typical extension `.xml`, RFC 2396 § 7 URI security considerations, and XML fragment identifier notation per RFC 3023 / successors (§ A.2).
