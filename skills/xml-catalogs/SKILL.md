---
name: xml-catalogs
description: >-
  XML Catalogs 1.1: map XML external identifiers and URIs. Covers XML Catalogs 1.1, XML Catalogs 1.0 (legacy). Use when authoring, validating, or resolving OASIS XML Catalogs, external entity public/system identifiers, urn:publicid: URNs, or <?oasis-xml-catalog?> processing instructions. Triggers: XML Catalogs, OASIS catalog, urn:oasis:names:tc:entity:xmlns:xml:catalog, publicId, systemId, rewriteSystem, systemSuffix, uriSuffix, delegateSystem.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# XML Catalogs

OASIS XML Catalogs defines an application-independent XML entity catalog that maps external identifiers (public and system identifiers) and arbitrary URI references to alternate URI references. Published by the OASIS Entity Resolution Technical Committee; with this skill the agent authors, validates, upgrades, or implements resolvers for XML Catalog files against the pinned OASIS Standard.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: catalog author, validator, or catalog processor / entity resolver implementer.
- Target version: XML Catalogs 1.1 (default). XML Catalogs 1.0 is legacy: read it and upgrade from it, never author it. See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS Entity Resolution TC index for a newer revision or version line, and update the pins.

## Invariants

1. **Namespace, root element, and entry types (§ 3, § 6, § 6.1, § 8).** A catalog entry file must be well-formed XML consistent with XML Namespaces, with root element `<catalog>` in namespace `urn:oasis:names:tc:entity:xmlns:xml:catalog` (public identifier `-//OASIS//DTD XML Catalogs V1.1//EN`). Conformant processors must implement all 13 entry types (`catalog`, `group`, `public`, `system`, `rewriteSystem`, `systemSuffix`, `delegatePublic`, `delegateSystem`, `uri`, `rewriteURI`, `uriSuffix`, `delegateURI`, `nextCatalog`), use unqualified attributes in the catalog namespace (qualified attributes such as `cat:id` are forbidden), and ignore unrecognized foreign-namespace elements along with all of their descendants.
2. **Non-recursive resolution and first-match precedence (§ 3, § 4, § 5.3).** Catalog resolution is not recursive: once a matching entry is found, its resulting URI reference is returned immediately without further catalog lookup. A match in an earlier catalog entry file takes precedence over any match in a later catalog entry file (§ 4.1.1, § 4.2).
3. **External identifier resolution order and `prefer` mode (§ 4.1.1, § 7.1.2).** Within each catalog entry file, external identifiers resolve in strict order: `system` (first match) → `rewriteSystem` (longest normalized `systemIdStartString`) → `systemSuffix` (longest normalized `systemIdSuffix`) → `delegateSystem` (replaces the active catalog list, longest prefix first; public ID ignored thereafter) → `public` (first match) → `delegatePublic` (replaces the active catalog list, longest prefix first; system ID ignored thereafter) → `nextCatalog` (inserted immediately after the current file in document order) → next catalog file. When an external identifier supplies both a public and a system identifier, `public` and `delegatePublic` entries are considered only where `prefer="public"`.
4. **URI resolution order (§ 4.2, § 7.2.2).** URI references not part of an external identifier resolve in strict order: `uri` (first match) → `rewriteURI` (longest normalized `uriStartString`) → `uriSuffix` (longest normalized `uriSuffix`) → `delegateURI` (replaces the active catalog list, longest prefix first) → `nextCatalog` → next catalog file. Delegation never resumes with the original catalog list if it fails to match.
5. **Identifier normalization (§ 6.2, § 6.3).** Public identifiers must have whitespace runs collapsed to single `#x20` and leading/trailing whitespace stripped before comparison (§ 6.2). System identifiers and URI references must UTF-8 percent-escape (`%HH`, uppercase hex recommended) all non-ASCII characters and excluded US-ASCII characters (Table 1; `#`, `%`, `[`, `]` are not escaped) before comparison (§ 6.3).
6. **`urn:publicid:` unwrapping (§ 6.4, § 7.1.1, § 7.2.1).** Processors must unwrap RFC 3151 `urn:publicid:` URNs into normalized ISO 8879 public identifiers before searching the catalog; `urn:publicid:` URNs should never be written literally in catalog entries (§ 6.4). A `urn:publicid:` URI reference is unwrapped and resolved via external identifier resolution (§ 7.2.1). If a system identifier unwraps to a different public identifier than the supplied public identifier, it is an error (§ 7.1.1).
7. **Base URI absolutization and `nextCatalog` isolation (§ 6.1, § 6.5.3–§ 6.5.13).** Relative `uri`, `rewritePrefix`, and `catalog` attribute values must be absolutized against the active `xml:base` (or catalog file base URI). Catalogs loaded via `nextCatalog` do not inherit `xml:base` from the originating catalog (§ 6.5.13).
8. **`<?oasis-xml-catalog?>` PI and failure recovery (§ 5, § 5.1, § 5.3, § 8).** The `<?oasis-xml-catalog catalog="..."?>` PI must appear in the prologue after the XML declaration and before the DOCTYPE or other URI-bearing PIs, appends to the end of the catalog list, and must be disableable (feature URI `http://www.oasis-open.org/committees/entity/features/catalog-pi`). Unreachable, malformed, or unrecognized catalog files must be ignored so processing continues (§ 5, § 8); detected circularities must be treated as errors (§ 5.3).

