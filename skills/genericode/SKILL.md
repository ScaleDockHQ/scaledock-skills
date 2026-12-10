---
name: genericode
description: >-
  OASIS genericode 1.0: represent code lists and CVA rules. Covers genericode 1.0 and Context/value association 1.0 for authoring, validating, and consuming XML code lists, column sets, code list sets, and context/value association files. Use when working with OASIS code lists, .gc files, .cva files, or UBL/e-business enumerations. Triggers: genericode, CVA, ContextValueAssociation, CodeList, ColumnSet, CodeListSet, OASIS code list.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# genericode

OASIS Code List Representation (genericode) Version 1.0 defines a tabular semantic model and XML serialization for interchanging machine-readable code lists, column sets, and code list sets; Context/value association using genericode 1.0 binds genericode code lists and value tests to specific XML document contexts. With this skill the agent authors, validates, and processes conformant genericode (`.gc`) and CVA (`.cva`) documents.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: document producer (authoring `.gc` or `.cva` XML) or application consumer (resolving references, validating values, evaluating CVA contexts).
- Target version: genericode 1.0 (default for code lists, column sets, and code list sets); Context/value association 1.0 (default for context/value associations). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS Code List Representation TC publications for a newer revision or version line, and update the pins.

## Invariants

1. **Genericode namespace and root elements** (genericode 1.0 § 2.2.1, § 2.6, § 3.1). The target namespace is `http://docs.oasis-open.org/codelist/ns/genericode/1.0/` (`gc` prefix); only the root element (`<gc:ColumnSet>`, `<gc:CodeList>`, or `<gc:CodeListSet>`) is in the genericode namespace, while child elements are unqualified.
2. **At least one key of required columns** (genericode 1.0 § 2.1, § 3.4.6 Rule 1, § 4.2 Rule 1 & Rule 34). Every code list with a `<SimpleCodeList>` element must define at least one `<Key>`, only `Use="required"` columns may participate in a key, and key-column value tuples must be unique across all rows (§ 2.4).
3. **Required column values and row-order independence** (genericode 1.0 § 2.4, § 4.2 Rule 37 & Rule 38, § 4.3 Rule 40). Every `<Row>` must supply a defined `<Value>` for every required column; omitting `ColumnRef` maps to the first column or the column following the preceding `<Value>`. Applications must not depend on row ordering.
4. **Absolute canonical URIs, never dereferenced as locations** (genericode 1.0 § 4.2 Rules 4, 6, 25, 27, 30, 32, 44, 48, 50; § 4.3 Rules 2, 5, 7, 10, 11, 14–16, 18, 26, 28, 31, 33, 36, 45, 49, 51, 54). Every `<CanonicalUri>` and `<CanonicalVersionUri>` must be an absolute URI, must not be affected by `xml:base`, and must not be used as a de facto location URI.
5. **Datatype IDs, complex values, and `ShortName` hygiene** (genericode 1.0 § 4.2 Rules 19, 20, 22, 23, 24, 39, 41–43). `Data/@Type` must not include a namespace prefix (for complex XML data, `Type` is the root element name or `*` and `DatatypeLibrary` is the XML namespace URI or `*`); `ShortName` must not contain whitespace; `ExternalRef` must not start with `#`; `SimpleValue` must satisfy its column datatype and facets; `ComplexValue` direct children must match the column's element name and namespace URI unless `*`.
6. **CVA namespace, root element, and `ValueList` references** (CVA 1.0 § 3, § 4, § 5.1). `<cva:ContextValueAssociation>` is in `http://docs.oasis-open.org/codelist/ns/ContextValueAssociation/1.0/` and all other CVA elements are in no namespace; `<ValueList>` `uri=` and `masqueradeUri=` must point to a genericode `<CodeList>` document, and `key=` is required whenever the referenced code list has more than one key.
7. **CVA precedence and evaluation semantics** (CVA 1.0 § 3, § 3.1, § 5.2). Including CVA files outrank included files (and later `<Include>` elements outrank earlier ones), earlier `<Context>` siblings outrank later ones, masquerade metadata precedence is CVA `<Identification>` > `masqueradeUri=` > `uri=`, and a `<Context>` is satisfied only when all referenced `<ValueTest>` expressions evaluate to true and the value appears in at least one applicable non-empty `<ValueList>`.

## Workflow

1. **Pick the version.** Confirm whether the task targets genericode 1.0, Context/value association 1.0, or both.
   -> [`references/versions.md`](references/versions.md)
   ✓ The target version line(s) are recorded.
2. **Choose the document type and model the structure.** For genericode, select `<gc:ColumnSet>`, `<gc:CodeList>` (Simple CodeList or metadata-only), or `<gc:CodeListSet>`; define `Identification`, columns (`Use="required"` / `Use="optional"`), `Data` types, and keys. For CVA, define `ValueTests`, `ValueLists`, `InstanceMetadataSets`, and `Contexts`.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Document structure, namespaces, and identifiers match the pinned schema and model.
3. **Apply document and application conformance rules.** Check every applicable auxiliary rule in genericode 1.0 § 4.2 (document) and § 4.3 (application), and every constraint in CVA 1.0 § 5.1 and § 5.2.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable document or application rule is satisfied or explicitly noted as out of scope for the role.

## Verify before done

- [ ] Root element namespace is `http://docs.oasis-open.org/codelist/ns/genericode/1.0/` (for `.gc`) or `http://docs.oasis-open.org/codelist/ns/ContextValueAssociation/1.0/` (for `.cva`), with child vocabulary elements unqualified.
- [ ] All `<CanonicalUri>` and `<CanonicalVersionUri>` elements are absolute URIs and are never treated as retrieval URLs.
- [ ] Every `<CodeList>` with `<SimpleCodeList>` has at least one `<Key>` composed solely of `Use="required"` columns, unique key tuples per row, and defined values for all required columns.
- [ ] Every `<Data Type="..."/>` omits namespace prefixes, every `<ShortName>` has no whitespace, and every `ExternalRef` omits `#`.
- [ ] For CVA files, multi-key `<ValueList>` entries specify `key=`, XPath expressions prefix namespace-qualified names, and evaluation follows § 5.2 precedence rules.

## Reference index

- **`references/versions.md`**: version lines (`genericode-1.0` and `cva-1.0`), status, and revision notes. Load for step 1.
- **`references/requirements.md`**: full document-level and application-level conformance rules from genericode 1.0 (§ 2–4) and Context/value association 1.0 (§ 3–5). Load for steps 2 and 3.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Code List Representation (genericode) Version 1.0](https://docs.oasis-open.org/codelist/genericode/v1.0/os/genericode-v1.0-os.html): OASIS Standard, 1.0 (2023-01-31), checked 2026-12-10.
- [Context/value association using genericode 1.0](https://docs.oasis-open.org/codelist/cs01-ContextValueAssociation-1.0/doc/context-value-association.html): OASIS Committee Specification 01, 1.0 CS01 (2010-04-15), checked 2026-12-10.
