---
name: akoma-ntoso
description: >-
  Akoma Ntoso (LegalDocML): author, validate, and resolve legal, parliamentary, and judicial XML documents and FRBR IRIs. Covers Akoma Ntoso 2.0 (AKN 3.1), Akoma Ntoso 1.0 (supported), and Akoma Ntoso Naming Convention 1.0. Use when modeling legislation, bills, debates, amendments, judgments, FRBR metadata, or /akn/ IRIs and eId/wId identifiers. Triggers: Akoma Ntoso, LegalDocML, AKN, FRBRWork, eId, wId.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# Akoma Ntoso (LegalDocML)

Akoma Ntoso is the OASIS LegalDocumentML (LegalDocML) TC XML standard for machine-readable parliamentary, legislative, and judicial documents, paired with a FRBR-based URI/IRI naming convention and element identifier syntax. With this skill the agent authors, validates, resolves, or upgrades Akoma Ntoso XML documents and `/akn/` IRIs.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: XML producer (author/converter), XML consumer (validator/parser), or IRI resolver.
- Target conformance level: Level 1 (XSD schema validity only) or Level 2 (schema validity plus Naming Convention IRIs and `eId`/`wId` identifiers; default).
- Target version: Akoma Ntoso 2.0 (default for core schema, AKN 3.1); Akoma Ntoso 1.0 (supported when a named consumer requires AKN 3.0); Akoma Ntoso Naming Convention 1.0 (default for IRIs and IDs). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS LegalDocML TC index for a newer revision or version line, and update the pins.

## Invariants

1. **Schema-valid root and version marker** (v2.0 Part 2 § 1, § 4.1.9, § 7; v1.0 Part 1 § 8). For Level 1 conformance, the XML document MUST validate against the target Akoma Ntoso XSD schema (`http://docs.oasis-open.org/legaldocml/ns/akn/3.1` in v2.0 Part 2 § 7, with `<akomaNtoso>` `version` fixed to `3.1` per § 4.1.9; `http://docs.oasis-open.org/legaldocml/ns/akn/3.0` in v1.0 Part 1 § 8). The XSD schema is the mandatory, binding artifact (v2.0 Part 2 § 1).
2. **Level 2 conformance requires Naming Convention compliance** (v2.0 Part 2 § 7; NC v1.0 § 6). Level 2 requires Level 1 validity plus: `eId` and `wId` values following NC v1.0 §§ 4–5; `FRBRuri` and `FRBRthis` values following NC v1.0 § 4 or a Functionally Equivalent Naming Convention (FENC, § 4.12); and `href` and `src` values on all elements except `<a>` following NC v1.0 §§ 4–5 or a FENC (§ 4.12).
3. **FRBR metadata matches Work, Expression, and Manifestation IRIs** (NC v1.0 §§ 4.5–4.7; v1.0 Part 1 §§ 4.1.3, 5.9). Every `/akn/` IRI component MUST correspond to its `<meta><identification>` FRBR element: country to `<FRBRcountry>`, document type to the root child element (`act`, `bill`, `debateReport`, etc.), subtype to `<FRBRsubtype>` (or `name` attribute), Work author/date/number to `<FRBRWork>`'s `<FRBRauthor>`, `<FRBRdate>`, and `<FRBRnumber>`/`<FRBRname>`, Expression language/date/version/author to `<FRBRExpression>`, and Manifestation author/date/format to `<FRBRManifestation>`.
4. **FENC documents stay self-evident** (NC v1.0 § 4.12). Documents identifying themselves in `<FRBRuri>`/`<FRBRthis>` with a FENC URI MUST either include `<FRBRalias>` elements using the Akoma Ntoso Naming Convention for each of the first three FRBR levels, or treat `FRBRdate`, `FRBRauthor`, `FRBRcountry`, `FRBRsubtype`, `FRBRformat`, at least one of `FRBRnumber`/`FRBRname`, `FRBRversionNumber` (when Expression `FRBRdate` is absent), and `FRBRportion` (when split into portions) as REQUIRED.
5. **Contextual `eId` and persistent `wId` syntax** (NC v1.0 §§ 5.1, 5.3–5.5). At Level 2, `eId` and `wId` MUST use `[prefix "__"] element_ref ["_" number]`. The identifier MUST include the full identifier of the context element whenever needed for uniqueness (e.g., `book_I__chp_2`, `eop_2__eol_4`, or `<quotedStructure>`/`<embeddedStructure>` prefixes). `wId` never changes across Expressions of the same Work and is included when `eId` diverges from the master Expression; `GUID` has no prescribed syntax.
6. **Package media and portion references** (NC v1.0 §§ 4.8.3–4.8.4, 4.10.2–4.10.3). In Akoma Ntoso packages, multimedia components MUST be stored inside a `media` inner structure and referenced relatively to the package. Requests for a portion (`~`) MUST return a Manifestation containing at least the requested portion; local component (`!`) or portion (`~`) references require the base IRI to carry the enclosing component/portion context.
7. **No foreign elements where Akoma Ntoso defines a counterpart** (v1.0 Part 1 § 5.14 / § 6). Use one of the seven Akoma Ntoso document structures (Collection, Hierarchical, Debate, Amendment, Judgment, Open, Portion) and do not substitute foreign-namespace elements where an Akoma Ntoso element exists.

