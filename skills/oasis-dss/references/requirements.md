# Requirements from the pinned texts

Normative requirements extracted from the pinned OASIS DSS specifications (checked 2026-12-10). Apply every requirement that matches your role (server, client, or metadata publisher/consumer) and target version. Bracketed tags such as `[DSS-8.1-1]` are the specification's own test assertion identifiers.

## DSS Core 2.0

Source: https://docs.oasis-open.org/dss-x/dss-core/v2.0/cs02/dss-core-v2.0-cs02.html

### Schema, namespaces, and conformance

- **§ 2.4 Schema Organization and Namespaces.** The core schemas use XML namespaces `http://docs.oasis-open.org/dss-x/ns/core` (`dss2:`), `http://docs.oasis-open.org/dss-x/ns/base` (`dsb:`), and `http://docs.oasis-open.org/dss-x/ns/nsList` (`nsl:`). In the case of a disagreement between the schema files and the prose document, the schema files SHALL take precedence.
- **§ 11.1.1 Conformance for JSON format `[DSS-11.1.1-1]`.** A JSON DSS document conforms if it (1) is valid JSON and (2) validates against the DSS 2.0 JSON Schema.
- **§ 11.1.2 Conformance for XML format `[DSS-11.1.2-1]`.** An XML DSS document conforms if it (1) is well-formed XML, (2) consists of a single root element defined in `http://docs.oasis-open.org/dss-x/ns/core`, and (3) is valid XML against the DSS 2.0 XML Schema.
- **§ 11.1.3–§ 11.1.4 Conformance for DSS Server / Client `[DSS-11.1.3-1]`, `[DSS-11.1.4-1]`.** A DSS server or client conforms if it fulfils all requirements on servers or clients stated in the normative sections of the specification.

### Core protocol structures

- **§ 4.2.7 Component `Result`.** `ResultMajor` MUST contain one URI from the set:
  - `urn:oasis:names:tc:dss:1.0:resultmajor:Success`
  - `urn:oasis:names:tc:dss:1.0:resultmajor:RequesterError`
  - `urn:oasis:names:tc:dss:1.0:resultmajor:ResponderError`
  - `urn:oasis:names:tc:dss:1.0:resultmajor:InsufficientInformation`
  - `urn:oasis:names:tc:dss:1.0:profiles:asynchronousprocessing:resultmajor:Pending`
    Optional `ResultMinor`, if present, MUST contain a URI; optional `ResultMessage` MUST satisfy `InternationalString` (§ 4.2.1); optional `ProblemReference` MUST contain a string (used to correlate internal logs without disclosing sensitive details).
- **§ 4.2.10 Component `RequestBase`.** When `RequestID` is present in a request, the server MUST return it in the response.
- **§ 4.2.11 Component `ResponseBase`.** `Result` MUST contain one `Result` sub-component (§ 4.2.7). `ResponseID` is populated by the server to correlate asynchronous calls (§ 7).
- **§ 4.3.2 Component `SignResponse` `[DSS-4.3.2-1]`.** For use cases defined in DSS Core 2.0, the cardinality of `SignatureObject` MUST be zero or one. Profiles that allow unbounded cardinality MUST define multi-signature processing semantics.
- **§ 4.3.3 Component `VerifyRequest` `[DSS-4.3.3-1]`.** For use cases defined in DSS Core 2.0, the cardinality of `SignatureObject` MUST be zero or one. Profiles that allow unbounded cardinality MUST define multi-signature verification semantics.
- **§ 4.3.5 Component `PendingRequest`.** The client MUST provide the `ResponseID` received with the initial response and MUST NOT include the `Profile` element (profile selection occurred in the initial request).

### Signing processing model

