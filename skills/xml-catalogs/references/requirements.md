# Normative requirements from XML Catalogs 1.1

These requirements were read from the pinned OASIS Standard V1.1 (7 October 2005) on 2026-12-10. Apply every requirement that matches your role (catalog author, validator, or catalog processor). Section numbers match the published OASIS Standard.

Source: https://groups.oasis-open.org/higherlogic/ws/public/download/14809/xml-catalogs.html

## 1. Conformance, namespace, and extensibility

- **§ 1 Introduction.** The semantics of XML Catalogs are defined normatively by the prose of the specification, not by any of the non-normative schemas in Appendices A–C.
- **§ 2 Terminology.** Key words (`must`, `must not`, `required`, `shall`, `shall not`, `should`, `should not`, `recommended`, `may`, `optional`) are interpreted per RFC 2119 (written lowercase for style). URI and URI reference follow RFC 2396; external identifier follows XML Production 75.
- **§ 3 An Entity Catalog.** The namespace name is `urn:oasis:names:tc:entity:xmlns:xml:catalog`; the public identifier is `-//OASIS//DTD XML Catalogs V1.1//EN`.
- **§ 3 An Entity Catalog.** To conform, an application must implement all 13 catalog entry types with their specified semantics: `catalog`, `delegatePublic`, `delegateSystem`, `delegateURI`, `group`, `nextCatalog`, `public`, `rewriteSystem`, `rewriteURI`, `system`, `systemSuffix`, `uri`, and `uriSuffix`.
- **§ 3 An Entity Catalog.** All elements and attributes in the catalog namespace, plus all unqualified attributes on elements in that namespace other than those explicitly defined, are reserved for current and future use.
- **§ 6 XML Catalog Entries.** Elements and attributes from other namespaces are allowed; implementations encountering an element from an unrecognized namespace must ignore it and must also ignore all of its descendants, regardless of their namespace.
- **§ 6.1 Common Attributes.** All attributes defined by the specification are in the per-element-type partition; namespace-qualified attributes on catalog elements (for example `<cat:group cat:id="groupId">`) are forbidden.
- **§ 6.1 Common Attributes.** `xml:base` changes the base URI for the element on which it occurs and all contained entries (unless overridden by another `xml:base`), with semantics defined normatively by XML Base. `id` has no impact on catalog semantics.

## 2. Catalog entry files, `<?oasis-xml-catalog?>`, and failures

- **§ 5 Catalog Entry Files.** Conforming applications must provide an implementation-dependent mechanism for the user to establish the initial list of catalog entry files.
- **§ 5 Catalog Entry Files.** Conforming processors must accept and process catalog entry files in this format; if an application encounters a catalog entry file in a format it does not understand, it must treat it as a resource failure.
- **§ 5.1 Document Control of Catalog Entry Files.** If a document contains one or more `<?oasis-xml-catalog catalog="..."?>` processing instructions, the referenced catalog entry file(s) must be used during resolution for that document and are appended to the end of the system- or user-defined catalog list.
- **§ 5.1 Document Control of Catalog Entry Files.** `<?oasis-xml-catalog?>` must appear in the prologue after the XML declaration and before the start of the document type declaration (and before other PIs containing URI references, such as stylesheet PIs). Occurrence in the internal subset, after DOCTYPE, or after URI-bearing PIs is an error; processors should recover by ignoring those PIs.
- **§ 5.1 Document Control of Catalog Entry Files.** A relative `catalog` pseudo-attribute URI is resolved relative to the base URI of the containing document and is not itself subject to catalog resolution.
- **§ 5.1 Document Control of Catalog Entry Files.** Applications supporting `<?oasis-xml-catalog?>` must provide a facility allowing users to ignore all such PIs. If feature URI `http://www.oasis-open.org/committees/entity/features/catalog-pi` is disabled, `<?oasis-xml-catalog?>` PIs must be ignored.
- **§ 5.2 "Bootstrapping" Catalog Resolution.** Conformant processors are not required to resolve external identifiers or URIs inside catalog entry files through the XML Catalog itself, though implementations are encouraged to bootstrap resolution of the standard catalog DTD.
- **§ 5.3 Catalog Circularities.** Catalog resolution is not recursive: once a matching entry is found, the result is returned without further examination of the catalog. If a circularity is detected, it must be treated as an error; applications may recover by indicating no match was found. Failure to detect circularity is not a conformance failure.
- **§ 8 Resource Failures.** If loading a catalog entry file fails, or if the retrieved resource is not an understandable catalog, the processor must recover by ignoring that catalog entry file and proceeding.
- **§ 8 Resource Failures.** For a resource to be considered an XML Catalog, all three conditions must hold: (1) it must be well-formed XML consistent with XML Namespaces, (2) its root element must be `catalog`, and (3) the namespace name of the root element must be `urn:oasis:names:tc:entity:xmlns:xml:catalog`.