## Workflow

1. **Pick the version.** Default to XML Catalogs 1.1. Do not author XML Catalogs 1.0.
   -> [`references/versions.md`](references/versions.md)
   ✓ The target version is recorded as XML Catalogs 1.1.
2. **Apply the normative requirements.** Walk [`references/requirements.md`](references/requirements.md) for the active role (authoring catalog files vs. implementing a catalog processor/resolver) and enforce every applicable rule.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable requirement is satisfied or explicitly recorded as out of scope for the role, with its section number.
3. **Upgrade** (only when asked). Follow the 1.0-to-1.1 upgrade steps when modernizing legacy catalog files or resolvers.
   -> [`references/versions.md`](references/versions.md)
   ✓ The upgraded catalog or processor targets XML Catalogs 1.1 and supports `systemSuffix` and `uriSuffix`.

## Verify before done

- [ ] Root element is `<catalog xmlns="urn:oasis:names:tc:entity:xmlns:xml:catalog">` with no namespace-qualified catalog attributes (§ 3, § 6.1, § 8).
- [ ] Relative `uri`, `rewritePrefix`, and `catalog` attributes resolve cleanly against `xml:base` or document base URI, and `public`/`system`/`systemSuffix` URIs omit fragment identifiers (§ 6.5.3–§ 6.5.13).
- [ ] No literal `urn:publicid:` URNs appear in catalog entries (§ 6.4).
- [ ] Resolver implementations enforce normalization (§ 6.2, § 6.3), `urn:publicid:` unwrapping (§ 6.4), non-recursive first-match lookup (§ 3, § 5.3), exact step order (§ 7.1.2, § 7.2.2), `prefer` scoping (§ 4.1.1), and silent resource-failure recovery (§ 8).

## Reference index

- **`references/versions.md`**: version lines (`xml-catalogs-1.1`, `xml-catalogs-1.0`), what changed in 1.1, and upgrade guidance. Load for steps 1 and 3.
- **`references/requirements.md`**: detailed normative requirements by section from OASIS XML Catalogs V1.1. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`, for example `xml`, `xml-schema`, `xslt`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [XML Catalogs 1.1](https://groups.oasis-open.org/higherlogic/ws/public/download/14809/xml-catalogs.html): OASIS Standard, OASIS Standard V1.1 (2005-10-07), checked 2026-12-10.
- [XML Catalogs 1.0](https://www.oasis-open.org/committees/entity/spec-2001-08-06.html): OASIS Committee Specification, Committee Specification 1.0 (2001-08-06), checked 2026-12-10.
