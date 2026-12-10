# Normative requirements from the pinned specifications

These requirements were read directly from the pinned OASIS specifications on 2026-12-10. Apply every document-level requirement when authoring XML instances, and every application-level requirement when implementing processors or validators.

## Code List Representation (genericode) Version 1.0

Source: https://docs.oasis-open.org/codelist/genericode/v1.0/os/genericode-v1.0-os.html (OASIS Standard, 31 January 2023)

### Model, document types, and namespaces (§ 2, § 3.1)

- **§ 2.1 Tabular Structure.** Each row represents a single distinct entry; each column is either `required` (no undefined/null values allowed) or `optional` (undefined values allowed). A key is a set of one or more required columns that together uniquely identify each row. Each code list must have at least one key; multiple keys are allowed with no single preferred key.
- **§ 2.2 Genericode Document Types.** Three document types share one W3C XML Schema: Column Set (`<gc:ColumnSet>`), Code List (`<gc:CodeList>`), and Code List Set (`<gc:CodeListSet>`).
- **§ 2.3 Column Sets – Columns and Keys.** If a `Data` element omits `DatatypeLibrary`, it inherits the enclosing column set's default datatype library, or defaults to the W3C XML Schema datatype library.
- **§ 2.4 Code lists.** A `<CodeList>` containing `<SimpleCodeList>` is a Simple CodeList (zero or more `<Row>` elements; zero rows explicitly denotes an empty code list); without `<SimpleCodeList>` it is a CodeList Metadata document. For every `<Key>`, no two rows may share the same tuple of values for that key's columns. A `<Row>` must not contain more than one `<Value>` for the same column. A `<Value>` with neither `<SimpleValue>` nor `<ComplexValue>` is undefined (allowed only for optional columns).
- **§ 2.6 Namespaces & § 3.1 Schema Version and Namespace.** Schema version is `1.0`. Main namespace (`gc` prefix): `http://docs.oasis-open.org/codelist/ns/genericode/1.0/`. Auxiliary rules namespace (`rule` prefix): `http://docs.oasis-open.org/codelist/ns/rule/1.0/`.

### Conformance categories (§ 4.1)

- **§ 4.1 Document conformance.** An XML instance conforms to the genericode document model if it satisfies `genericode.xsd` and all auxiliary rules marked `document` (§ 4.2).
- **§ 4.1 Application conformance.** An application conforms to genericode processing rules if, in addition, it satisfies all auxiliary rules marked `application` (§ 4.3).

### Document-level auxiliary rules (§ 4.2)

