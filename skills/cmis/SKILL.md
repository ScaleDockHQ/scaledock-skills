---
name: cmis
description: >-
  OASIS CMIS 1.1: build and integrate content repositories using the CMIS domain model, query language, and AtomPub, Web Services, and Browser (JSON) bindings. Covers CMIS 1.1 (Plus Errata 01, current) and upgrades from CMIS 1.0 (legacy). Use when designing, implementing, consuming, or reviewing CMIS repositories or clients. Triggers: CMIS, Content Management Interoperability Services, AtomPub binding, Browser binding, cmisaction, cmis:document, cmis:folder, CMIS-SQL.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# CMIS

The Content Management Interoperability Services (CMIS) standard, published by OASIS, defines a domain model and three protocol bindings (AtomPub, Web Services, and Browser/JSON) for applications to work with content management repositories. With this skill the agent designs, implements, consumes, or reviews CMIS repositories and clients against the pinned specification text.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: repository (server) or client implementation, and which binding(s) apply (AtomPub, Web Services, Browser).
- Target version: CMIS 1.1 (default, incorporating Approved Errata 01). CMIS 1.0 is legacy: read it and upgrade from it, never author new repositories targeting 1.0. See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS CMIS TC index for a newer revision or version line, and update the pins.

## Invariants

1. **Normative text precedes schemas and examples** (§ 6). Normative prose in the specification takes precedence over the CMIS XML schemas, WSDL, and Orderly JSON schema, which in turn take precedence over examples.
2. **Required and optional protocol bindings** (§ 6). Repositories MUST implement both the AtomPub Binding and the Web Services Binding, and SHOULD implement the Browser Binding. Clients MAY implement any of the three bindings.
3. **Version string reporting** (§ 2.1.1.2, § 2.2.2.2.2). `getRepositoryInfo` MUST return `cmisVersionSupported` as a string matching the specification version (`"1.1"` for CMIS 1.1; `"1.0"` for CMIS 1.0).
4. **Fixed six-type base hierarchy** (§ 2.1.3.1). A CMIS repository MUST have the `cmis:document` and `cmis:folder` base types and MAY have `cmis:relationship`, `cmis:policy`, `cmis:item`, and `cmis:secondary`. Additional base types MUST NOT exist; custom types MUST inherit from one of these six base types.
5. **Single-rooted folder tree and unique path segments** (§ 2.1.5.2, § 2.1.5.3). Every folder except the root folder MUST have one and only one parent folder; a `pathSegment` token MUST NOT contain `/` and MUST uniquely identify the item within its folder.
6. **Private Working Copy (PWC) versioning state** (§ 2.1.13.5.1, § 2.1.13.6). On a PWC, `cmis:isPrivateWorkingCopy` MUST be `TRUE`, and `cmis:isLatestVersion` and `cmis:isLatestMajorVersion` MUST be `FALSE` until `checkIn` completes.
7. **SQL-92 query subset rules** (§ 2.1.14.2.2, § 2.1.14.2.3, § 2.1.14.2.5). Queries MUST include `SELECT` and `FROM`; joins MUST use explicit `JOIN` with equality predicates on single-valued properties (implicit `WHERE` joins MUST NOT be used); `ORDER BY` MAY reference only orderable columns present in `SELECT`.
8. **Binding transport and error contracts** (§ 3.1.5, § 4.1.1, § 4.1.3, § 4.1.4, § 5.2.1, § 5.2.2, § 5.2.10). AtomPub MUST map CMIS exceptions to HTTP status codes; Web Services MUST comply with WS-I Basic Profile 1.1 / Basic Security Profile 1.0, enable MTOM, and report errors via SOAP faults; Browser Binding MUST use HTTP `GET` for reads, HTTP `POST` (with `cmisaction` and `multipart/form-data` for content streams) for mutations, JSON for data, and HTTP status codes for errors.

## Workflow

1. **Pick the version.** Target CMIS 1.1 (Plus Errata 01) unless reading or upgrading an existing CMIS 1.0 deployment.
   -> [`references/versions.md`](references/versions.md)
   ✓ The target version is recorded (`cmis-1.1`), and no new CMIS 1.0 artifact is authored.
2. **Apply the pinned requirements.** Walk the normative requirements in [`references/requirements.md`](references/requirements.md) for the domain model, services, query grammar, and each binding in scope for the role.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable `MUST` / `REQUIRED` requirement is satisfied or explicitly noted as out of scope for the role, with its section number.
3. **Upgrade** (only when asked). Follow the CMIS 1.0 to CMIS 1.1 upgrade steps in [`references/versions.md`](references/versions.md).
   -> [`references/versions.md`](references/versions.md)
   ✓ `cmisVersionSupported` reports `"1.1"`, new 1.1 capabilities and bindings are declared accurately, and existing 1.0 clients remain compatible.

## Verify before done

- [ ] `getRepositoryInfo` reports `cmisVersionSupported` as `"1.1"` and accurately advertises optional capabilities (including `capabilityACL`, `capabilityChanges`, `capabilityRenditions`, `capabilityQuery`, `capabilityPWCUpdatable`, `capabilityCreatablePropertyTypes`, and `capabilityNewTypeSettableAttributes`).
- [ ] All base object types, property definitions, and query names comply with § 2.1.3–§ 2.1.9.
- [ ] Every implemented binding satisfies its transport, content-transfer, media-type, and exception-mapping requirements in [`references/requirements.md`](references/requirements.md).
- [ ] Conformance requirements in § 6 are met for the chosen role (repository vs. client).

## Reference index

- **`references/versions.md`**: CMIS 1.1 (Plus Errata 01) and CMIS 1.0 version lines, what changed in 1.1 and Errata 01, and upgrade steps from 1.0 to 1.1. Load for steps 1 and 3.
- **`references/requirements.md`**: normative requirements extracted from the pinned OASIS CMIS 1.1 Plus Errata 01 specification, organized by section. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [CMIS 1.1 Plus Errata 01](https://docs.oasis-open.org/cmis/CMIS/v1.1/errata01/os/CMIS-v1.1-errata01-os-complete.html): OASIS Standard Incorporating Approved Errata 01, 1.1 Plus Errata 01 (2015-09-19), checked 2026-12-10.
- [CMIS 1.1](https://docs.oasis-open.org/cmis/CMIS/v1.1/os/CMIS-v1.1-os.html): OASIS Standard, 1.1 (2013-05-23), checked 2026-12-10.
- [CMIS 1.0](https://docs.oasis-open.org/cmis/CMIS/v1.0/os/cmis-spec-v1.0.html): OASIS Standard, 1.0 (2010-05-01), checked 2026-12-10.
