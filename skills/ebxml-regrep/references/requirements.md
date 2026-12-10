# Normative requirements from the pinned specifications

Verified against OASIS ebXML RegRep Version 4.0 (2012-01-25) and ebXML Messaging Protocol Binding for RegRep Version 1.0 CS01 (2021-03-09), 2026-12-10. Every requirement below cites its source document and section number.

## Part 0: Overview Document

Source: https://docs.oasis-open.org/regrep/regrep-core/v4.0/os/regrep-core-overview-v4.0-os.html

- **§ 1.5 RepositoryItems and RegistryObjects.** Every `RepositoryItem` MUST have a `RegistryObject` that describes it; standardized metadata (`RegistryObject`) MUST be used to describe `RepositoryItem` instances stored in the repository.
- **§ 1.6.1 Namespaces Defined.** RegRep 4.0 defines five XSD namespaces:
  - `lcm`: `urn:oasis:names:tc:ebxml-regrep:xsd:lcm:4.0`
  - `query`: `urn:oasis:names:tc:ebxml-regrep:xsd:query:4.0`
  - `rim`: `urn:oasis:names:tc:ebxml-regrep:xsd:rim:4.0`
  - `rs`: `urn:oasis:names:tc:ebxml-regrep:xsd:rs:4.0`
  - `spi`: `urn:oasis:names:tc:ebxml-regrep:xsd:spi:4.0`
- **§ 1.10 XML Descriptions.** The canonical data in `xsd/minDB` MUST be supported within every ebXML RegRep server.
- **§ 2 Conformance.** Defines two server conformance profiles: `RegistryLite` (minimum required functionality) and `RegistryFull` (all `RegistryLite` features plus advanced features). Any feature required for `RegistryLite` is also required for `RegistryFull`.
  - `RegistryLite` requires: default `application/x-ebrs+xml` query format, local/stored/plugin queries (§ 2.1); `SubmitObjects` and `RemoveObjects` (§ 2.2); default governance process (§ 2.8); SOAP message security, user registration, authentication, default access control policy, audit trail (§ 2.9); Native Language Support (§ 2.10); canonical REST URLs and basic REST query invocation (§ 2.11); SOAP bindings for `QueryManager` and `LifecycleManager` (§ 2.12).
  - `RegistryFull` adds: iterative and federated queries, `depth` parameter, canonical query functions (§ 2.1); `UpdateObjects` (§ 2.2); version control (§ 2.3); Validator and Cataloger interfaces (§ 2.4–§ 2.5); subscriptions and notifications (§ 2.6); remote references, replication, federations (§ 2.7); custom governance (§ 2.8); TLS, message confidentiality, custom XACML policies (§ 2.9); full REST query parameters (§ 2.11).

## Part 1: Registry Information Model (ebRIM)

Source: https://docs.oasis-open.org/regrep/regrep-core/v4.0/os/regrep-core-rim-v4.0-os.html

- **§ 1.4 Extending ebRIM.** Servers MUST support extended types derived directly or indirectly from `RegistryObjectType` equivalently to pre-defined types (submit, update, versioning, removal) and MUST faithfully persist and return all extension attributes and elements without information loss.
- **§ 1.5 Canonical ClassificationSchemes.** Canonical `ClassificationScheme` definitions MUST be present in all conforming servers. They MAY be extended with additional `ClassificationNode` instances, but normatively defined canonical nodes MUST NOT be modified and MUST preserve their canonical `id` attributes.
- **§ 2.2.3 LocalizedStringType.** Each `LocalizedStringType` instance MUST have a `value` attribute.
- **§ 2.4.3 SlotType.** The `name` attribute of a `SlotType` MUST be unique among all sibling slots within its parent object.
- **§ 2.5.2 ValueType.** For `CollectionValueType`, `collectionType` MUST reference a `ClassificationNode` in `CollectionTypeScheme`, and the server MUST enforce: `List` (maintain order), `Set` (disallow duplicates), `Sorted Set` (disallow duplicates and maintain alphanumeric sort order in server default locale), and `Bag` (allow duplicates; MAY not maintain order).
- **§ 2.7.2 RegistryObjectType.**
  - Every `RegistryObjectType` MUST have a `lid` (Logical Id). All versions of a logical `RegistryObject` MUST share the same `lid`, whereas `id` MUST be unique per version. Clients MUST specify a globally unique, unused `lid` when creating the original version.
  - `objectType` MUST reference a `ClassificationNode` in the canonical `ObjectType` scheme. Servers MUST assign `objectType` for all non-`ExtrinsicObjectType` instances; if omitted on an `ExtrinsicObject`, the server MUST set it to the canonical `ExtrinsicObject` node `id`.
  - `status` MUST be assigned by the server; servers MUST ignore client-supplied `status` during submission or update and MUST return the correct `status` in responses.
  - Servers MUST set `VersionInfo` with a `versionName` unique across all versions of that logical `RegistryObjectType`.
