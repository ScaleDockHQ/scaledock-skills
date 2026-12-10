---
name: ebxml-regrep
description: >-
  OASIS ebXML RegRep 4.0: build and integrate registry-repository servers and clients with ebRIM metadata, ebRS protocols (REST, SOAP), and the ebMS/AS4 binding. Covers OASIS ebXML RegRep 4.0, OASIS ebXML RegRep 3.0 (legacy), and ebXML Messaging Protocol Binding for RegRep 1.0. Use when modeling RegistryObjects, ExtrinsicObjects, ClassificationSchemes, QueryManager/LifecycleManager requests, or RegRep over ebMS3/AS4. Triggers: ebXML RegRep, ebRIM, ebRS, RegistryObject, ExtrinsicObject, ebrr-ebms.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# OASIS ebXML RegRep

OASIS ebXML RegRep Version 4.0 defines the information model (ebRIM), service interfaces, and protocols (ebRS) for an integrated registry and repository storing arbitrary digital content (`RepositoryItem`) alongside standardized metadata (`RegistryObject`). Its companion specification, ebXML Messaging Protocol Binding for RegRep Version 1.0, binds RegRep 4.0 Registry Services to ebMS 3.0, AS4, and ebMS 2.0.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: server, client, plugin (query/validator/cataloger), or ebMS/AS4 MSH integrator.
- Conformance profile: `RegistryLite` or `RegistryFull` (Overview § 2).
- Target version: OASIS ebXML RegRep 4.0 (default) and ebXML Messaging Protocol Binding for RegRep 1.0 (default for ebMS/AS4 transport). OASIS ebXML RegRep 3.0 is legacy: read it and upgrade from it, never author it. See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS index for a newer revision or version line, and update the pins.

## Invariants

1. **Every RepositoryItem has a RegistryObject** (Overview § 1.5). A repository stores arbitrary digital content as `RepositoryItem` instances, and every `RepositoryItem` MUST have a `RegistryObject` (specifically an `ExtrinsicObject`) that describes it.
2. **Version-independent `lid` and version-unique `id`** (ebRIM § 2.7.2, ebRS § 4.3). Every `RegistryObjectType` MUST have a globally unique `lid` specified by the client on creation; all versions of a logical object MUST share the same `lid`, while `id` and `VersionInfo/@versionName` MUST be unique per version.
3. **Server-owned `objectType`, `status`, and `VersionInfo`** (ebRIM § 2.7.2, § 2.8.3, § 2.12.3). The server MUST assign `objectType` (for non-`ExtrinsicObjectType` instances), `status` (ignoring any client-supplied `status` on submit/update), `VersionInfo/@versionName`, and `ContentVersionInfo` (only when a `RepositoryItem` is present).
4. **Canonical ClassificationSchemes are immutable** (ebRIM § 1.5). Every conforming server MUST include the canonical `ClassificationScheme` definitions; deployments MAY add `ClassificationNode` instances, but normative canonical nodes MUST NOT be modified and MUST preserve their canonical `id`.
5. **Lifecycle mode and immutability rules** (ebRS § 3.1, § 3.2, § 3.3). `SubmitObjects` supports `CreateOrReplace` (default), `CreateOrVersion`, and `CreateOnly`. `UpdateObjects` MUST reject attempts to modify `id`, `lid`, or `objectType` with `InvalidRequestException` and MUST reject `CreateOnly`.
6. **Failures use faults in SOAP/REST, `ExceptionResponse` in ebMS** (ebRS § 1.2.2, Appendix A; ebrr-ebms § 2.5). `RegistryResponse/@status` MUST NEVER return `Failure`; SOAP bindings return protocol exceptions as SOAP Faults, whereas the ebMS binding MUST return `rs:Exception` inside `rs:RegistryResponse` as an `eb:UserMessage` with `eb:Action` set to `ExceptionResponse` (never a SOAP Fault).
7. **REST canonical URLs and query binding** (ebRS § 12.1, § 12.2). Servers MUST expose `GET /rest/registryObjects/{id}`, `GET /rest/repositoryItems/{id}`, and `/rest/search?queryId=...` returning a `query:QueryResponse` document when `format` is omitted or `application/x-ebrs+xml`.
8. **Dual-layer correlation and payload ordering in ebMS** (ebrr-ebms § 2.6, § 2.7). Two-way ebMS responses MUST correlate both `rs:RegistryResponse/@requestId` to request `@id` and `eb:RefToMessageId` to request `eb:MessageId`. In `eb:PayloadInfo`, the `eb:PartInfo` for the RegRep XML content MUST precede all other `eb:PartInfo` elements.

