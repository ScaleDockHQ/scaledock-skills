---
name: ws-security
description: >-
  WS-Security 1.1.1: SOAP message security and token profiles. Covers WS-Security 1.1.1 (current), WS-Security 1.1 (supported), and WS-Security 1.0 (legacy), plus UsernameToken, X.509, and SAML 1.1.1 token profiles. Use when constructing, signing, encrypting, or validating SOAP <wsse:Security> headers, timestamps, and security tokens. Triggers: WS-Security, WSS, SOAP Message Security, wsse:Security, UsernameToken, X.509 Token Profile, SAML Token Profile.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# WS-Security

OASIS Web Services Security (WSS): SOAP Message Security defines SOAP extensions for attaching security tokens, message integrity (XML Signature), and message confidentiality (XML Encryption), together with the UsernameToken, X.509 Certificate, and SAML token profiles. The publisher of the pinned texts is OASIS (see [Sources](#sources)).

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: message producer (sender/initiator), message consumer (receiver/responder), or intermediary.
- Target version: WS-Security 1.1.1 (default, current). WS-Security 1.1 is supported for consumers that pin the 2006 OASIS Standard. WS-Security 1.0 is legacy: read it and upgrade from it, never author it. See [`references/versions.md`](references/versions.md).
- Token profile(s): UsernameToken Profile 1.1.1, X.509 Certificate Token Profile 1.1.1, SAML Token Profile 1.1.1, or custom profile.
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS WSS-M TC index for a newer revision or version line, and update the pins.

## Invariants

1. **Required namespaces** (Core § 2.2). Implementations MUST use the exact XML namespace URIs: `wsse` (`http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd`), `wsu` (`http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd`), and `wsse11` (`http://docs.oasis-open.org/wss/oasis-wss-wssecurity-secext-1.1.xsd`).
2. **Unique ID attributes** (Core § 4, § 4.1, § 4.2, § 13.2.7). Receivers MUST identify `wsu:Id` as schema type ID. Applications MUST NOT put both `wsu:Id` and `xml:id` on the same element, and two `wsu:Id` attributes in one XML document MUST NOT share a value. `<wsse:Security>` processing MUST generate a fault if a duplicate ID value is detected.
3. **Single `<wsse:Security>` header per target** (Core § 5). A message MUST NOT contain multiple `<wsse:Security>` header blocks targeted at the same recipient (`S11:actor` / `S12:role`), and at most one may omit `actor`/`role`. The untargeted `<wsse:Security>` block MUST NOT be removed prior to the final destination. Elements SHOULD be prepended as added so consumers can process them in document order.
4. **XML Signature and validation rules** (Core § 8, § 8.4, § 8.5.1). Compliant implementations MUST support XML Signature and SHOULD NOT use Enveloped or Enveloping signatures. Validation of `<ds:Signature>` MUST fail if syntax is non-conformant, XML Signature core validation fails, or application trust policy rejects the message. Responders supporting signature confirmation MUST include `<wsse11:SignatureConfirmation>` in the signed response for every processed request `<ds:Signature>` (or one without `@Value` if the request was unsigned).
5. **SOAP Envelope integrity under XML Encryption** (Core § 9.4, § 9.4.3). Encrypted SOAP envelopes MUST remain valid SOAP envelopes: producers MUST NOT encrypt `<S11:Envelope>`, `<S12:Envelope>`, `<S11:Header>`, `<S12:Header>`, `<S11:Body>`, or `<S12:Body>` elements themselves (only child elements or content). Entire encrypted SOAP header blocks SHOULD be wrapped in `<wsse11:EncryptedHeader>` preserving `mustUnderstand`, `actor`/`role`, and `relay`.
6. **UTC timestamps without leap seconds** (Core § 10). All timestamp references MUST be in UTC (`xsd:dateTime` RECOMMENDED), MUST NOT specify leap seconds, and the element order inside `<wsu:Timestamp>` MUST be preserved by intermediaries. Timestamps and IDs SHOULD be signed (Core § 13.2.5).
7. **SOAP Fault error reporting** (Core § 12). Security processing failures returned to a producer MUST be reported via SOAP Fault using the predefined WS-Security fault codes (SOAP 1.2: `env:Sender` with WS-Security fault code as `Subcode/Value`).
8. **Token profile binding** (UsernameToken § 3.1–4, X.509 § 3.2–3.3, SAML § 3.1, § 3.4). Each `<wsse:Nonce>` MUST be fresh; UsernameToken key derivation MUST omit `<wsse:Password>` and carry `<wsse11:Salt>` and `<wsse11:Iteration>`. All X.509 references MUST use `<wsse:SecurityTokenReference>` and SHOULD bind the certificate inside the signature scope. SAML implementations MUST support both `holder-of-key` and `sender-vouches` confirmation, and remote SAML 2.0 references MUST be Direct URI references carrying `wsse11:TokenType`.

## Workflow

1. **Pick the version.** Use WS-Security 1.1.1 unless a named consumer requires WS-Security 1.1. Do not author WS-Security 1.0.
   -> [`references/versions.md`](references/versions.md)
   ✓ The target version is recorded, and it is not a legacy line.
2. **Apply core and token profile requirements.** Walk the normative quotes in [`references/requirements.md`](references/requirements.md) for SOAP Message Security Core and each applicable token profile (UsernameToken, X.509, SAML), implementing every requirement for the role.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Each applicable quote is implemented or recorded as out of scope for the role, with its section number.
3. **Upgrade** (only when asked). Follow the upgrade steps from WS-Security 1.0 or 1.1 to WS-Security 1.1.1.
   -> [`references/versions.md`](references/versions.md)
   ✓ The upgraded message/handler conforms to WS-Security 1.1.1 (Core § 17) without breaking backward-compatible 1.0 namespaces.

## Verify before done

- [ ] Required namespaces (`wsse`, `wsu`, `wsse11`) match Core § 2.2 and no element has duplicate or conflicting `wsu:Id` / `xml:id` attributes (Core § 4.1, § 4.2, § 13.2.7).
- [ ] At most one `<wsse:Security>` header targets each recipient; signing and encryption elements follow Core § 5, § 8, and § 9.4 (outer SOAP envelope/header/body elements are not encrypted).
- [ ] All `<wsu:Timestamp>` values are UTC without leap seconds, and IDs/timestamps are covered by the signature (Core § 10, § 13.2.5).
- [ ] Every applicable requirement in [`references/requirements.md`](references/requirements.md) holds for the chosen token profile(s), and errors map to Core § 12 SOAP Faults.

## Reference index

- **`references/versions.md`**: every WS-Security version line (`wss-1.1.1`, `wss-1.1`, `wss-1.0`), selection rules, changes, and upgrade steps. Load for steps 1 and 3.
- **`references/requirements.md`**: normative quotes with section numbers from WS-Security 1.1.1 Core and the UsernameToken, X.509, and SAML token profiles. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [WS-Security: SOAP Message Security Version 1.1.1](https://docs.oasis-open.org/wss-m/wss/v1.1.1/os/wss-SOAPMessageSecurity-v1.1.1-os.html): OASIS Standard, 18 May 2012, checked 2026-12-10.
- [WS-Security: Username Token Profile Version 1.1.1](https://docs.oasis-open.org/wss-m/wss/v1.1.1/os/wss-UsernameTokenProfile-v1.1.1-os.html): OASIS Standard, 18 May 2012, checked 2026-12-10.
- [WS-Security: X.509 Certificate Token Profile Version 1.1.1](https://docs.oasis-open.org/wss-m/wss/v1.1.1/os/wss-x509TokenProfile-v1.1.1-os.html): OASIS Standard, 18 May 2012, checked 2026-12-10.
- [WS-Security: SAML Token Profile Version 1.1.1](https://docs.oasis-open.org/wss-m/wss/v1.1.1/os/wss-SAMLTokenProfile-v1.1.1-os.html): OASIS Standard, 18 May 2012, checked 2026-12-10.
- [WS-Security: SOAP Message Security Version 1.1](https://docs.oasis-open.org/wss/v1.1/wss-v1.1-spec-os-SOAPMessageSecurity.pdf): OASIS Standard, 01 February 2006, checked 2026-12-10.
- [WS-Security: SOAP Message Security Version 1.0](https://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-soap-message-security-1.0.pdf): OASIS Standard, 01 April 2004, checked 2026-12-10.
