# Requirements from the pinned text

These normative requirements come from the pinned OASIS CMIS 1.1 Plus Errata 01 specification (`https://docs.oasis-open.org/cmis/CMIS/v1.1/errata01/os/CMIS-v1.1-errata01-os-complete.html`), read on 2026-12-10. Section numbers match the published document. Apply the requirements that match your role (repository or client) and binding(s).

## 1. Terminology and Conformance

- **§ 1.1 Terminology**: The key words `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`, `SHOULD`, `SHOULD NOT`, `RECOMMENDED`, `MAY`, and `OPTIONAL` are interpreted as described in RFC 2119.
- **§ 6 Conformance (General)**: An implementation conforms to CMIS 1.1 if it satisfies all `MUST` or `REQUIRED` level requirements in the specification and the cited portions of referenced specifications.
- **§ 6 Conformance (Precedence)**: Normative prose in the specification takes precedence over the CMIS Core/RestAtom/Messaging XML schemas, WSDL, and Browser Binding Orderly schema; those schemas take precedence over examples and non-normative outlines.
- **§ 6 Conformance (Bindings)**: Repositories `MUST` implement the AtomPub Binding and the Web Services Binding, and `SHOULD` implement the Browser Binding. Clients `MAY` implement the AtomPub Binding, the Web Services Binding, or the Browser Binding.

## 2.1 Domain Model — Data Model

- **§ 2.1.1.2 Implementation Information**: `getRepositoryInfo` `MUST` return implementation information including vendor name, product name, product version, root folder id, and `cmisVersionSupported` as a string matching the specification version (`"1.1"` for CMIS 1.1).
- **§ 2.1.2.1.3 Query Names**: All object types and properties `MUST` supply a string `queryName` attribute used for query and filter operations. It `MUST NOT` contain whitespace (`" "`) and `SHOULD NOT` contain characters that negatively interact with the query BNF grammar.
- **§ 2.1.3.1 Object-Type Hierarchy and Inheritance**: A CMIS repository `MUST` have the base types `cmis:document` and `cmis:folder`, and `MAY` have `cmis:relationship`, `cmis:policy`, `cmis:item`, and `cmis:secondary`. Additional base types `MUST NOT` exist; custom object-types `MAY` only be sub-types or descendant types of these six base types.
- **§ 2.1.3.2.1 Object-Type Definition Attributes**: All object-type definitions `MUST` contain the common attributes (including `id` and `parentId`). `parentId` `MUST` be "not set" for a base type.
- **§ 2.1.3.3.2 Property Definitions**: All property definitions `MUST` contain the common attributes (including `id` and `propertyType`). If two object-types define properties with the same `id`, their basic property definitions (property type, query name, cardinality) `MUST` be identical. On base types, the `queryName` `MUST` equal the property `id` (§ 2.1.4.3.3, § 2.1.5.4.2).
- **§ 2.1.4.3.1 Document Object-Types**: `versionable` and `contentStreamAllowed` (`notallowed`, `allowed`, `required`) `MUST` only apply to object-type definitions whose `baseId` is `cmis:document`.
- **§ 2.1.5.1–§ 2.1.5.3 Folders and Paths**: `cmis:folder` `MUST` be file-able. Every folder except the root folder `MUST` have one and only one parent folder; the root folder has no parent. A `pathSegment` token `MUST NOT` include `/` and `MUST` uniquely identify the item within its folder.
- **§ 2.1.6.1.1 Relationship Object-Types**: `allowedSourceTypes` and `allowedTargetTypes` `MUST` only apply to `cmis:relationship` types; when set, the relationship's source/target object `MUST` be one of the listed types.
- **§ 2.1.8.1.2 Item Object**: For `cmis:item`, the repository `MUST` return a value for `cmis:name` even if the item has no name (it `MAY` return the object id).
- **§ 2.1.10.1 Type Mutability**: When creating a property definition, the client `MUST` suggest a property definition `id`. Properties defined by the CMIS specification `MUST NOT` be modified, including constraints of any kind.
- **§ 2.1.12.3 Access Control**: Permission names returned by `getRepositoryInfo` `MUST` be unique within the permission definition list. In `permissionMapping`, if multiple permissions are listed for a key, a principal `MUST` be allowed to perform the operation if they hold ANY of the listed permissions.
- **§ 2.1.13.5–§ 2.1.13.6 Versioning & PWC**: On a Private Working Copy (PWC), `cmis:isPrivateWorkingCopy` `MUST` be `TRUE`, and `cmis:isLatestVersion` and `cmis:isLatestMajorVersion` `MUST` be `FALSE`. If `capabilityPWCUpdatable` is supported, authorized users `MUST` be allowed to modify the PWC via object services; otherwise updates happen only during `checkIn`. Discarding a check-out (`cancelCheckOut` or `deleteObject` on PWC) `MUST` delete the PWC and set `cmis:isVersionSeriesCheckedOut` to `FALSE` on other versions. The document produced by `checkIn` `MUST` be the latest version (and latest major version when `major` is `TRUE`).
- **§ 2.1.14.2 Query Language**: Queries are a SQL-92 subset and `MUST` include `SELECT` and `FROM` (`WHERE` and `ORDER BY` are optional). `SELECT *` `MUST` return all single-valued properties of the `FROM` virtual tables and `SHOULD` return multi-valued properties. Joins `MUST` use explicit `JOIN` with equality predicates on single-valued properties; implicit joins in `WHERE` `MUST NOT` be used. `ORDER BY` `MAY` only reference orderable columns present in `SELECT`.
- **§ 2.1.15.3–§ 2.1.15.4 Change Log**: Repositories supporting change logs `MUST` expose `latestChangeLogToken` in `getRepositoryInfo`, expose at least `objectId` (and change type/time) per change event, and indicate via `capabilityChanges` whether updated properties are included.
- **§ 2.1.16.2.1 Client-Managed Retentions**: A new expiration date `SHALL` only be assigned if it is current or in the future (never in the past). If an expiration date is already assigned, the repository `SHALL` enforce the prolongation rule and `MUST` prevent shortening the retention time.

