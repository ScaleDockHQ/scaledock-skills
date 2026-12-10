---
name: opendocument
description: >-
  OpenDocument (ODF): build and validate office documents, ZIP packages and OpenFormula expressions. Covers OpenDocument 1.4 (current) and OpenDocument 1.3 (supported) across Parts 1-4 (Introduction, Packages, Schema, Formula). Use when authoring, parsing, validating or upgrading ODF files (.odt, .ods, .odp, .odg, .odf, .odb) or OpenFormula expressions. Triggers: OpenDocument, ODF, ODF 1.4, ODF 1.3, OpenFormula, odt, ods, odp, manifest.xml.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# OpenDocument

Open Document Format for Office Applications (OpenDocument / ODF) is an OASIS Standard defining an XML-based, application-independent and platform-independent file format for text documents, spreadsheets, presentations, drawings, charts, images, formulas and database front ends across four parts: Introduction (Part 1), Packages (Part 2), Schema (Part 3) and Recalculated Formula / OpenFormula (Part 4).

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the part and section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: package producer, package consumer, document producer, document consumer, or formula evaluator.
- Target version: OpenDocument 1.4 (default, current). OpenDocument 1.3 is supported when a named consumer requires it. See [`references/versions.md`](references/versions.md).
- Representation: OpenDocument package (`.odt`, `.ods`, `.odp`, `.odg`, `.odc`, `.odi`, `.odf`, `.odb`) or single XML file (`<office:document>`).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS OpenDocument TC index for a newer revision or version line, and update the pins.

## Invariants

1. **ZIP package and compression** (Part 2 § 2.2.1 A). An OpenDocument package shall be a Zip file containing only uncompressed (`STORED`) or deflate-compressed (`DEFLATED`) entries.
2. **Package manifest and `META-INF/` restrictions** (Part 2 § 2.2.1 B, E, § 3.2, § 4.16.14.2). Every package shall contain a well-formed, schema-valid `META-INF/manifest.xml` with root `<manifest:manifest>` and `manifest:version="1.4"` (for 1.4), listing exactly one `<manifest:file-entry>` per non-`META-INF/` file except `mimetype`, never listing `META-INF/manifest.xml` or `mimetype` itself, and containing no other `META-INF/` files besides `manifest.xml` and signature files containing `"signatures"` in their name.
3. **Uncompressed first `mimetype` entry** (Part 2 § 3.3). When present (mandatory if `manifest.xml` has a `<manifest:file-entry manifest:full-path="/">`), `mimetype` shall be the first entry in the Zip archive, stored uncompressed (`STORED`) with no extra field, containing the ASCII-encoded MIME media type matching `manifest:media-type` on the `"/"` entry.
4. **Encryption rules** (Part 2 § 3.4.1). `META-INF/manifest.xml` shall never be encrypted; every encrypted file entry shall be deflate-compressed prior to encryption, stored as `STORED` in the Zip central directory, and record its original uncompressed, unencrypted byte length in `manifest:size`.
5. **Document XML roots and schema validity** (Part 3 § 2.2.1 A–C). A packaged document shall contain at least one of `content.xml` or `styles.xml`; `content.xml` (`<office:document-content>` or `<math:math>`), `styles.xml` (`<office:document-styles>`), `meta.xml` (`<office:document-meta>`), `settings.xml` (`<office:document-settings>`), or a single-file `<office:document>` shall be well-formed XML 1.0, conform to XML Namespaces and `xml:id`, and validate against the Part 3 schema (or MathML 2.0 for `<math:math>`).
6. **Mandatory `office:version` attribute** (Part 3 § 19.390). Every `<office:document>`, `<office:document-content>`, `<office:document-styles>`, `<office:document-meta>` and `<office:document-settings>` root element shall carry `office:version="1.4"` (for OpenDocument 1.4).
7. **OpenFormula namespace binding** (Part 3 § 2.2.1 D.3). Formula expressions in `style:condition`, `table:condition`, `table:expression`, `table:formula` or `text:formula` with a prefix bound to `urn:oasis:names:tc:opendocument:xmlns:of:1.2`—or with no namespace prefix—shall conform to Part 4 (OpenFormula).
8. **Formula evaluator conformance and error propagation** (Part 4 § 2.3.1, § 3.2.3, § 5.12). Evaluators shall conform to Small, Medium or Large Group conformance, support `#N/A`, propagate errors unless a function specifies otherwise, and adhere to Part 4 § 5 syntax with XML attribute escaping (`&lt;`, `&amp;`, `&quot;`).