- **§ 2.8.3 VersionInfoType.** Servers MUST persist any client-specified `userVersionName` unaltered, and MUST automatically generate `versionName` uniquely per `lid`.
- **§ 2.9.3.3 Encoding of `objectReferenceType`.** Static or dynamic references to remote targets MUST be encoded as the target's Canonical URL as defined by the REST binding in ebRS.
- **§ 2.11.2 DynamicObjectRefType.** The `Query` element MUST match zero or one `RegistryObjectType` instances; if it matches more than one, the server MUST return a `ConfigurationException` fault.
- **§ 2.12.3 ExtrinsicObjectType.** Servers MUST set `ContentVersionInfo` (with a unique `versionName`) when a `RepositoryItem` is present and MUST NOT set `ContentVersionInfo` when no `RepositoryItem` is present. Client libraries MUST convert a local `repositoryItemRef` into a `repositoryItem` before submission.
- **§ 2.14.3 RegistryPackageType.** Servers MUST replace `RegistryObjectList` members with `AssociationType` instances of type `urn:oasis:names:tc:ebxml-regrep:AssociationType:HasMember` (`sourceObject` = package `id`, `targetObject` = member `id`).
- **§ 3.2–§ 3.3.3 AssociationType.** Every `Association` MUST have `sourceObject`, `targetObject`, and `type` (referencing a `ClassificationNode` in the canonical `AssociationType` scheme).
- **§ 4.2.3 ClassificationSchemeType.** On submission, clients MUST declare `isInternal` (internal vs external taxonomy) and `nodeType` (referencing a `ClassificationNode` in the canonical `NodeType` scheme).
- **§ 4.3.2 ClassificationNodeType.** Every `ClassificationNodeType` MUST have a `code` attribute unique among immediate sibling nodes under the same parent `TaxonomyElementType`.

## Part 2: Services and Protocols (ebRS)

Source: https://docs.oasis-open.org/regrep/regrep-core/v4.0/os/regrep-core-rs-v4.0-os.html

- **§ 1.2.2 RegistryResponseType.** `status` MUST reference a `ClassificationNode` in the canonical `ResponseStatusType` scheme. `Failure` MUST NEVER be returned; servers MUST signal failure conditions by returning an appropriate fault message.
- **§ 2.2.1 QueryRequest.**
  - `depth`: `0` (default) returns only matching objects; `N > 0` also returns objects reachable within `N` reference hops; `-1` returns the full transitive closure.
  - `federated` (default `false`) and `federation`: when routing a federated query to another server, the routing server MUST set `federated="false"` and omit `federation` to prevent infinite loops (also § 8.3).
  - `matchOlderVersions`: `false` (default) MUST return only the latest matched version; `true` MUST return all matched versions.