## 2.2 Domain Model — Services

- **§ 2.2.1.1 Paging**: `maxItems` sets the maximum items to return; the repository `MUST NOT` exceed it. `skipCount` (default `0`) is the number of potential results the repository `MUST` skip before returning results.
- **§ 2.2.1.2 Common Filters**: Property `filter` takes property `queryName` values (not property ids), using `<secondaryTypeQueryName>.<propertyQueryName>` for secondary type properties. Defaults: `includeRelationships` = `none`, `includePolicyIds` = `FALSE`, `renditionFilter` = `"cmis:none"`, `includeACL` = `FALSE`, `includeAllowableActions` = `FALSE`.
- **§ 2.2.2.2–§ 2.2.2.8 Repository Services**: `getRepositoryInfo` `MUST` return `cmisVersionSupported` = `"1.1"`. `getTypeChildren` without `typeId` `MUST` return all base object-types. `getTypeDescendants` without `typeId` `MUST` return all types and `MUST` ignore `depth`. `deleteType` `MUST` fail if object instances of that type exist.
- **§ 2.2.4 Object Services**: `createDocument`, `createPolicy`, and `createItem` `MUST` include `folderId` if the repository does not support unfiling. `bulkUpdateProperties` `MUST NOT` throw if an individual object update fails; failed object ids `MUST` be omitted from the returned list (§ 2.2.4.14). `deleteTree` `MUST` leave any undeletable child/descendant in a valid domain-model state (§ 2.2.4.17). `setContentStream` with `overwriteFlag=FALSE` `MUST` only set the stream if none currently exists (§ 2.2.4.18). Repositories that do not support `appendContentStream` `MUST` throw `notSupported` (§ 2.2.4.19).
- **§ 2.2.6.1 Discovery (`query`)**: If `capabilityAllVersionsSearchable` is not supported, `searchAllVersions` `MUST` be `FALSE`. If `SELECT` spans multiple virtual tables, `includeRelationships` `MUST` be `none`.
- **§ 2.2.7 Versioning Services**: If a PWC was created via `createDocument`, `cancelCheckOut` `MUST` delete the created document (§ 2.2.7.2). `getAllVersions` returns versions sorted by `cmis:creationDate` descending; if an accessible PWC exists, it `MUST` be returned first (§ 2.2.7.6).
- **§ 2.2.10.2 ACL Services**: `getACL` `MUST` be supported when `capabilityACL` is `discover` or `manage`. Clients `MUST NOT` assume returned ACEs can be passed directly back to `applyACL`.