## Workflow

1. **Pick the version and conformance level.** Default to Akoma Ntoso 2.0 (AKN 3.1) plus Akoma Ntoso Naming Convention 1.0 at Level 2. Drop to Akoma Ntoso 1.0 only for a named consumer that requires AKN 3.0.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target core version, Naming Convention version, and conformance level (1 or 2) are recorded.
2. **Choose the document structure and author `<meta>` + body.** Select the appropriate document type under `<akomaNtoso>`, populate `<meta><identification>` with `FRBRWork`, `FRBRExpression`, and `FRBRManifestation`, and apply v2.0 additions (new structural containers, judicial elements, HTML-aligned tables, definitions, non-Gregorian calendars) when targeting 2.0.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Document validates structurally against the target schema and separates editorial `<meta>` from document content.
3. **Construct IRIs and element identifiers** (required for Level 2). Build `/akn/` IRIs for Work, Expression, Manifestation, components (`!`), and portions (`~`) consistent with `<identification>`, and assign `eId` (and `wId` when renumbered across Expressions) using `[prefix "__"] element_ref ["_" number]`.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every `FRBRuri`, `FRBRthis`, `href`, `src` (except `<a>`), `eId`, and `wId` conforms to NC v1.0 §§ 4–5 (or a valid FENC per § 4.12).
4. **Upgrade from 1.0 to 2.0** (only when asked). Follow the upgrade checklist in [`references/versions.md`](references/versions.md) to adopt AKN 3.1 containers, HTML table structures, definitions, and expanded attributes without changing legal meaning.
   -> [`references/versions.md`](references/versions.md)
   ✓ Upgraded XML validates against Akoma Ntoso 2.0 and preserves all FRBR identities and `wId` mappings.

## Verify before done

- [ ] XML validates against the target Akoma Ntoso XSD schema (Level 1: v2.0 Part 2 § 7 or v1.0 Part 1 § 8).
- [ ] For Level 2, all `FRBRuri`, `FRBRthis`, `href`, and `src` (except `<a>`) values follow NC v1.0 § 4 (or a FENC meeting all six criteria of § 4.12).
- [ ] Every FRBR IRI segment matches its corresponding `<FRBRWork>`, `<FRBRExpression>`, or `<FRBRManifestation>` metadata element (NC v1.0 §§ 4.5–4.7).
- [ ] For Level 2, every `eId` and `wId` follows `[prefix "__"] element_ref ["_" number]` and includes context prefixes for uniqueness (NC v1.0 §§ 5.4–5.5).
- [ ] No foreign-namespace elements replace standard Akoma Ntoso elements (v1.0 Part 1 § 6).

## Reference index

- **`references/versions.md`**: version lines (`akn-core-2.0`, `akn-core-1.0`, `akn-nc-1.0`), what changed in Akoma Ntoso 2.0 (AKN 3.1), and 1.0-to-2.0 upgrade steps. Load for steps 1 and 4.
- **`references/requirements.md`**: normative requirements extracted from the pinned OASIS specs with exact section numbers (conformance, FRBR IRIs, FENC, `eId`/`wId`, document types, and v2.0 schema additions). Load for steps 2 and 3.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Akoma Ntoso Version 2.0. Part 2: Specifications of AKN 3.1](https://docs.oasis-open.org/legaldocml/akn-core/v2.0/os/part2-specs/akn-core-v2.0-os-part2-specs.html): OASIS Standard, v2.0 OS (AKN 3.1), 2026-10-02, checked 2026-12-10.
- [Akoma Ntoso Version 1.0. Part 1: XML Vocabulary](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part1-vocabulary/akn-core-v1.0-os-part1-vocabulary.html): OASIS Standard, v1.0 OS, 2018-08-29, checked 2026-12-10.
- [Akoma Ntoso Version 1.0. Part 2: Specifications](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part2-specs/akn-core-v1.0-os-part2-specs.html): OASIS Standard, v1.0 OS, 2018-08-29, checked 2026-12-10.
- [Akoma Ntoso Naming Convention Version 1.0](https://docs.oasis-open.org/legaldocml/akn-nc/v1.0/os/akn-nc-v1.0-os.html): OASIS Standard, v1.0 OS, 2019-02-21, checked 2026-12-10.