- **§ 2.2.3 ResponseOption.** If the requested `returnType` (`ObjectRef`, `RegistryObject`, `LeafClass`, `LeafClassWithRepositoryItem`) does not match the result type, the server MUST use the closest semantically valid `returnType`.
- **§ 2.2.4–§ 2.2.5 QueryResponse and Iterative Queries.** Servers MUST include `RegistryObjectList` in `QueryResponse` even when empty, MUST return at most `maxResults` items starting at `startIndex`, and MUST return deterministic results for identical requests when registry state has not changed.
- **§ 2.22 & § 2.24 Query Functions.** Query expressions or parameter values containing function calls MUST delimit non-function parts with `#@` and `@#` (or include `#@@#` if only function calls appear). Innermost nested functions MUST be evaluated first. Clients MUST use the `rs:` prefix for canonical functions (`rs:currentTime`, `rs:currentUserId`, `rs:relativeTime`, `rs:getClassificationNode`) and pass parameters in declared order.
- **§ 3.1 SubmitObjects Protocol.**
  - `checkReferences="true"` MUST verify all references and return `UnresolvedReferenceException` on unresolved targets; `false` (default) MUST NOT perform this check.
  - `mode`: `CreateOrReplace` (default) creates if absent or replaces if `id` exists (both `id` and `lid` required); `CreateOrVersion` creates if both `id` and `lid` are absent, versions if `id` exists, and throws `InvalidRequestException` if `id` is absent while `lid` exists; `CreateOnly` generates a UUID URN if `id` is omitted and throws `ObjectExistsException` if `id` or `lid` already exists.
  - Servers MUST record a single `AuditableEvent` for the request.
- **§ 3.2 UpdateObjects Protocol.**
  - Servers MUST return `InvalidRequestException` if a client attempts to update `id`, `lid`, or `objectType`, or if `mode="CreateOnly"` is specified.
  - Servers MUST minimally support XPath 1.0 for `Selector` and implicitly bind `rim:`, `query:`, `rs:`, `lcm:`, `spi:`.
  - `ValueHolder` MUST be present for `Insert` and `Update` modes and MUST NOT be present for `Delete` mode.
- **§ 3.3 RemoveObjects Protocol.** `checkReferences="true"` MUST return `ReferencesExistException` if external references remain (unless referencing objects are removed in the same request). `deletionScope` MUST reference `DeletionScopeType`: `DeleteRepositoryItemOnly` deletes only the `RepositoryItem`, while `DeleteAll` (default) deletes both `RegistryObject` and `RepositoryItem`.
- **§ 7.3–§ 7.7 Subscription and Notification.** Notifications MUST include only events affecting objects matching the subscription's selector query and MUST NOT include unrelated objects. `DeliveryInfo` MUST include a WS-Addressing `NotifyTo` EPR. Clients wishing to receive push notifications via SOAP or REST MUST implement `NotificationListener`; clients MAY pull via `GetNotification`.
- **§ 8.2–§ 8.3 Multi-Server Features.** Local replicas MUST carry a `Slot` named `urn:oasis:names:tc:ebxml-regrep:rim:RegistryObject:home` (which MUST NOT appear on local objects at their home server). Clients MUST NOT update replicas via `SubmitObjects` or `UpdateObjects` (server MUST return `InvalidRequestException`). Federated queries that encounter member errors MUST return `status` = `PartialSuccess` with an `Exception` sub-element per failed member.
- **§ 10 Security Features.** Servers MUST provide message integrity, MUST support WS-Security (`[WSS-CORE]`) on SOAP bindings with at least one standard token profile, MUST authenticate requests, and MUST enforce the default access control policy from ebRIM § 10 (with optional XACML binding).
- **§ 12 REST Binding.**
  - Canonical URLs (§ 12.1): `GET /rest/registryObjects/{id}` and `GET /rest/repositoryItems/{id}`, subject to access control.
  - Query Protocol REST Binding (§ 12.2): `/rest/search?queryId={id}(&{param}={val})*`. If `queryId` is omitted, it defaults to `urn:oasis:names:tc:ebxml-regrep:query:FindObjectById`. Query function delimiters (`#@`, `@#`, parentheses) MUST be URL-encoded (RFC 3986 / RFC 3629). Responses MUST be `QueryResponse` documents with `query:QueryResponse` as root when `format` is omitted or `application/x-ebrs+xml`.
