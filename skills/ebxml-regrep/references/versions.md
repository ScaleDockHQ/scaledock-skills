# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, or upgrading. Sources: the OASIS specification texts listed in [Sources](../SKILL.md#sources), checked on 2026-12-10.

## Version lines

| Id              | Line                                            | Status  | Revision                                | Posture | Summary                                                                                |
| --------------- | ----------------------------------------------- | ------- | --------------------------------------- | ------- | -------------------------------------------------------------------------------------- |
| `regrep-4.0`    | OASIS ebXML RegRep 4.0                          | current | OASIS Standard (2012-01-25)             |         | Default core line: Overview (Part 0), ebRIM (Part 1), ebRS (Part 2), XSD, WSDL, XML.   |
| `regrep-3.0`    | OASIS ebXML RegRep 3.0                          | legacy  | OASIS Standard (superseded by 4.0)      |         | Superseded by RegRep 4.0 (Overview cover notice). Read and upgrade from; never author. |
| `ebrr-ebms-1.0` | ebXML Messaging Protocol Binding for RegRep 1.0 | current | Committee Specification 01 (2021-03-09) |         | Default messaging binding for RegRep 4.0 over ebMS 3.0, AS4, and ebMS 2.0.             |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `regrep-4.0` for all new registry-repository metadata, services, REST bindings, and SOAP bindings.
- Choose a conformance profile from Overview § 2: `RegistryLite` (core queries, `SubmitObjects`, `RemoveObjects`, canonical REST URLs, SOAP binding, SOAP message security, default access control, audit trail, NLS) or `RegistryFull` (adds `UpdateObjects`, version control, iterative/federated queries, `depth`, validator/cataloger plugins, subscriptions/notifications, replication, custom XACML policies, TLS, and message confidentiality).
- Add `ebrr-ebms-1.0` whenever RegRep 4.0 Registry Services are exchanged over ebMS 3.0, the AS4 profile, or ebMS 2.0 (via the ebMS 2.0-to-3.0 compatibility mapping in ebMS3 Core Appendix F; ebrr-ebms § 2.8).
- Treat `regrep-3.0` artifacts only as migration inputs.

## What changed

### OASIS ebXML RegRep 4.0

- Replaces and supersedes OASIS ebXML RegRep 3.0 (Overview cover notice).
- Defines the 4.0 XML namespaces (`urn:oasis:names:tc:ebxml-regrep:xsd:{lcm,query,rim,rs,spi}:4.0` and corresponding WSDL 4.0 namespaces; Overview § 1.6.1).
- Introduces two explicit server conformance profiles: `RegistryLite` and `RegistryFull` (Overview § 2).
- Adds a Core REST binding (`GET /rest/registryObjects/{id}`, `GET /rest/repositoryItems/{id}`, `/rest/search`) alongside SOAP/WSDL bindings (ebRS § 12, § 13).
- Adds parameterized queries, canonical query functions, `UpdateObjects` with XPath 1.0 selectors, BPMN 2.0 governance collaborations, and pluggable SPI interfaces (ebRS § 1.3, § 2, § 3.2, § 9).

### ebXML Messaging Protocol Binding for RegRep 1.0

- Published 09 March 2021 as OASIS Committee Specification 01 by the OASIS ebXML Core (ebCore) TC.
- Layers unmodified RegRep 4.0 XML schemas over unmodified ebMS 3.0 / AS4 / ebMS 2.0 MSHs (ebrr-ebms § 2.2, § 2.8).
- Identifies version 1.0 at runtime via `eb:Service/@type="urn:oasis:names:tc:ebcore:ebrs:ebms:binding:1.0"` (ebrr-ebms § 2.4, § 2.8).

## Upgrading

### `regrep-3.0` to `regrep-4.0`

1. Update XML namespaces from the 3.0 URIs to the 4.0 URIs declared in Overview § 1.6.1 (`urn:oasis:names:tc:ebxml-regrep:xsd:{rim,rs,lcm,query,spi}:4.0`).
2. Align `RegistryObject` metadata with 4.0 rules: ensure client-supplied `lid` on creation, treat `status` and `VersionInfo/@versionName` as server-assigned, and encode remote `objectReferenceType` values using canonical REST URLs (ebRIM § 2.7.2, § 2.9.3.3).
3. Migrate ad-hoc and stored queries to the 4.0 parameterized `QueryRequest` / `Query` / `ResponseOption` structure and canonical query IDs (ebRS § 2.2–§ 2.21).
4. Replace 3.0 lifecycle update patterns with 4.0 `SubmitObjects` modes (`CreateOrReplace`, `CreateOrVersion`, `CreateOnly`) or `UpdateObjects` actions (`Insert`, `Update`, `Delete`) (ebRS § 3.1, § 3.2).
5. Validate all migrated XML payloads against the RegRep 4.0 Part 3 XML Schemas and verify conformance against either `RegistryLite` or `RegistryFull` (Overview § 2).

## Preview

No preview line is listed. `regrep-4.0` (OASIS Standard) and `ebrr-ebms-1.0` (Committee Specification 01) are the newest lines tracked by this skill.
