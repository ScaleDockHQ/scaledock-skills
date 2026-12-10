# Requirements from the pinned text

These normative requirements were extracted from the OASIS Web Services Federation Language (WS-Federation) Version 1.2 specification (OASIS Standard, 22 May 2009), checked 2026-12-10.

Source: https://docs.oasis-open.org/wsfed/federation/v1.2/os/ws-federation-1.2-spec-os.html

## Conventions, Namespaces, and Conformance (§ 1.3, § 1.4, § 17)

- **§ 1.3 Notational Conventions.** The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" are interpreted as described in RFC 2119. Extension children and attributes MUST NOT contradict the semantics of the parent or owner; receivers SHOULD ignore unrecognized extensions unless otherwise specified.
- **§ 1.4 Namespaces.** Declared WS-Federation namespaces:
  - `fed`: `http://docs.oasis-open.org/wsfed/federation/200706`
  - `auth`: `http://docs.oasis-open.org/wsfed/authorization/200706`
  - `priv`: `http://docs.oasis-open.org/wsfed/privacy/200706`
  - Referenced versions in § 1.4 (including WS-Trust `http://docs.oasis-open.org/ws-sx/ws-trust/200512`, WS-SecurityPolicy `http://docs.oasis-open.org/ws-sx/ws-securitypolicy/200512`, WS-Addressing `http://www.w3.org/2005/08/addressing`, SAML 2.0 metadata `urn:oasis:names:tc:SAML:2.0:metadata`) supersede versions identified in referenced specifications.
- **§ 17 Conformance.** An implementation conforms if it satisfies all MUST or REQUIRED level requirements. A SOAP Node MUST NOT use the XML namespace identifier for this specification within SOAP Envelopes unless it is compliant. Normative text takes precedence over normative outlines, which take precedence over XML Schema and WSDL descriptions. If an OPTIONAL message is unsupported, the implementation SHOULD Fault; if supported, it MUST satisfy all MUST and REQUIRED sections of that message.

## Federation Metadata (§ 3)

- **§ 3.1 Federation Metadata Document.** When service provider metadata is published as an `<md:EntityDescriptor>` inside a named `<md:EntitiesDescriptor>`, `fed:FederationID` MUST match `md:Name`. A Federation Metadata document MUST NOT contain more than one default federation (at most one section may omit `FederationID`). Each federated metadata statement MUST define whether it is optional or required for specific roles; unknown elements SHOULD be ignored.
- **§ 3.1.2 Role Descriptor Types.** Role descriptors (`SecurityTokenServiceType`, `PseudonymServiceType`, `AttributeServiceType`, `ApplicationServiceType`) MUST specify service endpoint addresses as WS-Addressing endpoint references (`wsa:EndpointReference`). Equivalent endpoints for a single logical service MUST be grouped in a single `<fed:PseudonymServiceEndpoints>`, `<fed:AttributeServiceEndpoints>`, or `<fed:PassiveRequestorEndpoints>` element (§ 3.1.4, § 3.1.5, § 3.1.13).
- **§ 3.1.15 [Signature] Property.** The token used to sign a Federation Metadata document MUST speak for the endpoint (and SHOULD be the `<fed:TokenSigningKey>` if specified). The signature MUST use an enveloped XML-Signature whose root is `<fed:FederationMetadata>` (even when embedded in another XML or SOAP document) and MUST use XML Exclusive Canonicalization.
- **§ 3.2.2 The Federation Metadata Path.** The default metadata path SHOULD be `http(s)://<server-name>/FederationMetadata/<spec-version>/FederationMetadata.xml` (or `/<fed-id>/FederationMetadata.xml` when a specific federation context is known). `<spec-version>` MUST be `"2007-06"`. If no DNS SRV record is found for the target domain, the target DNS domain name MUST be used as `<server-name>`. Target domains MUST support at least one defined metadata acquisition mechanism.
- **§ 3.2.7 Federation Metadata Acquisition Security.** Publishing target domains SHOULD sign metadata with a key authorized to speak for the target domain, and recipients SHOULD validate the signature and verify the key's authority for the target DNS domain.