## Workflow

1. **Pick the version and conformance profile.** Default to OASIS ebXML RegRep 4.0 (`RegistryLite` or `RegistryFull`) and, when transporting over ebMS3/AS4, ebXML Messaging Protocol Binding for RegRep 1.0. Never author OASIS ebXML RegRep 3.0.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version(s) and conformance profile (`RegistryLite` vs `RegistryFull`) are recorded.
2. **Model metadata and content with ebRIM.** Define `RegistryObjectType` / `ExtrinsicObjectType` metadata, `SlotType` extensions, `AssociationType` links, and `ClassificationScheme` / `ClassificationNode` taxonomies using the `urn:oasis:names:tc:ebxml-regrep:xsd:rim:4.0` namespace.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every `RepositoryItem` has an `ExtrinsicObject`, `lid`/`id` rules hold, and canonical schemes are preserved.
3. **Implement services, queries, and bindings with ebRS.** Implement `QueryManager` (canonical queries, `ResponseOption`, iterative/federated flags), `LifecycleManager` (`SubmitObjects`, `UpdateObjects`, `RemoveObjects`), security, and REST/SOAP bindings.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ All applicable requirements for the chosen profile (`RegistryLite` or `RegistryFull`) and binding are satisfied.
4. **Apply the ebMS/AS4 binding** (when using ebXML Messaging). Map interfaces to Two-Way or One-Way MEPs, configure `eb:CollaborationInfo`, dual-layer correlation, `ExceptionResponse` error handling, and SOAP-with-Attachments `eb:PartInfo` ordering.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ `eb:Service`, `eb:Action`, correlation IDs, exception packaging, and `eb:PartInfo` ordering conform to ebrr-ebms 1.0 § 2.
5. **Upgrade from RegRep 3.0** (only when asked). Follow the upgrade checklist in `references/versions.md` to migrate namespaces (`3.0` -> `4.0`), schemas, and protocols.
   -> [`references/versions.md`](references/versions.md)
   ✓ Upgraded documents validate against RegRep 4.0 XSDs and preserve semantics.

## Verify before done

- [ ] All XML instances use the RegRep 4.0 namespaces (`urn:oasis:names:tc:ebxml-regrep:xsd:{rim,rs,lcm,query,spi}:4.0`, Overview § 1.6.1).
- [ ] Every applicable normative requirement in [`references/requirements.md`](references/requirements.md) holds for the selected role and conformance profile.
- [ ] `RegistryResponse/@status` never emits `Failure`; error handling matches the active transport binding (SOAP Fault vs ebMS `ExceptionResponse`).
- [ ] If using ebMS/AS4, both RegRep (`requestId`) and ebMS (`eb:RefToMessageId`) correlation and `eb:PartInfo` ordering are verified.

## Reference index

- **`references/versions.md`**: version lines (`regrep-4.0`, `regrep-3.0`, `ebrr-ebms-1.0`), conformance profiles, and 3.0-to-4.0 upgrade steps. Load for steps 1 and 5.
- **`references/requirements.md`**: normative requirements extracted with section numbers from Overview, ebRIM, ebRS, and ebrr-ebms 1.0. Load for steps 2, 3, and 4.

## Related skills

Install related spec skills by name, for example `npx skills add ScaleDockHQ/scaledock-skills --skill xacml`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [OASIS ebXML RegRep Version 4.0 Part 0: Overview Document](https://docs.oasis-open.org/regrep/regrep-core/v4.0/os/regrep-core-overview-v4.0-os.html): OASIS Standard, 25 January 2012, checked 2026-12-10.
- [OASIS ebXML RegRep Version 4.0 Part 1: Registry Information Model (ebRIM)](https://docs.oasis-open.org/regrep/regrep-core/v4.0/os/regrep-core-rim-v4.0-os.html): OASIS Standard, 25 January 2012, checked 2026-12-10.
- [OASIS ebXML RegRep Version 4.0 Part 2: Services and Protocols (ebRS)](https://docs.oasis-open.org/regrep/regrep-core/v4.0/os/regrep-core-rs-v4.0-os.html): OASIS Standard, 25 January 2012, checked 2026-12-10.
- [ebXML Messaging Protocol Binding for RegRep Version 1.0](https://docs.oasis-open.org/ebcore/ebrr-ebms/v1.0/cs01/ebrr-ebms-v1.0-cs01.html): Committee Specification 01, 09 March 2021, checked 2026-12-10.
