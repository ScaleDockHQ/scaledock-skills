# Versions and upgrades

Read this when choosing a target version, reading a document written for OpenDocument 1.3, or upgrading from 1.3 to 1.4. Sources: the OASIS OpenDocument 1.4 and 1.3 specifications listed in [Sources](../SKILL.md#sources).

## Version lines

| Id                 | Line             | Status    | Revision                                     | Posture | Summary                                                                    |
| ------------------ | ---------------- | --------- | -------------------------------------------- | ------- | -------------------------------------------------------------------------- |
| `opendocument-1.4` | OpenDocument 1.4 | current   | OpenDocument v1.4 OASIS Standard, 2025-10-06 |         | Default target across Parts 1–4 (Introduction, Packages, Schema, Formula). |
| `opendocument-1.3` | OpenDocument 1.3 | supported | OpenDocument v1.3 OASIS Standard, 2021-04-27 |         | Supported when a named consumer does not yet accept ODF 1.4.               |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `opendocument-1.4` (OpenDocument 1.4) for all newly authored packages, documents and formula evaluators.
- Drop to `opendocument-1.3` (OpenDocument 1.3) only when a named consumer cannot parse `office:version="1.4"` or OpenDocument 1.4 schema additions.

## What changed

### OpenDocument 1.4 (from OpenDocument 1.3)

- **Part 1 (Introduction):** Four-part structure retained (Part 1 Introduction, Part 2 Packages, Part 3 Schema, Part 4 Recalculated Formula / OpenFormula) (§ 1.2).
- **Part 2 (Packages):** No technical changes to the package format in ODF 1.4 (Part 2 Appendix D); version attributes `manifest:version` on `<manifest:manifest>` (§ 4.16.14.2) and `dsig:version` on `<dsig:document-signatures>` (§ 5.4.1) take the value `"1.4"`.
- **Part 3 (OpenDocument Schema, Appendix G):**
  - `office:version` value updated to `"1.4"` (§ 19.390).
  - New datatypes: `error` (§ 18.3.43) and `nonNegativePercent` (§ 18.3.44).
  - New elements: `<number:num-list-format>` (§ 16.29.30), `<number:num-list-label>` (§ 16.29.31), `<style:background-fill>` (§ 17.26); `<presentation:sound>` moved from § 10.8.2 to § 10.9.3.
  - New attributes include `chart:major-origin` (§ 20.436), `chart:minor-logarithmic` (§ 20.437), `draw:allow-overlap` (§ 20.438), `style:margin-gutter` (§ 20.439), `text:relative-tab-stop-position` (§ 20.440), `draw:decorative` (§ 20.441), `form:input-required` (§ 19.921), `style:num-list-format-name` (§ 19.922), `draw:extrusion-metal-type` (§ 19.923), and polar/position handle attributes (§ 19.924–19.929).
  - Updated normative references (`[ISO8601]`, `[MathML]`, `[UNICODE]`) and new `[CSS4WritingModes]` reference for `style:writing-mode` (§ 20.404).
- **Part 4 (OpenFormula, Appendix A):**
  - New function: `EASTERSUNDAY` (§ 6.10.8).
  - Updated description for `Year 1583` (§ 7.4).
  - Clarified definitions for `CONVERT` (§ 6.16.18), `COUNTA` (§ 6.13.7), `INDEX` (§ 6.14.6), `ISBLANK` (§ 6.13.14), `ISFORMULA` (§ 6.13.18), `ISLOGICAL` (§ 6.13.19), `ISNONTEXT` (§ 6.13.21), `ISNUMBER` (§ 6.13.22), `ISREF` (§ 6.13.24), `ISTEXT` (§ 6.13.25), `NPER` (§ 6.12.29) and `PMT` (§ 6.12.36).

## Upgrading

### `opendocument-1.3` to `opendocument-1.4`

1. Update `office:version` from `"1.3"` to `"1.4"` on `<office:document>`, `<office:document-content>`, `<office:document-styles>`, `<office:document-meta>` and `<office:document-settings>` (Part 3 § 19.390).
2. Update `manifest:version` from `"1.3"` to `"1.4"` on `<manifest:manifest>` in `META-INF/manifest.xml` (Part 2 § 4.16.14.2), and `dsig:version` from `"1.3"` to `"1.4"` on `<dsig:document-signatures>` in any `META-INF/*signatures*` file (Part 2 § 5.4.1).
3. Update `manifest:version` on the root `<manifest:file-entry manifest:full-path="/">` if present, and re-sign any digital signatures invalidated by the manifest or XML edits (Part 2 § 3.5, § 4.16.14.1).
4. Validate all XML parts against the OpenDocument 1.4 Relax NG schemas (Part 2 Appendix A, Part 3 Appendix A).
5. Verify formulas using updated Part 4 functions (`CONVERT`, `COUNTA`, `INDEX`, `IS*`, `NPER`, `PMT`) still produce the expected results.

## Preview

No preview line is tracked. OpenDocument 1.4 is the latest OASIS Standard.