## 3. AtomPub Binding

- **§ 3.1.3–§ 3.1.4 Formats & Arguments**: Implementations `MUST` support the CMIS AtomPub media types (honoring `Accept`) and `MUST` support optional service arguments as HTTP query string parameters.
- **§ 3.1.5 & § 3.2.3 Errors & HTTP Status Codes**: CMIS exceptions `MUST` be mapped to their corresponding HTTP status codes (for example `invalidArgument` -> `400`, `permissionDenied` -> `403`, `objectNotFound` -> `404`, `notSupported` -> `405`, `constraint`/`contentAlreadyExists`/`nameConstraintViolation`/`updateConflict`/`versioning` -> `409`, `runtime` -> `500`), and `415 Unsupported Media Type` / `422 Unprocessable Entity` `MUST` be returned when POST media types are unsupported or unprocessable.
- **§ 3.2.2 HTTP OPTIONS**: If a repository supports `OPTIONS`, it `MUST` at least return the HTTP methods specified for that resource in the `Allow` header.
- **§ 3.4.1.3.6 `cmisra:content`**: On submission of an Atom entry, `cmisra:content` `MUST` take precedence over `atom:content`. On response, repositories `MUST` use `atom:content` to return document content.
- **§ 3.4.3 Link Relations**: `service` `MUST` point to an AtomPub service document with a single workspace for the containing repository; `describedby` `MUST` point to an Atom entry describing the resource's type; hierarchy `up` link `MUST NOT` appear on base type definitions or the root folder; CMIS-specific link relations (such as `http://docs.oasis-open.org/ns/cmis/link/200908/allowableactions` and `.../relationships`) `MUST` point to their respective CMIS resources.
- **§ 3.7.1 Service Document & URI Templates**: Repositories `MUST` provide the required URI templates (`objectbyid`, `objectbypath`, `typebyid`, `query`). On `objectbyid`, `returnVersion` absent or `'this'` `MUST` invoke `getObject`; `'latest'` `MUST` invoke `getObjectOfLatestVersion(major=FALSE)`.

## 4. Web Services Binding

- **§ 4.1.1 WS-I Compliance**: A CMIS Web Services binding `MUST` comply with WS-I Basic Profile 1.1 and WS-I Basic Security Profile 1.0.
- **§ 4.1.3 Content Transfer**: All endpoints of the Web Services binding `MUST` be MTOM enabled.
- **§ 4.1.4 Reporting Errors**: Services `MUST` report errors via SOAP faults using the `CMIS-Messaging.xsd` fault structure (error code and error message) and service WSDL fault messages.

## 5. Browser Binding

- **§ 5.2.1–§ 5.2.2 Protocol & JSON**: HTTP `MUST` be used; HTTP `GET` `MUST` be used for reading content and HTTP `POST` `MUST` be used for creating, updating, and deleting content (`HTTPS` is `RECOMMENDED` for non-public data). JSON (RFC 4627) `MUST` be used to represent CMIS objects.
- **§ 5.2.6 Multipart Forms**: HTTP `POST` of `multipart/form-data` (RFC 2388 / RFC 1867) `MUST` be used to update content streams.
- **§ 5.2.7 Unset Properties**: The JSON value `null` `MUST` be used by the server when returning properties in a "value not set" state.
- **§ 5.2.10 Error Handling**: HTTP status codes `MUST` indicate success or failure (`invalidArgument` -> `400`, `permissionDenied` -> `403`, `objectNotFound` -> `404`, `notSupported` -> `405`, `runtime` -> `500`, etc.). Repositories `SHOULD` return the JSON error object; when present it `MUST` include the `exception` string property naming the CMIS exception.
- **§ 5.3.1 Service URL**: The Service URL `MUST` return repository info for all available repositories, each including `repositoryUrl` and `rootFolderUrl`.
- **§ 5.4.4 HTML Forms**: An HTML form used to `POST` CMIS content `MUST` include a case-insensitive `cmisaction` control. Single-value properties use `propertyId[<propIndex>]` and `propertyValue[<propIndex>]` (omitting `propertyValue` to unset). An empty `changeToken` control `MUST` be treated as not set.