## Workflow

1. **Pick the version.** Use OpenDocument 1.4 unless a named consumer requires OpenDocument 1.3.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version and representation (package vs single XML) are recorded.
2. **Apply the normative requirements.** Implement the Part 2 (package, manifest, MIME, encryption, signatures, IRI resolution), Part 3 (document conformance, root elements, `office:version`, document types) and Part 4 (OpenFormula syntax, evaluator group, types and error handling) rules that apply to the role.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable requirement is satisfied and verifiable against the OASIS schemas.
3. **Upgrade** (only when asked). Follow the 1.3 to 1.4 upgrade steps in `references/versions.md`.
   -> [`references/versions.md`](references/versions.md)
   ✓ Version markers (`office:version`, `manifest:version`, `dsig:version`) are updated to `"1.4"` and the artifact validates against the OpenDocument 1.4 schemas without changing semantics.

## Verify before done

- [ ] Zip package has `mimetype` as entry 0 (`STORED`, no extra field) matching `manifest:media-type` on `manifest:full-path="/"`.
- [ ] `META-INF/manifest.xml` validates against the OpenDocument Manifest Schema, omits `mimetype` and itself, and lists every other non-`META-INF/` entry once.
- [ ] Every XML root element (`<office:document*>`, `<manifest:manifest>`, `<dsig:document-signatures>`) carries the target version attribute (`"1.4"` for 1.4, `"1.3"` for 1.3) and validates against the OASIS Relax NG schemas.
- [ ] Every formula expression in `table:formula`, `table:expression`, `table:condition`, `style:condition` or `text:formula` conforms to Part 4 OpenFormula syntax and XML escaping rules.

## Reference index

- **`references/versions.md`**: OpenDocument 1.4 and 1.3 version lines, when to use each, what changed in 1.4, and 1.3-to-1.4 upgrade steps. Load for steps 1 and 3.
- **`references/requirements.md`**: normative requirements extracted from OpenDocument 1.4 Parts 1–4 and OpenDocument 1.3 Part 1, organized by part and section. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [OpenDocument 1.4 Part 1: Introduction](https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part1-introduction/OpenDocument-v1.4-os-part1-introduction.html): OASIS Standard, OpenDocument v1.4, 2025-10-06, checked 2026-12-10.
- [OpenDocument 1.4 Part 2: Packages](https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part2-packages/OpenDocument-v1.4-os-part2-packages.html): OASIS Standard, OpenDocument v1.4, 2025-10-06, checked 2026-12-10.
- [OpenDocument 1.4 Part 3: OpenDocument Schema](https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part3-schema/OpenDocument-v1.4-os-part3-schema.html): OASIS Standard, OpenDocument v1.4, 2025-10-06, checked 2026-12-10.
- [OpenDocument 1.4 Part 4: Recalculated Formula (OpenFormula) Format](https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part4-formula/OpenDocument-v1.4-os-part4-formula.html): OASIS Standard, OpenDocument v1.4, 2025-10-06, checked 2026-12-10.
- [OpenDocument 1.3 Part 1: Introduction](https://docs.oasis-open.org/office/OpenDocument/v1.3/os/part1-introduction/OpenDocument-v1.3-os-part1-introduction.html): OASIS Standard, OpenDocument v1.3, 2021-04-27, checked 2026-12-10.
