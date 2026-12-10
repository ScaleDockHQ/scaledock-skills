# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, or upgrading from DSS Core 1.0 to DSS Core 2.0. Sources: the specification texts listed in [Sources](../SKILL.md#sources), checked 2026-12-10.

## Version lines

| Id             | Line             | Status    | Revision                                | Posture | Summary                                                                                 |
| -------------- | ---------------- | --------- | --------------------------------------- | ------- | --------------------------------------------------------------------------------------- |
| `dss-core-2.0` | DSS Core 2.0     | current   | Committee Specification 02 (2019-12-11) |         | Default core protocol: XML and JSON syntaxes, built-in async processing, typed schemas. |
| `dss-md-1.0`   | DSS Metadata 1.0 | current   | Committee Specification 02 (2019-12-11) |         | Companion service metadata schema and `/.well-known/dss-info` discovery.                |
| `dss-core-1.0` | DSS Core 1.0     | supported | OASIS Standard (2007-04-11)             |         | Legacy-deployed XML-only core protocol; use only when a named consumer requires 1.0.    |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `dss-core-2.0` for all new DSS signing and verification clients and servers, and pair it with `dss-md-1.0` when publishing or consuming service metadata.
- Use `dss-core-1.0` only when interoperating with an existing DSS 1.0 peer that cannot read DSS Core 2.0 XML or JSON messages.

## What changed

### DSS Core 2.0 (from DSS Core 1.0)

- **Multi-syntax model (XML and JSON)** (§ 2.2.5, § 2.2.6, § 2.3.1, § 8.1): defines parallel XML and JSON representations (`application/json` in addition to `application/xml` / `text/xml`) derived from a syntax-independent component model.
- **New XML namespaces** (§ 2.4): replaces `urn:oasis:names:tc:dss:1.0:core:schema` with `http://docs.oasis-open.org/dss-x/ns/core` (`dss2:`), `http://docs.oasis-open.org/dss-x/ns/base` (`dsb:`), and `http://docs.oasis-open.org/dss-x/ns/nsList` (`nsl:`), plus rewritten imported XMLDSIG and SAML schemas (`ds-rw:`, `saml-rw:`, `saml2-rw:`).
- **Removal of `xs:any` and `mixed` content** (§ 2.2.1, § 2.2.2, § 2.2.4): replaces untyped `xs:any` extension containers (`OptionalInputs`/`OptionalOutputs`) with explicitly typed per-operation components (`OptionalInputsSign`, `OptionalInputsVerify`, `OptionalOutputsSign`, `OptionalOutputsVerify`) extended via XML Schema `redefine` or JSON Schema `allOf`; replaces arbitrary payload `xs:any` with base64-encoded `Any` (§ 4.2.4); replaces XML `mixed="true"` content with an explicit `value` element.
- **Explicit XPath namespace mappings** (§ 2.2.3, § 4.1.1): introduces `NsPrefixMapping` (`dsb:NsPrefixMappingType`) so XPath expressions carry prefix-to-namespace mappings independently of XML namespace scope.
- **Built-in asynchronous processing** (§ 4.3.5, § 7): folds the DSS Asynchronous Processing profile (`PendingRequest`, `ResponseID`, `Pending` `ResultMajor`, `EnforceAsynchronousProcessing`) directly into the core specification.
- **Multi-signature cardinality and `ProblemReference`** (§ 4.2.7, § 4.3.2, § 4.3.3): allows profiles to use unbounded `SignatureObject` cardinality (core remains 0..1) and adds optional `ProblemReference` to `Result` for opaque server log correlation.
- **Decoupled TLS cipher suites** (§ 8.3): removes the hardcoded TLS 1.0 / 3DES cipher-suite mandates from DSS Core 1.0 § 6.3, leaving protocol and cipher-suite selection to deployment policy.

### DSS Metadata 1.0

- Introduces structured XML and JSON metadata (`Provider`, `Protocol`, `Profile`, `Operation`, `Parameter`, `Format`, `Policy`, `PolicyByRef`, `Extension`) and `/.well-known/dss-info` discovery (§ 3.1, § 4).

## Upgrading

### `dss-core-1.0` to `dss-core-2.0`

1. **Switch namespaces and schemas** (§ 2.4, § 11.1.2): change the root element namespace from `urn:oasis:names:tc:dss:1.0:core:schema` to `http://docs.oasis-open.org/dss-x/ns/core`, and adopt the rewritten `ds-rw:` / `saml-rw:` / `saml2-rw:` imports (or migrate to the DSS 2.0 JSON Schema).
2. **Migrate `OptionalInputs` and `OptionalOutputs`** (§ 2.2.1, § 4.3.1–§ 4.3.4): map generic DSS 1.0 optional containers to the typed DSS 2.0 sign/verify components, and wrap any custom `xs:any` payloads in the base64 `Any` component (§ 4.2.4).
3. **Replace mixed content and implicit XML namespaces** (§ 2.2.2, § 2.2.3, § 2.2.4): move mixed text nodes into explicit `value` fields and supply `NsPrefixMapping` entries alongside XPath expressions.
4. **Update transport headers and TLS configuration** (§ 8.1, § 8.3): keep `Content-Type` (`application/xml` or `application/json` for requests; `text/xml` or `application/json` for responses) and `Content-Length` accurate, and replace legacy DSS 1.0 TLS 1.0 / 3DES settings with modern TLS policy.
5. **Validate and preserve semantics** (§ 11.1): validate upgraded requests and responses against the DSS Core 2.0 XML or JSON schema and verify that `ResultMajor`/`ResultMinor` codes, `RequestID` correlation, and signature/timestamp verification outcomes remain equivalent.

## Preview

No preview line is listed. DSS Core 2.0 CS02 and DSS Metadata 1.0 CS02 are the newest published lines this skill tracks.
