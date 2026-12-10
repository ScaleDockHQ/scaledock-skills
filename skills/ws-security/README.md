# ws-security

An agent skill for the OASIS Web Services Security (WS-Security) SOAP Message Security specification and its UsernameToken, X.509 Certificate, and SAML token profiles.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill ws-security
```

Then ask the agent to apply WS-Security 1.1.1 when constructing, signing, encrypting, or validating SOAP `<wsse:Security>` headers and tokens.

## What it covers

- SOAP Message Security (`<wsse:Security>`, `wsu:Id`, XML Signature, XML Encryption, `<wsse11:EncryptedHeader>`, `<wsse11:SignatureConfirmation>`, `<wsu:Timestamp>`, and SOAP Fault error codes).
- UsernameToken Profile 1.1.1 (password digests, nonces, and password-based key derivation).
- X.509 Certificate Token Profile 1.1.1 (token references, SubjectKeyIdentifier, and certificate-substitution protection).
- SAML Token Profile 1.1.1 (`holder-of-key` and `sender-vouches` confirmation, SAML 1.1 and 2.0 assertion references).
- The version lines in the table below, pinned to the revisions in `metadata.json`.

## Versions

| Line              | Status                |
| ----------------- | --------------------- |
| WS-Security 1.1.1 | current               |
| WS-Security 1.1   | supported             |
| WS-Security 1.0   | legacy (upgrade from) |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [WS-Security: SOAP Message Security Version 1.1.1](https://docs.oasis-open.org/wss-m/wss/v1.1.1/os/wss-SOAPMessageSecurity-v1.1.1-os.html): OASIS Standard, 18 May 2012.
- [WS-Security: Username Token Profile Version 1.1.1](https://docs.oasis-open.org/wss-m/wss/v1.1.1/os/wss-UsernameTokenProfile-v1.1.1-os.html): OASIS Standard, 18 May 2012.
- [WS-Security: X.509 Certificate Token Profile Version 1.1.1](https://docs.oasis-open.org/wss-m/wss/v1.1.1/os/wss-x509TokenProfile-v1.1.1-os.html): OASIS Standard, 18 May 2012.
- [WS-Security: SAML Token Profile Version 1.1.1](https://docs.oasis-open.org/wss-m/wss/v1.1.1/os/wss-SAMLTokenProfile-v1.1.1-os.html): OASIS Standard, 18 May 2012.
- [WS-Security: SOAP Message Security Version 1.1](https://docs.oasis-open.org/wss/v1.1/wss-v1.1-spec-os-SOAPMessageSecurity.pdf): OASIS Standard, 01 February 2006.
- [WS-Security: SOAP Message Security Version 1.0](https://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-soap-message-security-1.0.pdf): OASIS Standard, 01 April 2004.

## License

MIT
