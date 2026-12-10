# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, upgrading from Akoma Ntoso 1.0 to 2.0, or checking Naming Convention compatibility. Sources: the OASIS Standard texts listed in [Sources](../SKILL.md#sources).

## Version lines

| Id             | Line                              | Status    | Revision                                                       | Posture | Summary                                                                                 |
| -------------- | --------------------------------- | --------- | -------------------------------------------------------------- | ------- | --------------------------------------------------------------------------------------- |
| `akn-core-2.0` | Akoma Ntoso 2.0                   | current   | OASIS Standard, Part 2: Specifications of AKN 3.1 (2026-10-02) |         | Default core schema line; refines and expands AKN 3.0 to AKN 3.1.                       |
| `akn-core-1.0` | Akoma Ntoso 1.0                   | supported | OASIS Standard, Part 1 & Part 2 (2018-08-29)                   |         | Widely deployed AKN 3.0 baseline; Part 1 also remains the architectural narrative text. |
| `akn-nc-1.0`   | Akoma Ntoso Naming Convention 1.0 | current   | OASIS Standard (2019-02-21)                                    |         | Normative `/akn/` IRI and `eId`/`wId` identifier rules for Level 2 conformance.         |

Statuses: **current** is the default target; **supported** is released and still a valid target when a named consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `akn-core-2.0` (Akoma Ntoso 2.0 / AKN 3.1) together with `akn-nc-1.0` (Akoma Ntoso Naming Convention 1.0) at conformance Level 2.
- Drop to `akn-core-1.0` (AKN 3.0) only when a named downstream validator, repository, or legislative pipeline specifically requires the 1.0 schema.
- Note that Akoma Ntoso 2.0 was published as Part 2 (Specifications of AKN 3.1); the conceptual model, FRBR overview, and seven document structures remain defined in Akoma Ntoso 1.0 Part 1: XML Vocabulary.

## What changed

### Akoma Ntoso 2.0 (AKN 3.1, from 1.0 / AKN 3.0)

Per Akoma Ntoso 2.0 Part 2 § 4 and § 4.1 (and Appendix 2), AKN 3.1 is an incremental refinement that preserves the overall Akoma Ntoso architecture while expanding vocabulary and content models:

- **New structural containers (§ 4.1.1):** `crossHeading`, `interstitial`, `schedule`, `subschedule`, `mediaContainer`, `regulation`, `noteSection`, `annex`, `appendix` added under `hcontainer`.
- **New judicial elements (§ 4.1.2):** `witness`, `court`, `judgmentSummary` added for judgments and court rulings.
- **Enhanced tables of contents (§ 4.1.3):** `tocNum`, `tocHeading`, and `tocPointer` added; `level` attribute is now optional.
- **HTML-aligned tables (§ 4.1.4):** `colgroup`, `col`, `thead`, `tbody`, and `tfoot` added; `thead`, `tbody`, and `tfoot` accept `coreopt` attributes including `eId` and `wId`.
- **New metadata elements (§ 4.1.5):** `near` and `scope` added.
- **Improved definitions (§ 4.1.6):** `definitions`, `definition`, `definitionHead`, `definitionBody`, `defBody`, and attribute `defines` added.
- **Foreign text (§ 4.1.7):** `foreignText` element added for passages in a language different from the primary document language.
- **Non-Gregorian calendars (§ 4.1.8):** `calName` (calendar system) and `verbatim` (exact textual date representation) attributes added.
- **New attribute values (§ 4.1.9):** `<akomaNtoso>` `version` attribute is fixed to `3.1`; `remark` accepts `source`; `status` accepts `informative`; `pos` accepts `between` and `fromTo`.
- **Expanded content models (§ 4.1.10):** `maincontent`, `basicopt`, `preambleopt`, and `prefaceopt` allow `num`, `heading`, and `subheading`; `date` accepts year-only `YYYY` in addition to `YYYY-MM-DD`; all metadata elements accept `refers` and `showAs`; nested `recitals` and nested `citations` are allowed; `tblock` and `blockContainer` accept optional `name`; `<table>` `caption` is redefined as a container; `quantity` accepts `unit`; `def` and `term` accept `quote`; `fillIn` supports on-screen form elements; `subFlow` allows `caption`, `item`, and `attachment`; `header` accepts either a hierarchy or block elements.

### Akoma Ntoso Naming Convention 1.0

- No newer major line has been published; Akoma Ntoso 2.0 Part 2 § 7 Conformance continues to normatively reference Akoma Ntoso Naming Convention Version 1.0 for Level 2 compliance.

## Upgrading

### `akn-core-1.0` to `akn-core-2.0`

1. Update the `<akomaNtoso>` root `version` attribute to `3.1` (v2.0 Part 2 § 4.1.9) and target the Akoma Ntoso 2.0 XSD schema (v2.0 Part 2 § 7). Note: verify the XML namespace declaration against the deployed 2.0 XSD (`akn-core-v2.0-namespace.html` and § 7 cite `http://docs.oasis-open.org/legaldocml/ns/akn/3.1`, while the packaged `akomantoso30.xsd` retains `http://docs.oasis-open.org/legaldocml/ns/akn/3.0`).
2. Check any `<table>` elements that used `<caption>` as an inline element: in 2.0, `caption` inside `<table>` is a container (§ 4.1.10).
3. Optionally replace generic `<hcontainer name="...">` workarounds with the new semantic containers (`schedule`, `subschedule`, `annex`, `appendix`, `regulation`, `noteSection`, `crossHeading`, `interstitial`, `mediaContainer`) where appropriate (§ 4.1.1).
4. Optionally adopt HTML table sections (`colgroup`, `col`, `thead`, `tbody`, `tfoot`), richer `<definitions>`, `<foreignText>`, `calName`/`verbatim`, and `quantity/@unit` (§§ 4.1.4–4.1.10).
5. Preserve all `<FRBRWork>`, `<FRBRExpression>`, `<FRBRManifestation>` IRIs and `wId` values so cross-version identity remains intact (NC v1.0 §§ 4.5–4.7, 5.3).
6. Re-validate against the Akoma Ntoso 2.0 XSD schema (Level 1) and verify all `eId`, `wId`, `FRBRuri`, `FRBRthis`, `href`, and `src` values (Level 2, v2.0 Part 2 § 7).

## Preview

No preview line is listed. Akoma Ntoso 2.0 (OASIS Standard, 2 October 2026) and Akoma Ntoso Naming Convention 1.0 (OASIS Standard, 21 February 2019) are the newest published lines.