- **§ 5.1.1 Sub process `process references` `[DSS-5.1.1-1]`, `[DSS-5.1.1-2]`.** Input XML documents read from `Base64Data` MUST be well-formed XML documents per XML § 2.1. The `RefURI` attribute of `<ds:Reference>` MUST be a same-document URI; if evaluating `RefURI` does not resolve to an allowed target, the server MUST reject the request with `ResultMajor` `RequesterError` (which MAY be qualified with `ResultMinor` `urn:oasis:names:tc:dss:1.0:resultminor:InvalidRefURI`).
- **§ 5.1.2 Sub process `create XML signature` `[DSS-5.1.2-1]`.** If `TransformedData` is provided by the client, the server MUST respect those already-computed transforms and process only the remaining transforms; if a `Document` is provided, all transform steps MUST be applied.
- **§ 5.3.2.1 CMS signature time-stamping `[DSS-5.3.1.1-1]`, `[DSS-5.3.1.1-2]`.** Timestamp tokens for CMS signatures SHALL be created per RFC 3161 and embedded as an unsigned attribute with OID `1.2.840.113549.1.9.16.2.14` (`id-aa-signatureTimeStampToken`).
- **§ 5.3.2.2–§ 5.3.2.3 XML signature time-stamping `[DSS-5.3.1.2-1]`–`[DSS-5.3.1.2-5]`, `[DSS-5.3.1.3-1]`.** XML timestamps on XML signatures MUST follow DSS 1.0 § 5.1 `<dss:timestamp>` inside `<xades:XMLTimestamp>` within `<xades:SignatureTimeStamp>`, containing a `<ds:Signature>` with at least two `<ds:Reference>` elements, and the timestamped signature SHALL be returned as the first element in `SignatureObject`. RFC 3161 timestamps on XML signatures MUST be placed in `<xades:EncapsulatedTimeStamp>` within `<xades:SignatureTimeStamp>`.

### Verification processing model

- **§ 6.1.1 Retrieve XML signature `[DSS-6.1.1-1]`.** If `SignatureObject` is omitted, there MUST be only a single `Document` element; the server searches and verifies every `<ds:Signature>` in it.
- **§ 6.1.2 Recalculate references `[DSS-6.1.2-1]`, `[DSS-6.1.2-2]`.** The server MUST check that the computed digest matches `<ds:DigestValue>`. If a `RefURI` + `RefType` combination matches more than one input document, all of them MUST be either `TransformedData` or `DocumentHash`, otherwise return `RequesterError` with `ReferencedDocumentNotPresent`.
- **§ 6.1.3 / § 6.2.2 Verify timestamps `[DSS-6.1.3-1]`, `[DSS-6.2.2-1]`.** If one or more timestamps are present on an XML or CMS signature, those timestamps MUST be verified.
- **§ 6.2.1 Retrieve CMS signature `[DSS-6.2.1-1]`, `[DSS-6.2.1-2]`.** If a CMS signature is detached, there MUST be a single input document (`Document` or `DocumentHash`). If a CMS signature is enveloping, there MUST NOT be any input documents present.
- **§ 6.3.1 Multi-Signature Verification `[DSS-6.3.1-1]`, `[DSS-6.3.1-2]`.** When verifying an entire input document (via `SignaturePtr` without XPath or missing `SignaturePtr`), the server MUST determine whether it contains zero, one, or more than one signature. If zero, the server SHOULD return `RequesterError`. If more than one, the server MUST either reject with `RequesterError` and `NotSupported`, or verify all signatures.
- **§ 6.3.2 Augment signature `[DSS-6.3.1-1]`–`[DSS-6.3.1-7]`.** Multiple `ReturnAugmentedSignature` inputs MUST each have a distinct `Type`, and corresponding `AugmentedSignature` outputs SHALL be distinguishable by `Type`. Detached/enveloping augmented signatures MUST be returned in `SignatureObject`; enveloped signatures with a `SignaturePtr` MUST return both `DocumentWithSignature` and a `SignatureObject`/`SignaturePtr` pointing to it; enveloped signatures without a request `SignatureObject` MUST return `DocumentWithSignature` only.
- **§ 6.3.4 Build `VerifyResponse` `[DSS-6.3.3-1]`.** When the server cannot determine the signing time, it MUST omit `SigningTimeInfo`.

