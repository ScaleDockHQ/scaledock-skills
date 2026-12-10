# Versions and upgrades

Read this when choosing a target version, working across NIEM NDR, NIEM Model, and CTAS, or migrating artifacts from NIEM 5.x to NIEM 6.0. Sources are pinned in [Sources](../SKILL.md#sources).

## Version lines

| Id               | Line           | Status  | Revision                         | Family | Publisher                      |
| ---------------- | -------------- | ------- | -------------------------------- | ------ | ------------------------------ |
| `niem-ndr-6.0`   | NIEM NDR 6.0   | current | Version 6.0 (05 December 2025)   | ndr    | OASIS Standard (NIEMOpen OP)   |
| `niem-model-6.0` | NIEM Model 6.0 | current | Version 6.0 PS02 (10 March 2025) | model  | OASIS Project Specification 02 |
| `ctas-3.0`       | CTAS 3.0       | current | Version 3.0 PS01 (22 Feb 2023)   | ctas   | OASIS Project Specification 01 |

Statuses: **current** is the default target for each specification family (`ndr`, `model`, `ctas`). Major versions of the NIEM Model correspond to major versions of the NDR (NIEM Model 6.0 § 2.2).

Note on publication dates: NIEM NDR 6.0 carries header date `28 November 2025` and OASIS citation date `05 December 2025`. NIEM Model 6.0 PS02 carries header date `26 March 2025` and OASIS citation date `10 March 2025`. CTAS 3.0 PS01 carries `22 February 2023` in both header and citation.

## Which version to use

- Default to **NIEM NDR 6.0** (`niem-ndr-6.0`) for architecture, naming, schema, model, XML message, and JSON-LD message rules.
- Default to **NIEM Model 6.0** (`niem-model-6.0`) for NIEM Core, Domain, Code, Adapter, Auxiliary, External, and Utility reference schemas.
- Default to **CTAS 3.0** (`ctas-3.0`) for `ct:conformanceTargets` attribute syntax and effective attribute resolution rules.
- **CTAS namespace note**: Standalone CTAS 3.0 (§ 2.2, § 3.3, Appendix B) declares `http://release.niem.gov/niem/conformanceTargets/3.0/`, while NIEM NDR 6.0 (§ 6.2, Rule 9-2) specifies `{https://docs.oasis-open.org/niemopen/ns/specification/conformanceTargets/6.0/}conformanceTargets` for NDR 6.0 XSD schema documents while citing CTAS 3.0 (Rule 9-1). Match the namespace URI required by the target specification (NDR 6.0 schema documents use the `6.0/` URI; legacy CTAS 3.0 consumers use the `3.0/` URI).

## What changed

### NIEM NDR 6.0 (supersedes NIEM NDR 5.0)

- Published as an OASIS Standard under the OASIS NIEMOpen Open Project, superseding NIEM NDR 5.0 (Related work).
- Defines both **XSD** and **Common Model Format (CMF)** representations of NIEM models and namespaces (§ 3.5, § 6.1).
- Updates conformance target IRIs to the OASIS namespace: `https://docs.oasis-open.org/niemopen/ns/specification/NDR/6.0/#ReferenceSchemaDocument`, `#ExtensionSchemaDocument`, and `#SubsetSchemaDocument` (§§ 6.2, 8.2–8.4).
- Defines normative rules for **JSON-LD messages** (§ 13) alongside **XML messages** (§ 12), plus RDF interpretation of models and messages (§ 14).
- Introduces `appinfo:referenceCode` (replacing `appinfo:referenceableIndicator`) to control `structures:id`, `structures:ref`, `structures:uri`, and JSON-LD `@id` usage (§ 8.2 Rule 8-11, § 12 Rules 12-4 to 12-6, § 13 Rule 13-7).

### NIEM Model 6.0 (supersedes NIEM 5.2)

- Transitions namespace URIs to OASIS NIEMOpen (e.g., `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/`) (§ 1.1.1).
- Adopts NDR 6.0 architectural changes: simplified adapter syntax, attribute augmentations, attribute wildcards, metadata treated as regular objects, and role modeling via standard type extension and `structures:uri` replacing `RoleOf` (§ 1.1.1).
- Adds digital identity updates (`nc:IdentificationType`, `nc:LicenseType`, `j:DriverLicenseType`, `nc:PassportType`, `em:PersonIDCardType`), refreshes NCIC and GENC 3-12 code sets, and synchronizes the Justice domain version with 6.0 (§ 1.1.1).
- In PS02 (from PS01): updates NDR conformance targets, adds `appinfo:referenceAttributeIndicator="true"` to metadata reference attributes, adds `structures:appliesToParent` to `AdapterType`/`AssociationType`/`ObjectType`, adds `Name`/`NCName`/`QName` to `niem-xs`, renames `appinfo:referenceableIndicator` to `appinfo:referenceCode`, and removes trailing hashes from URIs in `context.json` (§ 1.1.2).

### CTAS 3.0

- OASIS Project Specification 01 (`22 February 2023`) formalizing the `ct:conformanceTargets` attribute (space-separated list of absolute IRI references) to replace the NIEM 2 `appinfo:ConformantIndicator` (§ 1.1, § 3.3).

## Upgrading

When upgrading from NIEM 5.x to NIEM 6.0:

1. Update NIEM namespace URIs from `release.niem.gov` to `https://docs.oasis-open.org/niemopen/ns/model/.../6.0/` (NIEM Model 6.0 § 1.1.1).
2. Update conformance target assertions on `xs:schema` to NDR 6.0 IRIs (`https://docs.oasis-open.org/niemopen/ns/specification/NDR/6.0/#...`) (NIEM NDR 6.0 § 6.2, Rules 8-9, 8-13, 8-15, 9-2).
3. Replace `RoleOf` constructs with standard type extension and `structures:uri`, migrate metadata to regular objects, and replace `appinfo:referenceableIndicator` with `appinfo:referenceCode` (NIEM Model 6.0 §§ 1.1.1–1.1.2; NDR 6.0 § 12).
4. Review rule mappings in NIEM NDR 6.0 Appendix D (Mapping NIEM 5 rules to NIEM 6) and revalidate all schemas and messages.

## Preview

No preview line is tracked. Each specification family (`ndr`, `model`, `ctas`) pins its current OASIS publication.
