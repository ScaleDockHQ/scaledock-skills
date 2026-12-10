---
name: ws-federation
description: >-
  WS-Federation 1.2: federated SSO, metadata and tokens. Covers WS-Federation 1.2 (OASIS Standard, 22 May 2009). Use when implementing or reviewing WS-Federation passive web sign-in and sign-out (wsignin1.0, wsignout1.0, wsignoutcleanup1.0), FederationMetadata.xml documents, WS-Trust federation extensions, attribute or pseudonym services, or common claims authorization. Triggers: WS-Federation, WS-Fed, FederationMetadata, wsignin1.0, wtrealm, wresult, wsignout1.0.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# WS-Federation

Web Services Federation Language (WS-Federation) Version 1.2, published as an OASIS Standard on 22 May 2009, defines mechanisms for brokering identity, attribute, authentication, and authorization assertions across security realms for both active (SOAP/WS-Trust) and passive (Web browser HTTP) requestors.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: {{ROLE}} (Identity Provider / Security Token Service (IP/STS), Relying Party / Resource Provider, Attribute Service, Pseudonym Service, or active/passive requestor).
- Target version: WS-Federation 1.2 (default). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS WSFED TC index for a newer revision or version line, and update the pins.

## Invariants

1. **Conformant namespace use and precedence** (§ 1.4, § 17). A SOAP Node MUST NOT use the WS-Federation XML namespace (`http://docs.oasis-open.org/wsfed/federation/200706`, `.../authorization/200706`, or `.../privacy/200706`) within SOAP Envelopes unless it complies with the specification. Normative text takes precedence over normative outlines, which take precedence over XML Schema and WSDL definitions.
2. **Single default federation in metadata** (§ 3.1). A Federation Metadata document MUST NOT contain more than one default federation (at most one section may omit `FederationID`). When published inside a named `<md:EntitiesDescriptor>`, `fed:FederationID` MUST equal `md:Name`.
3. **Metadata signing and canonicalization** (§ 3.1.15, § 3.2.7). A signature over a Federation Metadata document MUST use an XML-Signature enveloped signature whose root is the `<fed:FederationMetadata>` element (even when embedded inside another XML or SOAP document), MUST use XML Exclusive Canonicalization, and the signing token MUST speak for the endpoint.
4. **Default metadata path version token** (§ 3.2.2). When serving federation metadata at the default path (`https://<server-name>/FederationMetadata/<spec-version>/FederationMetadata.xml`), `<spec-version>` MUST be `"2007-06"`, and if no DNS SRV record is found for the target domain, the target DNS domain name MUST be used as `<server-name>`.
5. **Passive sign-in request parameters** (§ 13.2.1, § 13.2.2, § 13.6.1). Passive sign-in requests MUST set `wa=wsignin1.0` and MUST include `wtrealm` with the agreed resource realm URI. `wreqptr` MUST NOT be included if `wreq` is present. If `wctx` is passed in the request, it MUST be returned unchanged. If `wct` is present, it MUST be UTC time in ISO 8601 format.
6. **Passive token return and RSTR requirements** (§ 13.2.3, § 13.6.2, § 13.6.3). Returning security tokens MUST support POST body parameter encoding and include `wa=wsignin1.0` and `wresult` containing a `<wst:RequestSecurityTokenResponse>` with a `<wst:RequestedSecurityToken>` element. Support for SAML assertions MUST be provided. Any `wsp:AppliesTo` Resource Realm URI in the RSTR MUST be consistent with the audience data inside the signed security token (such as `saml:Audience`).
7. **Returned security token signature** (§ 13.6.4). Implementations MUST be able to return signed security tokens. SAML tokens signed under the passive profile MUST include the enveloped signature and Exclusive Canonicalization transforms; if `X509SKI` is not present in the certificate, the certificate itself MUST be included in `KeyInfo`.
8. **Passive sign-out and clean-up actions** (§ 13.2.4.1, § 13.2.4.2). Passive sign-out requests MUST set `wa=wsignout1.0`; clean-up requests sent during the clean-up phase MUST set `wa=wsignoutcleanup1.0`.
9. **Freshness, authorization scope, and parameter confirmation** (§ 8.5, § 9.5, § 12.2). If valid credentials fail the requested `Freshness` age limit (in minutes), the STS MUST return `fed:NeedFresherCredentials`. Authorization services MUST accept `<wsp:AppliesTo>` in the RST, echo it in the RSTR when provided, and MUST NOT issue a narrower scope than requested (R001, R002, R004). When `fed:RequireParameters` / parameter confirmation is requested, every listed QName MUST appear in the RSTR, and unrecognized RST parameters MUST Fault when strict acceptance is requested.
10. **Confidential tokens and key protection** (§ 12.1, § 16). When confidential token protection is requested, identified claims MUST be encrypted (or all claims if none are identified and no out-of-band agreement applies). Security token services MUST guard their signing keys to prevent forging of tokens and requestor identities.

## Workflow

1. **Pick the version.** Confirm WS-Federation 1.2 is the target line and check whether any active (SOAP/WS-Trust) or passive (HTTP browser) profile applies.
   -> [`references/versions.md`](references/versions.md)
   ✓ The target version (`ws-federation-1.2`) and profile (active, passive, or both) are recorded.
2. **Apply the pinned requirements.** Walk the normative requirements in [`references/requirements.md`](references/requirements.md) for the role (metadata publisher/consumer, IP/STS, Relying Party, passive requestor, attribute/pseudonym service, or authorization service).
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Each applicable requirement is implemented or explicitly marked out of scope for the role, with its section number.
3. **Verify protocol bindings and error handling.** Confirm namespace URIs (§ 1.4), metadata acquisition path and signature rules (§ 3), passive HTTP parameters and RSTR structure (§ 13), SOAP Fault codes and action URIs (§ 15), and conformance rules (§ 17).
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Wire messages, metadata documents, and fault handling conform to the pinned OASIS Standard.

## Verify before done

- [ ] Every WS-Federation XML namespace matches § 1.4 (`http://docs.oasis-open.org/wsfed/federation/200706`, `.../authorization/200706`, `.../privacy/200706`).
- [ ] Federation metadata documents have at most one default federation, use `spec-version` `"2007-06"` on the default path, and sign with an enveloped XML-Signature using Exclusive Canonicalization (§ 3.1, § 3.1.15, § 3.2.2).
- [ ] Passive sign-in/sign-out flows enforce `wa` (`wsignin1.0`, `wsignout1.0`, `wsignoutcleanup1.0`), `wtrealm`, `wctx` preservation, POST body encoding for `wresult`, and SAML/RSTR audience consistency (§ 13.2, § 13.6).
- [ ] Every applicable normative requirement in [`references/requirements.md`](references/requirements.md) holds for the implemented role.

## Reference index

- **`references/versions.md`**: version line table, status, and upgrade notes. Load for step 1.
- **`references/requirements.md`**: normative requirements extracted from WS-Federation 1.2 with section numbers. Load for steps 2 and 3.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Web Services Federation Language (WS-Federation) Version 1.2](https://docs.oasis-open.org/wsfed/federation/v1.2/os/ws-federation-1.2-spec-os.html): OASIS Standard, OASIS Standard (22 May 2009), checked 2026-12-10.