### Asynchronous processing

- **§ 7 Asynchronous Processing Model `[DSS-7-1]`.** Asynchronous processing is selected by adding `urn:oasis:names:tc:dss:1.0:profiles:asynchronousprocessing:1.0` to `Profile`. A client MUST NOT depend on server reuse of `RequestID` as `ResponseID`. When processing completes and results are delivered to a `PendingRequest`, `ResultMajor` MUST NOT be `Pending`. If `ResponseID` is unknown, the server returns `RequesterError` with `ResultMinor` `urn:oasis:names:tc:dss:1.0:profiles:asynchronousprocessing:resultminor:ResponseIdUnknown`.
- **§ 7.1 Asynchronous-only Processing.** If an asynchronous-only server receives a request without the asynchronous profile identifier, it returns `RequesterError` with `ResultMinor` `urn:oasis:names:tc:dss:1.0:profiles:asynchronousprocessing:resultminor:asynchronousOnly`.

### Transport bindings and identifiers

- **§ 8.1 HTTP POST Transport Binding `[DSS-8.1-1]`–`[DSS-8.1-7]`.**
  - Request: `Content-Type` MUST be `application/xml` or `application/json`; `Content-Length` MUST be present and correct; the DSS request MUST be in the HTTP request body.
  - Response: `Content-Type` MUST be `text/xml` or `application/json`; `Content-Length` MUST be present and correct; the DSS response MUST be in the HTTP response body; HTTP status code MUST be `200` when a DSS response message is returned (or `3xx` redirect, `4xx` low-level client error, `5xx` low-level server error).
- **§ 8.2 SOAP 1.2 Transport Binding `[DSS-8.2-1]`–`[DSS-8.2-7]`.** Both client and server MUST use UTF-8 and MUST NOT include any additional XML elements in the SOAP body. The server MUST return a single `SignResponse` or `VerifyResponse` element or a SOAP fault code (SOAP fault MUST be returned for unparseable requests or SOAP envelope errors; DSS result codes SHOULD be used for protocol errors). On receiving a DSS response, the client MUST NOT send a SOAP fault back to the server.
- **§ 9.1 Signature Type Identifiers.** Standard URIs for `SignatureType`: XML Signature (`urn:ietf:rfc:3275`), XML TimeStampToken (`urn:oasis:names:tc:dss:2.0:core:schema:XMLTimeStampToken`), RFC 3161 TimeStampToken (`urn:ietf:rfc:3161`), CMS Signature (`urn:ietf:rfc:3369`), PGP Signature (`urn:ietf:rfc:2440`).
- **§ 10 Security Considerations.** Implementations must defend against XML parsing vulnerabilities (keep parsers updated and validate prior to processing), XML canonicalization vulnerabilities, injection attacks (treat all incoming DSS data as untrusted and sanitize), and JSON deserialization via `eval()` (never parse JSON with `eval()`).

## DSS Metadata 1.0

Source: https://docs.oasis-open.org/dss-x/dss-md/v1.0/cs02/dss-md-v1.0-cs02.html