## 3. Normalization and `urn:publicid:` unwrapping

- **§ 6.2 Public Identifier Normalization.** Catalog processors must normalize public identifiers in both the catalog and the input before comparison: collapse all runs of whitespace to single space characters (`#x20`) and strip leading and trailing whitespace.
- **§ 6.3 System Identifier and URI Normalization.** Catalog processors must normalize system identifiers and URI references (both input and catalog strings compared against them) by converting each disallowed character to UTF-8 bytes and percent-escaping (`%HH`; uppercase hex should be used). Disallowed characters are all non-ASCII characters plus RFC 2396 excluded US-ASCII characters (`0x00`–`0x20`, `"`, `<`, `>`, `\`, `^`, `` ` ``, `{`, `|`, `}`, `0x7F`), excluding `#`, `%`, `[`, and `]`.
- **§ 6.4 URN "Unwrapping".** Processors must unwrap RFC 3151 `urn:publicid:` URNs by stripping the leading `urn:publicid:` and transcribing `+` → space, `:` → `//`, `;` → `::`, `%2B` → `+`, `%3A` → `:`, `%2F` → `/`, `%3B` → `;`, `%27` → `'`, `%3F` → `?`, `%23` → `#`, `%25` → `%`.
- **§ 6.4 URN "Unwrapping".** If an unwrapped public identifier is not normalized, the catalog processor must normalize it (§ 6.2). `urn:publicid:` URNs should never be used literally in a catalog (nothing will ever match them).

## 4. Catalog element semantics

- **§ 4.1.1 The `prefer` attribute.** `prefer="public"` or `prefer="system"` on `<catalog>` or `<group>` scopes the search strategy for enclosed `public` and `delegatePublic` entries only. When an external identifier has an explicit system identifier, `public` and `delegatePublic` entries are ignored where `prefer="system"` and considered where `prefer="public"`. Applications must provide a way for users to configure the default `prefer` mode when absent on `<catalog>`.
- **§ 6.5.3–§ 6.5.13 Base URI absolutization.** Relative values of `uri` (on `public`, `system`, `systemSuffix`, `uri`, `uriSuffix`), `rewritePrefix` (on `rewriteSystem`, `rewriteURI`), and `catalog` (on `delegatePublic`, `delegateSystem`, `delegateURI`, `nextCatalog`) must be made absolute with respect to the base URI currently in effect.
- **§ 6.5.3, § 6.5.4, § 6.5.6 Fragment identifiers.** On `public`, `system`, and `systemSuffix`, the `uri` attribute value should not include a fragment identifier.
- **§ 6.5.5, § 6.5.6, § 6.5.10, § 6.5.11 Longest match.** When multiple `rewriteSystem` (`systemIdStartString`), `systemSuffix` (`systemIdSuffix`), `rewriteURI` (`uriStartString`), or `uriSuffix` (`uriSuffix`) entries match, the entry with the longest normalized match string is used.
- **§ 6.5.13 The `nextCatalog` Element.** Catalogs loaded via `nextCatalog` take their initial base URI from the location of the loaded catalog entry file; no `xml:base` information is inherited from the originating catalog.