- **Rule 1 (`CodeListDocument`, § 3.4.6 / § 4.2).** A code list must have at least one key, unless it is a metadata-only definition without a `SimpleCodeList` element.
- **Rules 4, 6, 25, 27, 30, 32, 44, 48, 50 (`CanonicalUri` and `CanonicalVersionUri` across `CodeListRef`, `Identification`, `IdentificationRefUriSet`, `IdentificationVersionUriSet`, `VersionLocationUriSet`, `CodeListSetRef`, § 4.2).** Every `CanonicalUri` and `CanonicalVersionUri` must be an absolute URI and must not be relative.
- **Rule 19 (`Data/@Type`, § 3.4.22 / § 4.2).** The datatype ID must not include a namespace prefix (for W3C XML Schema datatypes, use `'string'`, `'token'`, `'boolean'`, `'decimal'`, etc.).
- **Rule 20 (`Data/@Type`, § 3.4.22 / § 4.2).** If the data is complex (XML), `Type` is set to the root element name for the XML value, or `'*'` if unrestricted.
- **Rule 22 (`Data/@DatatypeLibrary`, § 3.4.22 / § 4.2).** If the data is complex (XML), `DatatypeLibrary` is set to the namespace URI for the XML, or `'*'` if unrestricted.
- **Rule 23 (`DataRestrictions`, § 3.4.23 / § 4.2).** The `gc:lang` attribute may be specified only if no language is already set for the data type being restricted.
- **Rule 24 (`ExternalReference/@ExternalRef`, § 3.4.27 / § 4.2).** The external reference must not be prefixed with a `'#'` symbol.
- **Rule 34 (`Key`, § 3.4.33 / § 4.2).** Only required columns can be used for keys.
- **Rule 37 (`Row/Value`, § 3.4.44 / § 4.2).** A value must be provided for each required column; a value need not be provided for an optional column.
- **Rule 38 (`Row/Value`, § 3.4.44 / § 4.2).** If a value omits an explicit `ColumnRef`, its column is the column following the preceding value's column in the row, or the first column if it is the first value in the row.
- **Rule 39 (`ShortName`, § 3.4.45 / § 4.2).** Must not contain whitespace characters.
- **Rule 41 (`ValueChoice/SimpleValue`, § 3.4.51 / § 4.2).** The value must be valid with respect to the datatype and restrictions of the matching column.
- **Rule 42 (`ValueChoice/ComplexValue`, § 3.4.51 / § 4.2).** The names of all direct child elements of `ComplexValue` must match the datatype ID for the matching column, unless that ID is `'*'`.
- **Rule 43 (`ValueChoice/ComplexValue`, § 3.4.51 / § 4.2).** The namespace URIs of all direct child elements of `ComplexValue` must match the datatype library URI for the matching column, unless that URI is `'*'`.

### Application-level auxiliary rules (§ 4.3)

- **Rules 2, 10, 11, 14, 15, 16, 18, 36, 54 (`xml:base`, § 4.3).** `xml:base` applies to relative location URIs and does not apply to canonical URIs.
- **Rules 5, 7, 26, 28, 31, 33, 45, 49, 51 (`CanonicalUri` and `CanonicalVersionUri`, § 4.3).** Canonical URIs and canonical version URIs must not be used as de facto location URIs.
- **Rules 3, 12, 17, 35, 47 (`CodeListRef`, `ColumnRef`, `ColumnSetRef`, `KeyRef`, `CodeListSetRef`, § 4.3).** References must be valid. An application may use `CanonicalVersionUri` (or `CanonicalUri` where no `CanonicalVersionUri` is present on `CodeListRef` / `CodeListSetRef`) to select a local copy; otherwise try `LocationUri` values in order until a valid matching document is retrieved. Signal an error to the user if no matching document can be retrieved.
- **Rules 8 & 52 (`LocationUri` on `CodeListRef` / `CodeListSetRef`, § 4.3).** When `CanonicalVersionUri` is defined, `LocationUri` must reference a genericode `CodeList` (or `CodeListSet`) document; when undefined, it must reference a genericode `CodeList` Metadata (or `CodeListSet` Metadata) document. Signal an error on mismatch.
- **Rules 9, 29, 46, 53 (`LocationUri`, § 4.3).** Signal an error to the user if a document retrieved via `LocationUri` is not in genericode format.
- **Rule 13 (`ColumnRef/@Use`, § 3.4.14 / § 4.3).** If specified on `ColumnRef`, `Use` overrides the usage specified in the external column set or code list document.
- **Rule 21 (`Data/@DatatypeLibrary`, § 3.4.22 / § 4.3).** If `DatatypeLibrary` is not explicitly provided, use the datatype library of the enclosing column set.
- **Rule 40 (`SimpleCodeList`, § 3.4.46 / § 4.3).** Applications must not have any dependency on the ordering of the rows.

## Context/value association using genericode 1.0

Source: https://docs.oasis-open.org/codelist/cs01-ContextValueAssociation-1.0/doc/context-value-association.html (OASIS Committee Specification 01, 15 April 2010)

### Vocabulary structure and namespaces (§ 3, § 4)

