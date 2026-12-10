# Normative requirements

Requirements extracted from the pinned OASIS OpenDocument 1.4 (2025-10-06) and OpenDocument 1.3 (2021-04-27) specifications, read on 2026-12-10. Apply every requirement that matches the implementation role.

## Part 1: Introduction (OpenDocument 1.4 & 1.3)

Sources:

- https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part1-introduction/OpenDocument-v1.4-os-part1-introduction.html
- https://docs.oasis-open.org/office/OpenDocument/v1.3/os/part1-introduction/OpenDocument-v1.3-os-part1-introduction.html

- **§ 1.2 Scope.** OpenDocument specifies an XML-based, application-independent and platform-independent digital document file format and software application characteristics across four parts: Part 1 (Introduction), Part 2 (Packages), Part 3 (OpenDocument Schema) and Part 4 (Recalculated Formula / OpenFormula).
- **§ 1.3 Terminology.** All text is normative unless labeled otherwise. `"shall"`, `"shall not"`, `"should"`, `"should not"` and `"may"` are interpreted per Chapter 7 of the ISO/IEC Directives. Every implementation shall document all implementation-defined behaviors it uses.

## Part 2: Packages (OpenDocument 1.4)

Source: https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part2-packages/OpenDocument-v1.4-os-part2-packages.html

- **§ 2.2.1 OpenDocument Package (A).** An OpenDocument package shall be a Zip file (`[ZIP]`). All contained files shall be either uncompressed (`STORED`) or compressed using the `deflate` (`DEFLATED`) algorithm.
- **§ 2.2.1 OpenDocument Package (B, F).** The package shall contain `META-INF/manifest.xml`, which shall be well-formed XML 1.0, namespace-well-formed (`[xml-names]`), conform to `[XML-ID]`, have `<manifest:manifest>` as its root element, and validate against the OpenDocument Manifest Schema (Appendix A.1).
- **§ 2.2.1 OpenDocument Package (C–E).** The package should contain `mimetype`. It may contain `META-INF/` files whose names include `"signatures"`, which shall be well-formed XML 1.0 with root `<dsig:document-signatures>` valid against the Digital Signature Schema (Appendix A.2). A conforming (non-extended) package shall not contain any other files under `META-INF/`, nor implementation-defined IRIs as alternative identifications in `META-INF/manifest.xml`.
- **§ 2.2.2 OpenDocument Extended Package.** Meets all requirements of § 2.2.1 except item (E).
- **§ 2.3.1 OpenDocument Package Producer.** May emit extended packages, but shall provide a mode of operation where all created packages are conforming OpenDocument packages, and shall be accompanied by documentation defining all implementation-defined values it uses.
- **§ 2.4 OpenDocument Package Consumer.** Shall parse and interpret both conforming and extended OpenDocument packages using a nonvalidating XML 1.0 processor conforming to XML Namespaces and `xml:id`.
- **§ 3.2 Manifest.** For every file in the package except `mimetype` and files whose path starts with `META-INF/`, `META-INF/manifest.xml` shall contain exactly one `<manifest:file-entry>` whose `manifest:full-path` references that file. It shall not contain `<manifest:file-entry>` elements referencing `META-INF/manifest.xml` itself or `mimetype`. A `<manifest:file-entry manifest:full-path="/">` shall exist if the package contains `mimetype`.
- **§ 3.3 MIME Media Type.** When present, `mimetype` shall be the first file in the Zip archive, stored uncompressed (`STORED`), with no `'extra field'` in its header, and contain the ASCII-encoded MIME media type (`[RFC6838]`). If `META-INF/manifest.xml` has a `<manifest:file-entry manifest:full-path="/">`, `mimetype` shall exist and its content shall equal that entry's `manifest:media-type` attribute.
- **§ 3.4.1 Encryption.** `META-INF/manifest.xml` shall not be encrypted. Each encrypted file entry shall be compressed with `deflate` before encryption, flagged as `STORED` in the Zip central directory, and store its original uncompressed, unencrypted byte size in `manifest:size` on its `<manifest:file-entry>`. Decryption shall recover the exact size and value of the plaintext deflated file.
- **§ 3.5 Digital Signatures.** Digital signatures are stored in one or more files under `META-INF/` whose names contain `"signatures"`.
- **§ 3.7 Usage of IRIs Within Packages.** Package consumers shall resolve relative IRIs (`[RFC3987]`) against the package base IRI (`[RFC3986]` § 5.1–5.2) when they start with `/` or do not match `relative-ref`, as same-document references when `relative-part` is empty, and otherwise relative to the containing file entry's directory path inside the Zip archive.
- **§ 4.16.14.2 `manifest:version` on `<manifest:manifest>`.** The value of `manifest:version` on `<manifest:manifest>` shall be `"1.4"` (for OpenDocument 1.4).
- **§ 5.4.1 `dsig:version` on `<dsig:document-signatures>`.** The value of `dsig:version` on `<dsig:document-signatures>` shall be `"1.4"` (for OpenDocument 1.4).

## Part 3: OpenDocument Schema (OpenDocument 1.4)

Source: https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part3-schema/OpenDocument-v1.4-os-part3-schema.html

