# Requirements from the pinned specifications

Normative and structural requirements extracted from the pinned OASIS LegalDocML specifications on 2026-12-10. Section numbers refer to the published OASIS Standard documents listed in [Sources](../SKILL.md#sources).

## Akoma Ntoso Version 2.0. Part 2: Specifications of AKN 3.1

Source: https://docs.oasis-open.org/legaldocml/akn-core/v2.0/os/part2-specs/akn-core-v2.0-os-part2-specs.html

- **§ 1 Scope:** The XSD schema of Akoma Ntoso is the only mandatory and binding artifact.
- **§ 2.1 Key Words:** Key words `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`, `SHOULD`, `SHOULD NOT`, `RECOMMENDED`, `NOT RECOMMENDED`, `MAY`, and `OPTIONAL` are interpreted per BCP 14 (RFC 2119, RFC 8174) when in all capitals.
- **§ 4.1.9 Attribute `version` and new values:** The `version` attribute in `<akomaNtoso>` is fixed to `3.1`. `remark` accepts `source`; `status` accepts `informative`; `pos` accepts `between` and `fromTo`.
- **§ 4.1.1–4.1.8 & § 4.1.10 Schema additions in AKN 3.1:** Adds `hcontainer` elements (`crossHeading`, `interstitial`, `schedule`, `subschedule`, `mediaContainer`, `regulation`, `noteSection`, `annex`, `appendix`), judicial elements (`witness`, `court`, `judgmentSummary`), TOC elements (`tocNum`, `tocHeading`, `tocPointer`; `level` optional), HTML table elements (`colgroup`, `col`, `thead`, `tbody`, `tfoot` with `coreopt` attributes on `thead`/`tbody`/`tfoot`), metadata elements (`near`, `scope`), definition elements (`definitions`, `definition`, `definitionHead`, `definitionBody`, `defBody`, `@defines`), `foreignText`, calendar attributes (`calName`, `verbatim`), year-only `date` (`YYYY`), `@unit` on `quantity` (ISO/IEC 80000 for physical units, ISO 4217 for currencies), `@quote` on `def`/`term`, and `caption` inside `<table>` as a container.
- **§ 7 Conformance (Level 1):** An XML source is compliant with Akoma Ntoso specifications at Level 1 if the XML source is valid against the XML schema (`http://docs.oasis-open.org/legaldocml/ns/akn/3.1`).
- **§ 7 Conformance (Level 2):** An XML source is compliant at Level 2 if it is compliant at Level 1 AND:
  1. The values of `eId` and `wId` attributes follow the Akoma Ntoso Naming Convention (chapters 4 and 5);
  2. The values of `FRBRuri` and `FRBRthis` elements follow chapter 4 of Akoma Ntoso Naming Convention Version 1.0 or a functionally equivalent naming convention (FENC) as detailed in § 4.12;
  3. The values of `href` and `src` attributes in ALL elements (except `<a>`) follow chapters 4 and 5 of Akoma Ntoso Naming Convention Version 1.0 or a FENC as detailed in § 4.12.

## Akoma Ntoso Version 1.0. Part 1: XML Vocabulary & Part 2: Specifications

Sources:

- https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part1-vocabulary/akn-core-v1.0-os-part1-vocabulary.html
- https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part2-specs/akn-core-v1.0-os-part2-specs.html

- **Part 1 § 4.1.3 FRBR:** Legal resources are modeled at four IFLA FRBR levels: **Work** (abstract legal resource), **Expression** (specific version/language of the content), **Manifestation** (electronic or physical format such as XML or PDF), and **Item** (physical file copy).
- **Part 1 § 5.9 Metadata:** All metadata in `<meta>` is editorial and separate from document content. `<meta>` organizes sections for `identification`, `publication`, `classification`, `lifecycle`, `workflow`, `analysis`, `temporalData`, `references`, `notes`, `proprietary`, and `presentation`.
- **Part 1 § 5.14 / § 6 Foreign elements:** Elements from a foreign namespace MUST NOT be used where a corresponding Akoma Ntoso element exists.
- **Part 1 § 6.1 Document types:** Akoma Ntoso defines seven main document structures: Collection Structure (`documentCollection`, `amendmentList`, `officialGazette`), Hierarchical Structure (`act`, `bill`), Debate Structure (`debate`, `debateReport`), Amendment Structure (`amendment`), Judgment Structure (`judgment`), Open Structure (`doc`, `statement`), and Portion Structure (`portion`).
- **Part 1 § 8 / Part 2 § 3 Conformance:** Level 1 requires validity against the v1.0 XML schema (`http://docs.oasis-open.org/legaldocml/ns/akn/3.0`). Level 2 requires Level 1 plus Naming Convention compliance for `eId`/`wId`, `FRBRuri`/`FRBRthis`, and `href`/`src` (except `<a>`), or a FENC per NC v1.0 § 4.12.

## Akoma Ntoso Naming Convention Version 1.0

Source: https://docs.oasis-open.org/legaldocml/akn-nc/v1.0/os/akn-nc-v1.0-os.html

- **§ 1.4 Status:** When `MUST` is used in the Naming Convention text, it means "in order to conform to Level 2".
- **§ 4.5 Work IRI reference:** Composed of `/akn/` (required), followed by `/`‑separated:
  - Country or subdivision (ISO 3166-1 two-letter or ISO 3166-2 code): MUST correspond to `<FRBRcountry>` (required).
  - Document type: MUST correspond to the element immediately below `<akomaNtoso>` (e.g., `act`, `bill`, `debateReport`) (required).
  - Document subtype (optional): MUST correspond to `<FRBRsubtype>` or, if absent, the `name` attribute of the document type.
  - Emanating actor (optional): MUST correspond to `<FRBRauthor>` in `<FRBRWork>`.
  - Original creation date (`YYYY-MM-DD` or `YYYY`): MUST correspond to `<FRBRdate>` in `<FRBRWork>` (required).
  - Disambiguating number/title (required when needed for disambiguation, optional `nn`): MUST correspond to `<FRBRnumber>` or `<FRBRname>` in `<FRBRWork>`.
- **§ 4.6.1 Expression IRI reference:** Work IRI + `/` + ISO 639-2 alpha-3 language code (`mul` for multilingual, `und` for undetermined; MUST correspond to the first `<FRBRlanguage>`) + `@` (required) + zero or more semicolon-separated version identifiers:
  - For an approved act: version date `YYYY-MM-DD` (optionally with `Thh:mm:ss±hh:mm`), which MUST correspond to `<FRBRdate>` in `<FRBRExpression>`.
  - For other documents: version number/disambiguating string, which MUST correspond to `<FRBRversionNumber>`.
  - Optional content authoring info: MUST correspond to `<FRBRauthor>` in `<FRBRExpression>`.
  - A dangling `@` denotes the first/original version of the Work; omitting `@` and version identifiers on a versioned document denotes the current version in force at resolution time.
- **§ 4.7 Manifestation IRI reference:** Expression IRI + optional Manifestation author (`<FRBRauthor>` in `<FRBRManifestation>`), date (`<FRBRdate>` in `<FRBRManifestation>`), and `.format` extension (MUST correspond to `<FRBRformat>` in `<FRBRManifestation>`).
- **§ 4.8.3 Package components:** In an Akoma Ntoso package, multimedia components MUST be stored within an inner structure (e.g., folder) called `media`, and references MUST be relative to the package (the Manifestation as a whole).
- **§ 4.8.4 Portions (`~`):** A request for a portion MUST return a Manifestation containing at least the requested portion.
- **§ 4.10.2–4.10.3 Local component (`!`) and portion (`~`) references:** The base IRI MUST already contain the enclosing component or portion context; a local portion reference implies a new request to the origin server, which MUST return the requested portion.
- **§ 4.12 Functionally Equivalent Naming Conventions (FENC):** A non-AKN URI scheme qualifies as a FENC only if it is (1) recognizable, (2) published, (3) FRBR compliant, (4) active (has a working dereferencing mechanism), (5) equivalent (has a working converter to Akoma Ntoso Naming Convention IRIs), and (6) evident: XML documents using a FENC in `<FRBRuri>`/`<FRBRthis>` MUST either provide `<FRBRalias>` elements in Akoma Ntoso Naming Convention syntax for each of the first three FRBR levels, OR treat as REQUIRED: `FRBRdate`, `FRBRauthor`, `FRBRcountry`, `FRBRsubtype`, `FRBRformat`, at least one of `FRBRnumber`/`FRBRname`, `FRBRversionNumber` (when Expression `FRBRdate` does not exist), and `FRBRportion` (when split into portions).
- **§ 5.1, § 5.3, § 5.4, § 5.5 Element identifiers (`eId`, `wId`, `GUID`):**
  - `eId` (Expression-level identifier) and `wId` (Work-level identifier) are optional at Level 1 and MUST follow `[prefix "__"] element_ref ["_" number]` at Level 2 when used (§§ 5.1, 5.4, 5.5.1). Non-XML manifestations using identifiers SHOULD adopt consistent values (§ 5.1).
  - `eId` reflects the element's structural role in the current Expression and updates if renumbered or reclassified; `wId` never changes across Expressions of the same Work and is explicitly included when `eId` diverges from the master Expression; `GUID` is application-specific with no prescribed syntax (§ 5.3).
  - **§ 5.4.1 Prefix:** The identifier of an element MUST include the full identifier of the context element that guarantees its uniqueness (e.g., `book_I__chp_2`, `eop_2__eol_4`, or `<quotedStructure>`/`<embeddedStructure>` prefixes such as `art_15__cl_3__mod_1__qstr_1__art_4a`).
- **§ 6 Conformance:** Mirrors v1.0/v2.0 Level 1 (XSD validity) and Level 2 (`eId`/`wId`, `FRBRuri`/`FRBRthis`, `href`/`src` except `<a>`).