## Active Sign-Out, Pseudonyms, and WS-Trust Extensions (§ 4, § 6, § 8)

- **§ 4.1 Sign-Out Message.** A sign-out message MUST specify a security token or security token reference identifying the principal signing out.
- **§ 6.1 Filtering Pseudonyms.** If a `<fed:FilterPseudonyms>` SOAP header is specified, the message MUST NOT contain additional filtering.
- **§ 6.2 Getting Pseudonyms.** The scope element (same type as `<wsp:AppliesTo>`) is REQUIRED when requesting a pseudonym.
- **§ 8.1 Reference Tokens.** At least one endpoint reference (EPR) to which a WS-Transfer/WS-ResourceTransfer GET request can be directed MUST be specified.
- **§ 8.3 Obtaining Proof Tokens from Validation.** When a recipient service cannot directly extract the session key from a federated token, both requestor and recipient MUST obtain the session keys (proof tokens) from their respective IP/STS.
- **§ 8.4 Client-Based Pseudonyms.** When `<fed:ClientPseudonym>` is supplied in an RST, the STS MUST accept either all of the pseudonym information or none of it.
- **§ 8.5 Indicating Freshness Requirements.** The `Freshness` value is a REQUIRED unsigned integer upper bound on credential age in minutes (`0` requests immediate verification). If provided credentials are valid but do not meet the freshness requirement, the STS MUST return the `fed:NeedFresherCredentials` fault.

## Authorization and Privacy (§ 9, § 12, § 14)

- **§ 9.1 Authorization Model.** The authorization service MUST ensure the requestor has presented and proven the claims required to access the target service indicated in `<wsp:AppliesTo>`.
- **§ 9.2 Indicating Authorization Context.** Context items carry a REQUIRED URI attribute; a custom context value element MUST NOT be specified alongside the `Value` element.
- **§ 9.3.1 Expressing Value Constraints on Claims.** When used in an RST/RSTR, the constrained value element MUST contain one of the defined constraint elements (it MAY be empty in `fed:ClaimTypesOffered`).
- **§ 9.4 Claims Target.** The claims target attribute MUST NOT appear in a WS-Trust RST or RSTR message.
- **§ 9.5 Authorization Requirements.** Compliant authorization requestors and issuers MUST conform to:
  - **R001:** The authorization service MUST accept a `<wsp:AppliesTo>` target in the RST.
  - **R002:** The authorization service MUST specify a `<wsp:AppliesTo>` target in the RSTR if one is specified in the RST.
  - **R004:** The `<wsp:AppliesTo>` target for an issued token MAY be broader than the scope requested in the RST, but MUST NOT be narrower.
- **§ 12.1 Confidential Tokens.** When requested, sensitive information in resultant tokens MUST be encrypted: specifically identified claims MUST be protected, or all claims MUST be protected if none are identified and no out-of-band agreement applies.
- **§ 12.2 Parameter Confirmation.** When parameter confirmation is requested, every QName listed MUST be present in the RSTR with the value used by the STS. When strict parameter acceptance is requested, any unaccepted or unknown RST parameter MUST cause the STS to Fault (`fed:RstParameterNotAccepted`).
- **§ 14.2 WebBinding Assertion.** Policy properties enforce REQUIRED authentication token types (`[AuthenticationToken]`), signed tokens (`[RequireSignedTokens]`), bearer tokens (`[RequireBearerTokens]`), and shared cookies for home realm discovery (`[RequireSharedCookies]`).

## Web (Passive) Requestors (§ 13)