- **§ 2.2.1 OpenDocument Document (A).** A packaged OpenDocument document shall be a conforming OpenDocument package (Part 2 § 2.2) and shall contain at least one of `content.xml` or `styles.xml`.
- **§ 2.2.1 OpenDocument Document (B).** If present in a package, `content.xml`, `styles.xml`, `settings.xml` and `meta.xml` shall be well-formed XML 1.0 with root elements `<office:document-content>` or `<math:math>` (`content.xml`), `<office:document-styles>` (`styles.xml`), `<office:document-meta>` (`meta.xml`), and `<office:document-settings>` (`settings.xml`). `<office:document-*>` files shall validate against the Part 3 schema (Appendix A); `<math:math>` shall validate against MathML 2.0.
- **§ 2.2.1 OpenDocument Document (C).** A single-file OpenDocument document shall be well-formed XML 1.0 with root element `<office:document>` and validate against the Part 3 schema (Appendix A).
- **§ 2.2.1 OpenDocument Document (D).** All document XML files shall conform to XML Namespaces and `xml:id` 1.0. Any `style:condition`, `table:condition`, `table:expression`, `table:formula` or `text:formula` attribute value whose prefix is bound to `urn:oasis:names:tc:opendocument:xmlns:of:1.2`—or that has no namespace prefix—shall conform to Part 4 (OpenFormula).
- **§ 2.2.1 OpenDocument Document (E).** Every conforming document shall conform to one of the eight document types: Text (§ 2.2.3), Spreadsheet (§ 2.2.4), Drawing (§ 2.2.5), Presentation (§ 2.2.6), Chart (§ 2.2.7), Image (§ 2.2.8), Formula (§ 2.2.9) or Database Front End (§ 2.2.10).
- **§ 2.2.2 OpenDocument Extended Document.** Meets § 2.2.1 except A.1, B.3, C.3 and E; uses a conforming extended package (Part 2 § 2.2.2) and validates against the Part 3 schema after foreign elements and attributes are removed and processed per § 3.17.
- **§ 2.3.1 OpenDocument Producer.** May create extended documents, but shall have a mode of operation that creates conforming OpenDocument documents and shall document all implementation-defined values.
- **§ 2.4 OpenDocument Consumer.** Shall parse and interpret at least one document type consistently with the specification's semantics, should accept conforming extended documents, and shall use a nonvalidating XML 1.0 processor conforming to XML Namespaces and `xml:id`.
- **§ 19.390 `office:version`.** Shall be present on every `<office:document>`, `<office:document-content>`, `<office:document-styles>`, `<office:document-meta>` and `<office:document-settings>` element, with the value `"1.4"` (for OpenDocument 1.4).

## Part 4: Recalculated Formula (OpenFormula) Format (OpenDocument 1.4)

Source: https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part4-formula/OpenDocument-v1.4-os-part4-formula.html

- **§ 2.2 OpenDocument Formula Expression.** Shall adhere to the expression syntax defined in Chapter 5; may use subsets or supersets of OpenFormula.
- **§ 2.3.1 OpenDocument Formula Evaluator.** Shall conform to at least one of Small Group (§ 2.3.2), Medium Group (§ 2.3.3) or Large Group (§ 2.3.4) conformance. Applications should clearly document any non-standard extensions.
- **§ 2.3.2–2.3.4 Evaluator Conformance Groups.**
  - Small Group (§ 2.3.2): implements Basic Limits (§ 3.7), core syntax (§ 4.11.11, § 5.2–5.8, § 5.12, § 5.14), core implicit conversions, all operators except reference union (`~`), and the Small Group function set.
  - Medium Group (§ 2.3.3): Small Group plus financial, statistical, math, engineering, date and text functions listed in § 2.3.3.
  - Large Group (§ 2.3.4): Medium Group plus Inline Arrays (§ 5.13), Automatic Intersection (§ 5.10.6), External Named Expressions (§ 5.11), Complex Numbers (§ 4.4), array formulas, Sheet-local Named Expressions, and the Large Group function set.
- **§ 3.2.2–3.2.3 Expression Evaluation.** Evaluates constants, references, operators by precedence/associativity (§ 5.5 Table 1), functions and named expressions. Arguments are computed eagerly unless a function specifies otherwise (e.g., `IF`); errors may short-circuit unless suppressed; type mismatches invoke implicit conversion or generate an Error.
- **§ 5.1–5.2 Syntax and Escaping.** Formulas may begin with `=` optionally followed by a second `=` forced-recalculate marker. When embedded in XML attributes, XML special characters (`<`, `>`, `"`, `&`) shall be escaped per XML 1.0 § 2.4.
- **§ 5.11 Named Expressions.** Evaluators supporting named expressions shall support document-global Simple Named Expressions, matched case-insensitively and written case-consistently.
- **§ 5.12 Constant Errors.** Evaluators shall support `#N/A`. Error names shall match `'#' [A-Z0-9]+ ([!?] | ('/' ([A-Z] | ([0-9] [!?]))))`. Functions shall propagate errors unless stated otherwise; unknown error names shall map to a supported error when read.
- **§ 5.14 Whitespace.** Evaluators shall treat `U+0020`, `U+0009`, `U+000A` and `U+000D` as whitespace, ignore whitespace around operators/literals/parentheses and after leading `=`, never separate a function name from its opening `(`, never embed whitespace inside unquoted identifiers/numbers/errors, and represent embedded line breaks as a single `U+000A` (`&#x0A;` in XML attributes).