- **§ 3 & § 4 Namespace.** Only the document element `<ContextValueAssociation>` is in `http://docs.oasis-open.org/codelist/ns/ContextValueAssociation/1.0/`; all other CVA vocabulary elements are in no namespace. Foreign-namespace elements are permitted only in reserved locations (`<Description>`, `<AppInfo>`, `<Title>`, `<Message>`).
- **§ 3 Identifiers.** `<ValueTest>` and `<ValueList>` `xml:id=` attributes must be unique within the CVA file in which they are declared (not required to be unique across included CVA files).

### Document-level conformance (§ 5.1)

- **Schema validity (`<ContextValueAssociation>`, § 5.1).** Must not violate `ContextValueAssociation.xsd`.
- **Include targets (`<Include uri="">`, § 5.1).** The referenced document's root element must be `<ContextValueAssociation>` in the same namespace as the pointing document.
- **ValueList targets (`<ValueList uri="">`, `<ValueList masqueradeUri="">`, § 5.1).** The referenced document's root element must be `<CodeList>` in an OASIS genericode namespace.
- **ValueList keys (`<ValueList key="">`, § 5.1).** `key=` is required when the code list referenced by `uri=` has more than one key; when specified, it must match a key identifier in that genericode file.
- **Context references (`<Context metadata="">`, `<Context values="">`, § 5.1).** `metadata=` points to an `<InstanceMetadataSet>`; each token in `values=` points to a `<ValueTest>` or `<ValueList>`.
- **Instance metadata addresses (`<InstanceMetadata address="">`, `<InstanceMetadata identification="">`, § 5.1).** `address=` addresses an instance-level metadata item relative to the context item; `identification=` addresses a descendant of `<Identification>` relative to `<Identification>`.
- **Absolute URIs (`<Message useUri="">`, `<CanonicalUri>`, `<CanonicalVersionUri>`, § 5.1).** Shall not have a relative URI value.
- **Query syntax (`address=`, `identification=`, `test=`, § 5.1).** Query addresses and boolean expressions shall use the syntax implied by `<ContextValueAssociation queryBinding="">` (absent `queryBinding=`, no particular syntax is implied).
- **Name tokens (`name=`, `queryBinding=`, `key=`, `mark=`, § 5.1).** Must lexically validate as an un-prefixed element or attribute name.

### Application-level conformance (§ 5.2)

- **Violation reporting (`<ContextValueAssociation>`, § 5.2).** An application must report violations of document-level constraints.
- **Include priority (`<Include uri="">`, § 3 & § 5.2).** Contexts in an including CVA file have higher detection priority than those in an included CVA file; contexts in a later `<Include>` have higher priority than those in an earlier `<Include>` (first included has lowest priority). Relative `uri=` values resolve against the element's base URI (including ancestral `xml:base=`).
- **Context priority (`<Context>`, § 5.2).** Contexts within a single CVA file are processed in descending priority order of declaration (earlier sibling `<Context>` has higher priority).
- **Masquerade metadata precedence (`<Identification>`, `<ValueList masqueradeUri="">`, § 3, § 3.1 & § 5.2).** Highest precedence: CVA `<ValueList>/<Identification>` children; next: `<Identification>` in the genericode file referenced by `masqueradeUri=`; lowest: `<Identification>` in the genericode file referenced by `uri=`. Empty masquerading metadata replaces lower-precedence metadata with no definition (§ 3).
- **Constraint evaluation (`<Context>`, § 3 & § 5.2).** All referenced `<ValueTest>` expressions must evaluate to logical TRUE, and the value must be present in at least one referenced `<ValueList>` that has values and qualifies under the referenced `<InstanceMetadataSet>` instance-level metadata. A `<ValueList>` pointing to an empty code list imposes no constraint on the context.
- **Violation messages (`<Message>`, `<Message useUri="">`, § 3 & § 5.2).** If an implementation does not recognize any `useUri=` attribute, it shall use the first `<Message>` element for reporting violations; if no `<Message>` exists or the selected `<Message>` is empty, it may use generated text. Any OASIS-standardized `useUri=` shall only represent its standardized semantics.