## 5. External identifier resolution (§ 7.1)

- **§ 7.1.1 Input to the Resolver.** Resolvers should respect relative system identifiers provided by authors (falling back to the absolute form if relative lookup fails).
- **§ 7.1.1 Input to the Resolver.** A `urn:publicid:` public identifier is unwrapped (§ 6.4). If the system identifier is a `urn:publicid:` URN, it is unwrapped into a public identifier:
  - If no public identifier was provided, proceed as if the unwrapped public identifier was supplied with no system identifier.
  - If the provided normalized public identifier is lexically identical to the unwrapped one, proceed as if no system identifier was supplied.
  - If they differ, it is an error; applications may recover by discarding the system identifier and proceeding with the original public identifier.
- **§ 7.1.2 Resolution of External Identifiers.** Proceed step by step in the current catalog entry file, stopping as soon as an action applies:
  1. Begin with the first catalog entry file in the current catalog list.
  2. **Exact `system`**: if a system ID is provided and a `system` entry matches, return the absolutized `uri` of the first matching `system` entry.
  3. **Prefix `rewriteSystem`**: if a system ID is provided and one or more `rewriteSystem` entries match, replace the matching prefix of the entry with the longest normalized `systemIdStartString` with its absolutized `rewritePrefix` and return the result.
  4. **Suffix `systemSuffix`**: if a system ID is provided and one or more `systemSuffix` entries match, return the absolutized `uri` of the entry with the longest normalized `systemIdSuffix`.
  5. **Delegate `delegateSystem`**: if a system ID is provided and one or more `delegateSystem` entries match, build a new catalog list from all matching entries' absolutized `catalog` URIs ordered by longest `systemIdStartString` first, discard the current catalog list and any public ID, and restart at step 1. Delegation never resumes with the original list on failure.
  6. **Exact `public`**: if a public ID is provided and a `public` entry matches (considering only entries where `prefer="public"` if a system ID was also supplied), return the absolutized `uri` of the first matching `public` entry.
  7. **Delegate `delegatePublic`**: if a public ID is provided and one or more `delegatePublic` entries match (subject to `prefer="public"` when a system ID was also supplied), build a new catalog list from all matching entries' `catalog` URIs ordered by longest `publicIdStartString` first, discard the current catalog list and any system ID, and restart at step 1.
  8. **Chain `nextCatalog`**: insert all `nextCatalog` `catalog` URIs from the current file, in document order, immediately after the current file on the current catalog list.
  9. **Advance**: if catalog entry files remain on the current list, load the next one and return to step 2.
  10. Otherwise, indicate that no match was found.

## 6. URI resolution (§ 7.2)

- **§ 7.2.1 Input to the Resolver.** Resolvers should use the relative URI reference if provided (and may retry with the absolute form if that fails). If the URI reference is a `urn:publicid:` URN, unwrap it (§ 6.4) and resolve it using external identifier resolution (§ 7.1) as a public identifier with no system identifier.
- **§ 7.2.2 Resolution of URI References.** Proceed step by step in the current catalog entry file:
  1. Begin with the first catalog entry file in the current catalog list.
  2. **Exact `uri`**: return the absolutized `uri` of the first matching `uri` entry.
  3. **Prefix `rewriteURI`**: replace the matching prefix of the matching `rewriteURI` entry with the longest normalized `uriStartString` with its absolutized `rewritePrefix` and return the result.
  4. **Suffix `uriSuffix`**: return the absolutized `uri` of the matching `uriSuffix` entry with the longest normalized `uriSuffix`.
  5. **Delegate `delegateURI`**: build a new catalog list from all matching entries' absolutized `catalog` URIs ordered by longest `uriStartString` first, discard the current list, and restart at step 1. Delegation never resumes with the original list on failure.
  6. **Chain `nextCatalog`**: insert all `nextCatalog` `catalog` URIs from the current file, in document order, immediately after the current file on the current catalog list.
  7. **Advance**: if catalog entry files remain on the current list, load the next one and return to step 2.
  8. Otherwise, indicate that no match was found.
