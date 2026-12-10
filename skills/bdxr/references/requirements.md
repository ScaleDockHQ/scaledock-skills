# Requirements from the pinned OASIS BDXR texts

Normative requirements extracted from the four pinned OASIS Standards on 2026-12-10, with exact section citations. Apply the sections that match the selected specification(s) and role.

## SMP 2.0

Source: https://docs.oasis-open.org/bdxr/bdx-smp/v2.0/os/bdx-smp-v2.0-os.html (OASIS Standard, 14 February 2021)

### Discovery and redirection

- **§ 2.1.3 Service Metadata Publisher Redirection**: To avoid cyclic references, an SMP client SHOULD NOT follow a redirect instruction from an SMP service if already being redirected from another SMP service. Likewise, an SMP service that has been redirected to by another SMP service SHOULD NOT redirect further. An SMP service MUST respond with either a service metadata element or an error code.

### Identifiers and URL encoding

- **§ 3.2 Notational conventions**: Everything outside curly brackets MUST be treated as literals.
- **§ 3.3 On the use of percent encoding in URLs**: When an identifier is used in a URL, the client MUST percent-encode each path segment individually. An SMP implementation MUST first parse the URL before decoding percent-encoded characters. Literal slashes in `/[{identifier scheme}::]{participant ID}/services/{service ID}` MUST NOT be URL-encoded.
- **§ 3.5 Case sensitivity handling**: Unless defined differently by the identifier scheme, an identifier MUST be treated as case-insensitive; when a case-insensitive scheme is used, an implementation MUST fold all characters to lower case.
- **§ 3.6.1 / § 3.6.3 Participant identifiers**: Participant identifiers SHOULD consist of a scheme identifier plus the participant identifier. In a URL, `[{identifier scheme}::]{participant ID}` MUST be percent-encoded per § 3.3.
- **§ 3.7.1.2 / § 3.7.3 Service identifiers (`bdx-docid-qns`)**: The QName/Subtype scheme `bdx-docid-qns` formats identifiers as `{rootNamespace}::{documentElementLocalName}[##{Subtype identifier}]` (and in URLs as `{scheme}::{rootNamespace}::{documentElementLocalName}[##{Subtype identifier}]`, percent-encoded). XML service types with only local names (no root namespace) MUST NOT be referenced using `bdx-docid-qns`; a different scheme identifier MUST be used.

### Data model and extensions

- **§ 4.3.1 / § 4.3.2 `ServiceGroup` and `ServiceMetadata`**: `SMPVersionID` MUST be set to `"2.0"`.
- **§ 4.3.4 `ProcessMetadata`**: `ProcessMetadata` MUST have as a child element either a `Redirect` element or one or more `Endpoint` elements, and MUST NOT contain both at the same time. When `Redirect` is present, a client MUST follow the URL in `PublisherURI` (§ 4.3.7).
- **§ 4.3.5 `Process`**: Unless defined differently in a governing specification or policy, the process identifier MUST be treated as case-insensitive.
- **§ 4.3.6 `Endpoint`**: Senders SHOULD ignore services that are not yet activated or are expired. `ActivationDate` MUST be before `ExpirationDate`, and `ExpirationDate` MUST be after `ActivationDate`.
- **§ 4.4.1.1 On the use of extensions**: SMP publishing services MUST NOT produce metadata containing extensions necessary for a client to understand in order to locate or call a referenced service. When present, an extension point MUST contain one or more user-defined extensions.
- **§ 4.4.2 Signature information**: Signatures MUST be grouped as the final children of the `ServiceGroup` and `ServiceMetadata` elements.

### REST binding, XML encoding, security, and conformance

- **§ 5.2.1 General use of HTTP 1.x**: Implementations MUST support `GET` and `HEAD` (RFC 7231), MUST set `content-type: application/xml`, MUST return `200` on success, `404` when a resource is not found, and `5xx` on internal processing errors, and MUST NOT use HTTP `3xx` redirection. `POST`, `PUT`, and `DELETE` MAY be used for resource management but are not mandated.
- **§ 5.2.2 Caching of HTTP responses**: Client-side caching MAY use `Last-Modified` and `If-Modified-Since` (RFC 7232); no other caching headers are used, and caching MUST NOT be imposed.
- **§ 5.3 The use of XML and encoding**: XML documents returned by HTTP `GET` MUST be well-formed XML 1.0, UTF-8 encoded, and begin with an XML declaration (`<?xml ...?>`) setting `encoding="UTF-8"`.
- **§ 5.4 Resources**: Two `GET` resources:
  - `ServiceGroup`: `./bdxr-smp-2/[{identifier scheme}::]{participant id}` -> `<ServiceGroup>`
  - `ServiceMetadata`: `./bdxr-smp-2/[{identifier scheme}::]{participant id}/services/{service ID}` -> `<ServiceMetadata>`
