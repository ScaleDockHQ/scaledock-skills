# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, or upgrading between WS-Security versions. Sources: the OASIS specification texts listed in [Sources](../SKILL.md#sources).

## Version lines

| Id          | Line              | Status    | Revision                    | Posture | Summary                                                                                                        |
| ----------- | ----------------- | --------- | --------------------------- | ------- | -------------------------------------------------------------------------------------------------------------- |
| `wss-1.1.1` | WS-Security 1.1.1 | current   | OASIS Standard (2012-05-18) |         | Maintenance release folding in 1.1 errata and formal conformance clauses (Core § 17); default target.          |
| `wss-1.1`   | WS-Security 1.1   | supported | OASIS Standard (2006-02-01) |         | Added `wsse11` namespace, `<wsse11:EncryptedHeader>`, `<wsse11:SignatureConfirmation>`, and token profile 1.1. |
| `wss-1.0`   | WS-Security 1.0   | legacy    | OASIS Standard (2004-04-01) |         | Original OASIS Standard (`wsse` and `wsu` 1.0 namespaces); read and upgrade from, never author.                |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `wss-1.1.1` (WS-Security 1.1.1) for all new producers, consumers, and token profile implementations.
- Drop to `wss-1.1` (WS-Security 1.1) only when integrating with a named consumer or compliance profile that explicitly pins the 2006 OASIS Standard.
- Treat `wss-1.0` (WS-Security 1.0) messages and schemas as legacy input to be read or upgraded.

## What changed

### WS-Security 1.1.1 (`wss-1.1.1`)

- Published as OASIS Standard on 18 May 2012 by the OASIS Web Services Security Maintenance (WSS-M) TC.
- Incorporates approved WS-Security 1.1 errata, updates cross-specification references and links across Core and the UsernameToken, X.509, and SAML token profiles, and adds an explicit Conformance section (Core § 17).
- Preserves full wire and namespace compatibility with WS-Security 1.1 (`wsse`, `wsu`, and `wsse11` namespaces remain unchanged; Core § 2.2).

### WS-Security 1.1 (`wss-1.1`)

- Published as OASIS Standard on 01 February 2006.
- Backward-compatible with 1.0: URIs and schema elements defined in 1.0 remain unchanged, while new schema elements and constants use the `wsse11` namespace (`http://docs.oasis-open.org/wss/oasis-wss-wssecurity-secext-1.1.xsd`, Core § 2.2).
- Added `<wsse11:SignatureConfirmation>` (Core § 8.5), `<wsse11:EncryptedHeader>` (Core § 9.3, § 9.4.3–9.4.5), `wsse11:TokenType` on `<wsse:SecurityTokenReference>` (Core § 7.1), `<xenc:EncryptedKey>` reference support (Core § 7.7), UsernameToken password-based key derivation (`<wsse11:Salt>`, `<wsse11:Iteration>`, UsernameToken Profile § 4), and SAML 2.0 assertion support (SAML Token Profile § 3.4).

### WS-Security 1.0 (`wss-1.0`)

- Published as OASIS Standard on 01 April 2004.
- Established the core `wsse` (`http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd`) and `wsu` (`http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd`) namespaces, `<wsse:Security>`, `wsu:Id`, `<wsu:Timestamp>`, and 1.0 UsernameToken and X.509 profiles.

## Upgrading

### `wss-1.0` to `wss-1.1.1`

1. Keep the existing 1.0 `wsse` and `wsu` namespaces unchanged (Core § 2.2) and declare `wsse11` (`http://docs.oasis-open.org/wss/oasis-wss-wssecurity-secext-1.1.xsd`) wherever 1.1+ features are used.
2. When encrypting whole SOAP header blocks, wrap `<xenc:EncryptedData>` in `<wsse11:EncryptedHeader>` and copy `mustUnderstand`, `actor`/`role`, and `relay` from the referencing `<wsse:Security>` header (Core § 9.4.3).
3. If signature confirmation is required, emit and sign `<wsse11:SignatureConfirmation>` in responses for every processed request `<ds:Signature>` (Core § 8.5.1).
4. When using UsernameToken key derivation, replace `<wsse:Password>` with `<wsse11:Salt>` and `<wsse11:Iteration>` (UsernameToken Profile § 4); when referencing SAML 2.0 assertions, include `wsse11:TokenType` and use Direct URI references for remote assertions (SAML Token Profile § 3.4).
5. Enforce duplicate-ID fault detection (Core § 13.2.7), mutual exclusion of `wsu:Id` and `xml:id` on the same element (Core § 4.1), and Core § 17 conformance.

### `wss-1.1` to `wss-1.1.1`

1. No namespace or wire-format changes are required; update specification references to the 18 May 2012 OASIS Standard texts.
2. Verify compliance with Core § 17 Conformance (Sections 2, 4, and 5 plus enabled capabilities in the `secext` and `utility` schemas) and the errata clarifications folded into 1.1.1.

## Preview

No preview line is listed. WS-Security 1.1.1 (`wss-1.1.1`) is the latest OASIS Standard tracked by this skill.
