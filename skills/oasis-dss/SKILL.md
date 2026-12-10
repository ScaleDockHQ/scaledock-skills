---
name: oasis-dss
description: >-
  OASIS DSS 2.0: remote signing, verification and metadata. Covers DSS Core 2.0 (JSON and XML, HTTP POST and SOAP 1.2, asynchronous processing), DSS Metadata 1.0 (`/.well-known/dss-info`), and DSS Core 1.0 (supported). Use when building or reviewing remote digital signature creation, verification, timestamping, or DSS service metadata clients and servers. Triggers: OASIS DSS, DSS-X, SignRequest, SignResponse, VerifyRequest, VerifyResponse, PendingRequest, dss-info.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# OASIS Digital Signature Service (DSS)

The OASIS Digital Signature Service (DSS) specifications define request/response protocols for remote creation and verification of XML and CMS digital signatures and timestamps, plus service metadata discovery. DSS Core 2.0 and DSS Metadata 1.0 are published by the OASIS DSS-X Technical Committee; DSS Core 1.0 is published by the OASIS DSS Technical Committee. With this skill, the agent builds, validates, reviews, or upgrades DSS clients, servers, payloads, and metadata documents against the pinned texts.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: DSS server, DSS client, or DSS metadata publisher/consumer.
- Target version: DSS Core 2.0 (default) and DSS Metadata 1.0 (default for service discovery). DSS Core 1.0 is supported for existing XML/SOAP consumers that cannot upgrade. See [`references/versions.md`](references/versions.md).
- Syntax and binding: JSON (`application/json`) or XML (`application/xml` / `text/xml`) over HTTP POST, or SOAP 1.2 (XML). Note that DSS Core 1.0 is XML-only.
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS DSS-X TC index for a newer revision or version line, and update the pins.

## Invariants

Every DSS implementation must satisfy the following normative requirements from the pinned OASIS specifications:

1. **Schema conformance and core namespace** (DSS Core 2.0 § 2.4, § 11.1.1, § 11.1.2; DSS Core 1.0 § 1.3). A conforming DSS 2.0 JSON document must be valid JSON validating against the DSS 2.0 JSON Schema; a conforming DSS 2.0 XML document must be well-formed, schema-valid XML with a single root element in `http://docs.oasis-open.org/dss-x/ns/core` (for DSS 1.0, `urn:oasis:names:tc:dss:1.0:core:schema`). If the prose and schema files disagree, the schema files take precedence.
2. **Request/response correlation** (DSS Core 2.0 § 4.2.10, § 4.2.11; DSS Core 1.0 § 2.10, § 2.11). When `RequestID` is present in a request, the server MUST return the same `RequestID` in the response.
3. **Result structure and major codes** (DSS Core 2.0 § 4.2.7; DSS Core 1.0 § 2.6). Every response MUST contain a `Result` component whose `ResultMajor` is a URI from the defined set (`Success`, `RequesterError`, `ResponderError`, `InsufficientInformation`, or `Pending` in DSS 2.0). In DSS 1.0, a `Success` response MUST also include a defined `ResultMinor` URI.
4. **Core `SignatureObject` cardinality** (DSS Core 2.0 § 4.3.2 `[DSS-4.3.2-1]`, § 4.3.3 `[DSS-4.3.3-1]`). For core use cases without a multi-signature profile, `SignatureObject` cardinality in `SignResponse` and `VerifyRequest` MUST be zero or one.
5. **Asynchronous polling contract** (DSS Core 2.0 § 4.3.5, § 7 `[DSS-7-1]`). When polling with `PendingRequest`, the client MUST provide the `ResponseID` received from the initial `Pending` response and MUST NOT include `Profile`; the client MUST NOT assume `RequestID` reuse. When processing completes, the server's `ResultMajor` MUST NOT be `Pending`.
6. **Signature verification and multi-signature handling** (DSS Core 2.0 § 6.1.1 `[DSS-6.1.1-1]`, § 6.1.3 `[DSS-6.1.3-1]`, § 6.2.1 `[DSS-6.2.1-1]`–`[DSS-6.2.1-2]`, § 6.3.1 `[DSS-6.3.1-1]`–`[DSS-6.3.1-2]`). If `SignatureObject` is omitted in XML verification, there MUST be a single `Document`. For CMS verification, a detached signature MUST have a single input document and an enveloping signature MUST NOT have any input documents. Any timestamps on a signature MUST be verified. If an input document contains multiple signatures, the server MUST either verify all of them or reject with `RequesterError` and `NotSupported`.
7. **HTTP POST and SOAP 1.2 transport bindings** (DSS Core 2.0 § 8.1 `[DSS-8.1-1]`–`[DSS-8.1-7]`, § 8.2 `[DSS-8.2-1]`–`[DSS-8.2-7]`; DSS Core 1.0 § 6.1, § 6.2). Over HTTP POST, requests MUST set `Content-Type` to `application/xml` or `application/json` (XML-only in DSS 1.0), responses MUST set `Content-Type` to `text/xml` or `application/json` with HTTP status `200` when returning a DSS response message, and `Content-Length` MUST be present and correct. Over SOAP 1.2, messages MUST use UTF-8, MUST NOT include extra elements in the SOAP body, and clients MUST NOT send a SOAP fault back on receiving a response.
8. **Metadata structure and discovery** (DSS Metadata 1.0 § 3.1.1–§ 3.1.4, § 4). A metadata `Provider` MUST contain `Name`, an online `Logo` URI, an ISO 3166-1 Alpha-2 `Region`, and one or more `Protocol` components, each with one or more `Profile` components and one or more `Operation` components. Unless another discovery mechanism is profiled, providers are RECOMMENDED to publish JSON (`application/json`) or XML (`application/xml`) metadata at `/.well-known/dss-info`.