- **§ 5.5 Referencing the SMP REST binding**: Use identifier `oasis-bdxr-smp-2` (for example from BDXL records).
- **§ 5.6.2.1 Use of XML signatures**: Returned messages MAY be signed with one or more enveloped `<ds:Signature>` elements embedded in `<ServiceGroup>` or `<ServiceMetadata>`:
  - `<Reference>` MUST use exactly one transform: `http://www.w3.org/2000/09/xmldsig#enveloped-signature`.
  - `<ds:KeyInfo>` MUST contain `<ds:X509Data>/<ds:X509Certificate>` with the signer's X.509 certificate as Base64-encoded DER.
  - Canonicalization algorithm MUST be `http://www.w3.org/2006/12/xml-c14n11`.
  - `SignatureMethod` SHOULD be `http://www.w3.org/2001/04/xmldsig-more#rsa-sha256`.
  - `DigestMethod` SHOULD be `http://www.w3.org/2001/04/xmlenc#sha256`.
- **§ 5.6.2.3 Redirect signature verification**: For redirects, the destination SMP signing certificate SHOULD be stored at the redirecting SMP, and the client SHOULD validate that the destination SMP signing certificate identifier matches what the redirecting SMP claims.
- **§ 5.6.2.4 XAdES**: Users MAY include an OPTIONAL XAdES extension inside a digital signature; XAdES is not mandatory.
- **§ 6 Conformance**: Core conformance requires complying with `ServiceGroup-2.0.xsd` and `ServiceMetadata-2.0.xsd` (namespaces under `http://docs.oasis-open.org/bdxr/ns/SMP/2/*`), § 5.6.2 signature rules when signatures are used, § 2.1 service discovery, and § 5.2–5.5 REST binding. Extensions SHALL NOT contradict or cause non-conformance.

## SMP 1.0

Source: https://docs.oasis-open.org/bdxr/bdx-smp/v1.0/os/bdx-smp-v1.0-os.html (OASIS Standard, 01 August 2017)

### Discovery, data model, and identifiers

- **§ 2.1.3 / § 2.3.4.1 Redirection**: `<ServiceMetadata>` contains either `<ServiceInformation>` or `<Redirect>`. A client MUST follow the first redirect reference to the alternative SMP and SHOULD NOT follow a second redirect (only one degree of redirect is allowed).
- **§ 2.3.2.1 Use of extensions**: In a global context, SMP publishing services MUST NOT produce metadata with extensions a client must understand to locate or invoke a service; clients MAY ignore extensions.
- **§ 2.3.3.3 `ServiceGroup`**: `ServiceMetadataReference/@href` MUST refer to `SignedServiceMetadata` records signed by the certificate of the same SMP (not external SMPs) and MUST be resolved per RFC 3986.
- **§ 2.3.5 `SignedServiceMetadata`**: Wraps `<ServiceMetadata>` and an enveloped `<ds:Signature>` over `<SignedServiceMetadata>`.
- **§ 2.4.3 On the use of percent encoding in URLs**: Each section between slashes MUST be percent-encoded individually; literal slashes in `/{identifier scheme}::{id}/services/{docType}` MUST NOT be URL-encoded.

### REST binding, security, and conformance

- **§ 3.2.1 General use of HTTP**: MUST support HTTP/1.1, MUST set `content-type: text/xml`, MUST return `200`, `404`, and `500` for `GET`, SHOULD NOT use HTTP `3xx` redirection, and SHOULD respond to `HEAD` per HTTP/1.1.
- **§ 3.3 The use of XML and encoding**: XML documents returned by `GET` MUST be well-formed XML 1.0, UTF-8 encoded, and begin with `<?xml` with `encoding="UTF-8"`.
- **§ 3.4.1 REST interface**: Two `GET` resources:
  - `ServiceGroup`: `/{identifier scheme}::{id}` -> `<ServiceGroup>`
  - `SignedServiceMetadata`: `/{identifier scheme}::{id}/services/{docType}` -> `<SignedServiceMetadata>`
- **§ 3.5 Referencing the SMP REST binding**: Use `http://docs.oasis-open.org/bdxr/ns/SMP/2016/05` (identical to the SMP 1.0 target namespace).
- **§ 3.6.2.1 Use of XML signatures**: Enveloped `<ds:Signature>` embedded in `<SignedServiceMetadata>`:
  - `<Reference>` MUST use exactly one transform: `http://www.w3.org/2000/09/xmldsig#enveloped-signature`.
  - `<ds:KeyInfo>` MUST contain `<ds:X509Data>/<ds:X509Certificate>` (Base64-encoded X.509 DER).
  - Canonicalization algorithm MUST be `http://www.w3.org/TR/2001/REC-xml-c14n-20010315`.
  - `SignatureMethod` MUST be `http://www.w3.org/2001/04/xmldsig-more#rsa-sha256`.
  - `DigestMethod` MUST be `http://www.w3.org/2001/04/xmlenc#sha256`.