- **§ 13.2.1 Parameters.** For HTTP GET, parameters are in the query string; for HTTP POST, parameters are in the POST body (query string parameters on POST SHOULD be for extensibility only and MAY be ignored). `wa` is REQUIRED and MUST be `"wsignin1.0"` for sign-in. If `wctx` is passed in a request, it MUST be returned with the issued token.
- **§ 13.2.2 Requesting Security Tokens.** `wtrealm` is REQUIRED and SHOULD be the security realm URI of the resource. `wfresh` specifies maximum authentication age in minutes (`"0"` requests re-prompting); an IP/STS SHOULD NOT issue a token with a longer lifetime. `wreqptr` MUST NOT be included if `wreq` is present.
- **§ 13.2.3 Returning Security Tokens.** POST is RECOMMENDED over GET. `wresult` is REQUIRED (unless `wresultptr` is used) and carries `<wst:RequestSecurityTokenResponse>`, `<wst:RequestSecurityTokenResponseCollection>`, a SOAP `<S:Envelope>`, or a SOAP `<S:Fault>`.
- **§ 13.2.4 Sign-Out Request Syntax.** Support for passive sign-out is OPTIONAL. When used, sign-out requests MUST set `wa="wsignout1.0"` (§ 13.2.4.1), and clean-up requests MUST set `wa="wsignoutcleanup1.0"` (§ 13.2.4.2).
- **§ 13.6.1 Minimum Requirements — Requesting Security Tokens.** Messages 1, 4, 7, and 10 of the passive profile MUST be supported. `wa=wsignin1.0` and `wtrealm` (agreed URI identifying the Resource IP/STS realm) are REQUIRED. `wctx`, if present, MUST be returned unchanged. `wct`, if present, MUST be UTC time in ISO 8601 format.
- **§ 13.6.2 Minimum Requirements — Returning Security Tokens.** Responses SHOULD be transmitted via HTTP POST over SSL/TLS, and POST body parameter encoding MUST be supported. `wa=wsignin1.0` and `wresult` containing `<wst:RequestSecurityTokenResponse>` are REQUIRED; `wctx` MUST match the incoming request.
- **§ 13.6.3 Details of the RequestSecurityTokenResponse Element.** `wresult` MUST contain `<wst:RequestedSecurityToken>`. Support for SAML assertions MUST be provided. If `wsp:AppliesTo/wsa:EndpointReference/wsa:Address` is included, it MUST be consistent with audience data in the signed token (e.g., `saml:Audience`).
- **§ 13.6.4 Details of the Returned Security Token Signature.** It MUST be possible to return signed security tokens. Signatures SHOULD be enveloped over canonicalized XML. SAML tokens signed under these rules MUST include the enveloped signature and Exclusive Canonicalization transforms. If `SubjectKeyIdentifier` is absent from the certificate, the certificate itself MUST be included directly in `KeyInfo`.
- **§ 13.6.5 Request and Response References.** If `wreqptr` or `wresultptr` is supported, `wreqptr` MUST support `<wst:RequestSecurityToken>` and `wresultptr` MUST support `<wst:RequestSecurityTokenResponse>` or `<wst:RequestSecurityTokenResponseCollection>`.

## Error Handling and Security Considerations (§ 15, § 16)

- **§ 15 Error Handling.** Defined SOAP Fault codes (under `http://docs.oasis-open.org/wsfed/federation/200706/Fault/<Code>`, SOAP 1.2 `Code/Value` = `env:Sender`, `SubCode/Value` = `fed:<Code>`): `fed:NoPseudonymInScope`, `fed:AlreadySignedIn`, `fed:NotSignedIn`, `fed:BadRequest`, `fed:NoMatchInScope`, `fed:NeedFresherCredentials`, `fed:SpecificPolicy`, `fed:UnsupportedClaimsDialect`, `fed:RstParameterNotAccepted` (with `fed:Unaccepted` QName list), `fed:IssuerNameNotSupported`, `fed:UnsupportedEncoding`.
- **§ 16 Security Considerations.** Security token services MUST guard their signature keys to prevent forging of tokens and requestor identities.