- **§ 13 SOAP Binding and Appendix A.** WSDL 1.1 definitions in Part 4 are normative. Servers sending SOAP `Notification` messages MUST include WS-Addressing SOAP headers (`wsa:MessageID`, `wsa:ReplyTo`, `wsa:To`, `wsa:Action`) conforming to `[WSA-SOAP]`. Protocol exceptions MUST be returned as SOAP Fault messages in the SOAP binding.

## Companion: ebXML Messaging Protocol Binding for RegRep Version 1.0

Source: https://docs.oasis-open.org/ebcore/ebrr-ebms/v1.0/cs01/ebrr-ebms-v1.0-cs01.html

- **§ 2.2 Layering Approach.** Uses loose coupling: unmodified ebMS MSHs (configured via P-Modes) exchange unmodified RegRep 4.0 XML schemas.
- **§ 2.3 Registry Interface (MEP Mapping).**
  - Two-Way MEP: `QueryManager`, `LifecycleManager`, `Validator`, `Cataloger` (operation input = leg 1; output or fault = leg 2).
  - One-Way MEP: `Notification`.
  - AS4 is limited to asynchronous HTTP and does not support Two-Way Sync; use Two-Way/Push-and-Push for AS4.
- **§ 2.4 Collaboration Information.** `eb:Service/@type` SHOULD be `urn:oasis:names:tc:ebcore:ebrs:ebms:binding:1.0`. Recommended `eb:Service` and `eb:Action` values (Table 1):
  - `QueryManager`: `ExecuteQueryRequest` / `ExecuteQueryResponse`
  - `LifecycleManager`: `SubmitObjectsRequest` / `SubmitObjectsResponse`, `UpdateObjectsRequest` / `UpdateObjectsResponse`, `RemoveObjectsRequest` / `RemoveObjectsResponse`
  - `Validator`: `ValidateObjectsRequest` / `ValidateObjectsResponse`
  - `Cataloger`: `CatalogObjectsRequest` / `CatalogObjectsResponse`
  - `Notification`: `OnNotificationRequest` (One-Way)
- **§ 2.5 Exceptions.** Processing errors MUST be returned as an `rs:Exception` child of `rs:RegistryResponse` carried as the payload of an ebMS3/AS4 `eb:UserMessage` (MUST NOT be returned as a `rs:RegistryException` SOAP Fault). In error response user messages, `eb:Action` in `eb:CollaborationInfo` MUST be set to `ExceptionResponse`.
- **§ 2.6 Correlation.** Two-Way responses MUST carry independent correlation at both layers: `rs:RegistryResponse/@requestId` MUST equal the request's `@id`, and `eb:MessageInfo/eb:RefToMessageId` MUST equal the request's `eb:MessageInfo/eb:MessageId`.
- **§ 2.7 Packaging.** An ebXML message MUST include `eb:PartInfo` elements in `eb:PayloadInfo` for all payload parts, and the `eb:PartInfo` for the RegRep XML content MUST precede all other `eb:PartInfo` elements. If the RegRep XML content is in the SOAP Body, `href` MUST be absent; if it is in a separate MIME part (SOAP Body empty), `href` MUST reference its MIME Content-ID.
- **§ 2.8 Versions & § 3 Security.** Compatible with ebMS 3.0, AS4, and ebMS 2.0 (via ebMS3 Core Appendix F mapping). Exchanges SHOULD use WS-Security (`[WSSSMS]`) and/or TLS 1.3 (`[RFC8446]`).
- **§ 4 Conformance.** A conformant implementation MUST conform to a supported ebMS version (§ 2.8), MUST conform to RegRep 4.0 ebRS, and MUST satisfy all mandatory requirements in § 2.