- **§ 4 Conformance**: Core conformance requires `bdx-smp-201605.xsd` compliance, § 3.6.2 signing and verification, § 2.1 discovery, normative chapter 3 syntax/semantics, and § 3.2–3.5 REST binding. Extensions SHALL NOT contradict or cause non-conformance.

## BDXL 1.0

Source: https://docs.oasis-open.org/bdxr/BDX-Location/v1.0/os/BDX-Location-v1.0-os.html (OASIS Standard, 01 August 2017)

- **§ 2.2 Overview of the Core Service Location Discovery System**: Uses DDDS U-NAPTR resource records (RFC 4848, `Flags = "U"`) to map a dot-separated DNS query string to metadata or registration service root URLs. Normative service field values are `Meta:SMP`, `Meta:CPPA`, `Register:SMP`, and `Register:CPPA` (or `Meta:<metadata standard identifier>`).
- **§ 2.3.2 Service Provider Domains**: U-NAPTR URLs provide the service root URL; service-specific paths or query parameters are appended by the client when invoking the located service.
- **§ 2.4 Location Discovery Flows**: Implementations MUST minimally provide an API that accepts a DNS name and returns a collection of U-NAPTR resource records containing all defined fields, and MUST provide either core or enhanced support. Enhanced APIs SHOULD support configurable filtering (by `service`, `order`, `preference`), string sequence concatenation, and standardized hashing algorithms (such as SHA-1) to produce bounded DNS labels.
- **§ 3 Security Considerations**: DNS data is public and unauthenticated by default; use DNSSEC (RFC 4033, 4034, 4035) for origin authentication and data integrity, and follow DNS management best practices (RFC 5936, 6781, 6895) against cache poisoning.
- **§ 4 Conformance**: Server-side DNS MUST support U-NAPTR resource records (RFC 4848).
  - **Core Implementation Conformance**: Accepts a DNS label-path and returns zero or more records containing at least `order`, `pref`, `flags`, `service`, and `regexp` (public implementations must also document interface, format, and invocation).
  - **Enhanced Implementation Conformance**: Core-conformant plus the richer § 2.4 inputs, publicly documented with interface, format, and invocation procedures.

## XHE 1.0

Source: https://docs.oasis-open.org/bdxr/xhe/v1.0/os/xhe-v1.0-os-oasis.html (OASIS Standard, 25 April 2021)

- **§ 1.1.2 Normative markings & § 5.1 Schema expression**: A conforming XHE instance SHALL validate without error against the normative W3C XSD schemas and satisfy the additional semantic constraints in § 4.
- **§ 2.9.2 Payload item information**: Supports recording a SHA-256 hash total of the unencrypted payload instance.
- **§ 2.10 Extension information**: The extension point, when it exists, SHALL contain one or more user-defined extensions.
- **§ 3.1 Signing the exchange header envelope**: Using XMLDSIG (`XMLDSIG-CORE1`), one may add multiple "non-final" signatures or a single "final" signature as the last children of the document element (after the last BIE). The distributed extension content schema supports optional XAdES (`ETSI TS 101 903`) signatures.
- **§ 4 Conformance**:
  - All semantic components defined by XHE (everything outside payload content and extension content) SHALL NOT be empty.
  - When embedded in a bounding document as a header, the first payload item (if any) SHALL apply to the bounding document and SHALL NOT contain payload content or a payload external reference child; subsequent payload items SHALL have either payload content or a payload external reference (never both, never neither).
  - When standalone as an envelope, all payload items SHALL have either payload content or a payload external reference (never both, never neither).
  - Each payload content SHALL NOT mix text and an XML element (it SHALL be either a non-empty text string or a single XML element).
- **§ 5.2 XML namespaces**:
  - `http://docs.oasis-open.org/bdxr/ns/XHE/1/ExchangeHeaderEnvelope`
  - `http://docs.oasis-open.org/bdxr/ns/XHE/1/AggregateComponents`
  - `http://docs.oasis-open.org/bdxr/ns/XHE/1/BasicComponents`
  - `http://docs.oasis-open.org/bdxr/ns/XHE/1/ExtensionComponents`
  - `http://docs.oasis-open.org/bdxr/ns/XHE/1/QualifiedDataTypes`
  - `http://docs.oasis-open.org/bdxr/ns/XHE/1/UnqualifiedDataTypes`
