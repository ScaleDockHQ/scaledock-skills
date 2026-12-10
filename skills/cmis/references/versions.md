# Versions and upgrades

Read this when choosing a target version, reading a repository or client built for CMIS 1.0, or upgrading to CMIS 1.1. Sources: the OASIS specification text of each line, listed in [Sources](../SKILL.md#sources).

## Version lines

| Id         | Line     | Status  | Revision                                                     | Posture | Summary                                                                               |
| ---------- | -------- | ------- | ------------------------------------------------------------ | ------- | ------------------------------------------------------------------------------------- |
| `cmis-1.1` | CMIS 1.1 | current | OASIS Standard Incorporating Approved Errata 01 (2015-09-19) |         | Default target; adds Browser Binding, secondary types, type mutability, `cmis:item`.  |
| `cmis-1.0` | CMIS 1.0 | legacy  | OASIS Standard (2010-05-01)                                  |         | Superseded by CMIS 1.1; AtomPub and Web Services bindings only. Read or upgrade from. |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `cmis-1.1` (CMIS 1.1 Plus Errata 01, 19 September 2015).
- Treat `cmis-1.0` deployments and clients as legacy input for interoperability or upgrades; do not author new CMIS 1.0 repositories.
- No preview line exists; OASIS CMIS 1.1 Plus Errata 01 is the latest published OASIS Standard.

## What changed

### CMIS 1.1 (2013-05-23) and Plus Errata 01 (2015-09-19)

Major additions over CMIS 1.0 (§ 1.5):

- **Type mutability** (§ 1.5.1, § 2.1.10, § 2.2.2.6–§ 2.2.2.8): `createType`, `updateType`, and `deleteType` services and capability discovery for creating, modifying, and deleting type and property definitions.
- **Repository features** (§ 1.5.2, § 2.1.1.3): `extendedFeatures` in `getRepositoryInfo` to advertise repository extensions and additional CMIS-based standards.
- **Secondary object types** (§ 1.5.3, § 2.1.9): `cmis:secondary` base type enabling dynamic sets of properties (`cmis:secondaryObjectTypeIds`) to be attached to or removed from objects.
- **Retention and hold support** (§ 1.5.4, § 2.1.16): standardized secondary types (`cmis:rm_repMgtRetention`, `cmis:rm_clientMgtRetention`, `cmis:rm_destructionRetention`, `cmis:rm_hold`) for retention periods and legal holds.
- **Browser Binding** (§ 1.5.5, § 5): new optional JSON-over-HTTP binding (`GET` for reads, `POST` and `multipart/form-data` for mutations, `cmisaction` form controls, Orderly JSON schema) designed for browser and lightweight HTTP clients. Repositories SHOULD implement it (§ 6).
- **`cmis:item` object type** (§ 1.5.6, § 2.1.8): new base type for repository objects that do not fit `cmis:document`, `cmis:folder`, `cmis:relationship`, or `cmis:policy`.
- **`bulkUpdateProperties` service** (§ 1.5.7, § 2.2.4.14): updates properties across multiple objects in a single call without throwing if an individual object fails.
- **`appendContentStream` service** (§ 1.5.8, § 2.2.4.19): appends chunks to a document content stream for large uploads.
- **Base type descriptions and query refinements** (Appendix D): added `cmis:description` to all base types, standardized `queryName` rules, added `cmis:isPrivateWorkingCopy`, clarified PWC latest-version semantics, and added `returnVersion` on `objectbyid` URI templates.
- **Approved Errata 01** (2015-09-19): incorporates editorial and normative errata fixes into the CMIS 1.1 OASIS Standard (for example `cmis:changeToken` optionality when change tokens are unsupported, `cmis:objectTypeId` and `localName` schema/prose alignment, `applyACLResponse`, `CONTAINS` escaping, and `allowableActions` key consistency).

### CMIS 1.0 (2010-05-01)

- Original OASIS Standard defining the core domain model (`cmis:document`, `cmis:folder`, optional `cmis:relationship` and `cmis:policy`), SQL-92 query subset, and two required repository bindings: Restful AtomPub Binding and Web Services Binding (§ 6 of CMIS 1.0).
- Lacks Browser Binding, `cmis:item`, `cmis:secondary`, type mutability, retentions/holds, `bulkUpdateProperties`, and `appendContentStream`.

## Upgrading

### `cmis-1.0` to `cmis-1.1`

1. **Update version reporting**: return `"1.1"` in `getRepositoryInfo` (`cmisVersionSupported`, § 2.1.1.2, § 2.2.2.2.2).
2. **Add 1.1 base-type metadata and properties**: expose `cmis:description` on base types, `cmis:isPrivateWorkingCopy` on document types, and (when supported) `cmis:item` and `cmis:secondary` base types (§ 2.1.3.1, § 2.1.8, § 2.1.9).
3. **Advertise 1.1 capabilities and features**: populate `capabilityCreatablePropertyTypes`, `capabilityNewTypeSettableAttributes`, `capabilityOrderBy`, and `extendedFeatures` in `getRepositoryInfo` (§ 2.1.1.1, § 2.1.1.3).
4. **Update XML namespaces and schemas**: keep the existing `200908` XML namespaces (unchanged between 1.0 and 1.1) while validating against the CMIS 1.1 Plus Errata 01 XSD/WSDL artifacts.
5. **Expose Browser Binding (recommended)**: add the JSON Browser Binding endpoints (`repositoryUrl`, `rootFolderUrl`, `cmisaction`) if serving web or lightweight HTTP clients (§ 5, § 6).
6. **Verify backward behavior**: confirm existing AtomPub and Web Services clients continue to work without regressions in `getObject`, `getChildren`, versioning, and query results.

## Preview

No preview line is listed. CMIS 1.1 Plus Errata 01 is the latest OASIS Standard.