## Workflow

1. **Pick the version and syntax.** Default to DSS Core 2.0 (JSON or XML) and DSS Metadata 1.0. Select DSS Core 1.0 only when interoperating with a named DSS 1.0 consumer.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version(s), syntax (JSON/XML), and transport binding (HTTP POST/SOAP 1.2) are recorded.
2. **Apply the normative requirements for the role.** Walk the requirements for signing, verification, asynchronous processing, bindings, and metadata that apply to the chosen role and version.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable normative requirement is implemented or explicitly documented as out of scope, with its section citation.
3. **Upgrade from DSS Core 1.0 to DSS Core 2.0** (only when asked). Update namespaces, replace `xs:any` and mixed content, add `NsPrefixMapping` where XPath expressions are used, and align optional input/output structures.
   -> [`references/versions.md`](references/versions.md)
   ✓ Upgraded payloads validate against the DSS Core 2.0 XML or JSON schemas without changing signing or verification semantics.

## Verify before done

- [ ] Payloads validate against the target version's schema and namespace (`http://docs.oasis-open.org/dss-x/ns/core` for DSS Core 2.0; `urn:oasis:names:tc:dss:1.0:core:schema` for DSS Core 1.0).
- [ ] Every applicable requirement in [`references/requirements.md`](references/requirements.md) holds for the chosen role and binding.
- [ ] Security considerations from DSS Core 2.0 § 10 (XML parsing/canonicalization, injection sanitization, safe JSON parsing without `eval()`) and TLS transport protection (§ 8.3) are addressed.
- [ ] Metadata documents, if produced, satisfy DSS Metadata 1.0 § 3.1 and § 4 (`/.well-known/dss-info`).

## Reference index

- **`references/versions.md`**: version lines (`dss-core-2.0`, `dss-md-1.0`, `dss-core-1.0`), when to use each, what changed in DSS Core 2.0, and DSS 1.0 to 2.0 upgrade steps. Load for steps 1 and 3.
- **`references/requirements.md`**: normative requirements with section citations and test assertion tags from DSS Core 2.0, DSS Metadata 1.0, and DSS Core 1.0. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>` (for example `http-semantics`, `well-known-uris`, `json`, or `xacml`).

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Digital Signature Service Core Protocols, Elements, and Bindings Version 2.0](https://docs.oasis-open.org/dss-x/dss-core/v2.0/cs02/dss-core-v2.0-cs02.html): Committee Specification 02, 2.0 CS02 (2019-12-11), checked 2026-12-10.
- [Digital Signature Service Metadata Version 1.0](https://docs.oasis-open.org/dss-x/dss-md/v1.0/cs02/dss-md-v1.0-cs02.html): Committee Specification 02, 1.0 CS02 (2019-12-11), checked 2026-12-10.
- [Digital Signature Service Core Protocols, Elements, and Bindings Version 1.0](https://docs.oasis-open.org/dss/v1.0/oasis-dss-core-spec-v1.0-os.html): OASIS Standard, 1.0 OS (2007-04-11), checked 2026-12-10.