- **§ 3.1.1 Component `Provider`.** MUST contain `Name` (string; RECOMMENDED max 255 chars), `Logo` (URI to an online image; SHOULD be JPEG or PNG and SHOULD NOT exceed 256×256 px), `Region` (ISO 3166-1 Alpha-2 country code), and one or more `Protocol` components (§ 3.1.2). Optional `Description` MUST satisfy DSS 2.0 `InternationalString` (RECOMMENDED max 255 chars). Optional `AuthInfo` MUST be a URI and SHOULD point to OAuth 2.0 (RFC 8414) or SAML 2.0 metadata.
- **§ 3.1.2 Component `Protocol`.** MUST contain one or more `Profile` components (§ 3.1.3). Optional `Server` MUST be a URI (SHOULD be the target host URL: OpenAPI Server Object URL for REST or WSDL `soap:address` for SOAP). Optional `Version` MUST be a string.
- **§ 3.1.3 Component `Profile`.** MUST contain `ProfileIdentifier` (URI) and one or more `Operation` components (§ 3.1.4)—one for each supported operation. Optional `Policy` components MUST satisfy § 3.1.7.
- **§ 3.1.4 Component `Operation`.** MUST contain `Name` (string reflecting the request name: SHOULD be the relative endpoint path appended to `Protocol.Server` for REST, or `soap:operation` for SOAP). Optional `Input`, `Option`, and `Output` components MUST satisfy `Parameter` (§ 3.1.5); optional `Specification` and `Schema` MUST be URIs.
- **§ 3.1.5–§ 3.1.6 Components `Parameter` and `Format`.** `Parameter` MUST contain `Name` (string); optional `Format` MUST contain `FormatID` (URI) and optional boolean `IsDefault` (default `false`, with semantics defined by profiles).
- **§ 3.1.7–§ 3.1.9 Components `Policy`, `PolicyByRef`, and `Extension`.** `PolicyByRef` MUST contain `PolicyID` (URI) and optional `PolicyLocation` (URI where the policy document can be retrieved; MAY be omitted if `PolicyID` is a retrievable URL). `PolicyByDef` MUST satisfy DSS 2.0 `Any`. `Extension` MUST contain `Name` (string) and `Value` (string).
- **§ 4 Metadata Discovery.** Unless other discovery mechanisms are specified by profiles or extensions, service providers are RECOMMENDED to publish a JSON (`application/json`) or XML (`application/xml`) metadata document at `<provider-base-url>/.well-known/dss-info`.

## DSS Core 1.0 (Supported)

Source: https://docs.oasis-open.org/dss/v1.0/oasis-dss-core-spec-v1.0-os.html

- **§ 1.3 Schema Organization and Namespaces.** XML namespace is `urn:oasis:names:tc:dss:1.0:core:schema` (`dss:`). In any disagreement between the schema file and the specification text, the schema file takes precedence.
- **§ 2.6 Element `<Result>`.** `<ResultMajor>` URIs MUST be values defined by DSS 1.0 or a profile. When `<ResultMajor>` is `Success`, one of the defined `<ResultMinor>` URIs (such as `urn:oasis:names:tc:dss:1.0:resultminor:valid:signature:OnAllDocuments`) MUST be returned.
- **§ 2.10–§ 2.11, § 3.1–§ 3.2 Request/Response rules.** When `RequestID` is present in a request, the server MUST return it in the response. `<InputDocuments>` is REQUIRED in `<SignRequest>`. When `<SignaturePlacement>` is used, `<SignResponse>` MUST contain a `<SignaturePtr>` with the same XPath pointing to `<DocumentWithSignature>` via `WhichDocument`.
- **§ 4.1 Element `<VerifyRequest>`.** Whenever the signature to be verified is an XML signature using an Enveloped Signature Transform, the request MUST use either a `<SignaturePtr>` or a single `<InputDocument>` with no `<SignatureObject>`.
- **§ 6.1–§ 6.2 Transport Bindings.** HTTP POST requests MUST use `Content-Type: application/xml`, responses MUST use `Content-Type: text/xml` and HTTP status `200` when returning a DSS response, and `Content-Length` MUST be present and correct. SOAP 1.2 messages MUST NOT include extra elements in the SOAP body, servers MUST return a single `<SignResponse>`/`<VerifyResponse>` or a SOAP fault, and clients MUST NOT send SOAP faults on responses.
- **§ 6.3 TLS Security Bindings.** DSS 1.0 defines TLS X.509 Server Authentication, TLS X.509 Mutual Authentication, and TLS SRP Authentication bindings (note: its historical TLS 1.0 / 3DES baseline from 2007 should be upgraded to modern TLS in deployment).
