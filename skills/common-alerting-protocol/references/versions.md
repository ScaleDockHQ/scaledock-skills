# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, or upgrading from CAP 1.1 to CAP 1.2. Sources: the OASIS specification texts listed in [Sources](../SKILL.md#sources).

## Version lines

| Id    | Line    | Status  | Revision                                                  | Posture | Summary                                                  |
| ----- | ------- | ------- | --------------------------------------------------------- | ------- | -------------------------------------------------------- |
| `1.2` | CAP 1.2 | current | OASIS Standard (2010-07-01)                               |         | Default target (`urn:oasis:names:tc:emergency:cap:1.2`). |
| `1.1` | CAP 1.1 | legacy  | OASIS Standard (2005-10-01), Approved Errata (2007-10-02) |         | Superseded by CAP 1.2; read and upgrade from only.       |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `1.2` (CAP 1.2, OASIS Standard 01 July 2010).
- Treat `1.1` (CAP 1.1, including its 2007 Approved Errata) as input to an upgrade only; do not author new CAP 1.1 messages.
- CAP 1.0 (OASIS Standard, 2004-04-01) is historical; note that CAP 1.2 § 3.2.2 retains a backward-compatibility rule treating deprecated CAP 1.0 `<certainty>` value `"Very Likely"` as equivalent to `"Likely"`.

## What changed

### CAP 1.2 (from CAP 1.1 + Approved Errata, Appendix C)

- **Namespace** (§ 3.2.1, § 3.4): Updated to `urn:oasis:names:tc:emergency:cap:1.2` (from `urn:oasis:names:tc:emergency:cap:1.1`).
- **New `<responseType>` values** (§ 3.2.2, Appendix C): Added `"Avoid"` and `"AllClear"` alongside `"Shelter"`, `"Evacuate"`, `"Prepare"`, `"Execute"`, `"Monitor"`, `"Assess"`, and `"None"`.
- **Mandatory `<mimeType>` on `<resource>`** (§ 3.2.3, Appendix C): Changed `<mimeType>` from optional to REQUIRED, and added note that `<size>` SHOULD be included if available for `<uri>`-based resources.
- **Expanded `<addresses>` scope** (§ 3.2.1, Appendix C): `<addresses>` remains REQUIRED when `<scope>` is `"Private"`, and is now explicitly OPTIONAL when `<scope>` is `"Public"` or `"Restricted"`.
- **Decimal `<altitude>` and `<ceiling>`** (§ 3.4, Appendix C): Changed XML Schema types for `<altitude>` and `<ceiling>` from `xs:string` to `xs:decimal`.
- **DateTime Data Type specification** (§ 3.3.2, § 3.4, Appendix C): Moved normative DateTime rules to Implementation Notes and enforced the regex pattern `\d\d\d\d-\d\d-\d\dT\d\d:\d\d:\d\d[-,+]\d\d:\d\d` in `CAP-v1.2.xsd`.
- **Polygon and character entity clarifications** (§ 3.2.4, § 3.3.3, Appendix C): Clarified `<polygon>` requires at least 4 coordinate pairs with identical first and last pairs, and discouraged character entity references (e.g., `&nbsp;`).
- **Security and XML signatures** (§ 3.3.4.1, § 3.4, Appendix C): Removed XML Digital Encryption (`<EncryptedData>`) from CAP messages; updated XML Schema to allow multiple `<Signature>` elements (`xs:any` in `http://www.w3.org/2000/09/xmldsig#`).
- **Conformance section and ASN.1** (§ 3.5, § 4, Appendix C): Incorporated the CAP 1.1 Approved Errata ASN.1 schema directly and added normative Section 4 Conformance targets (Message, Producer, Consumer).

## Upgrading

### 1.1 to 1.2

1. Update the root `<alert>` XML namespace from `urn:oasis:names:tc:emergency:cap:1.1` to `urn:oasis:names:tc:emergency:cap:1.2` (§ 3.2.1).
2. Ensure every `<resource>` element includes a valid `[RFC 2046]` `<mimeType>` (§ 3.2.3).
3. Verify `<altitude>` and `<ceiling>` values are valid `xs:decimal` numbers (and that `<ceiling>` never appears without `<altitude>`) (§ 3.2.4, § 3.4).
4. Verify all `<sent>`, `<effective>`, `<onset>`, and `<expires>` timestamps match `YYYY-MM-DDThh:mm:ss[+-]hh:mm` with `-00:00` for UTC (never `Z`) (§ 3.3.2).
5. Verify every `<polygon>` has at least 4 coordinate pairs and closes on its first pair (§ 3.2.4).
6. Remove any XML Digital Encryption (`<EncryptedData>`) elements; if signing, use only `[XMLSIG]` Enveloped Signatures as direct children of `<alert>` (§ 3.3.4.1).
7. Validate the upgraded XML 1.0 document against `https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2.xsd` and verify Section 3 rules (§ 4.2).

## Preview

No preview line is listed. As checked on 2026-12-10 at `https://docs.oasis-open.org/emergency/cap/`, CAP 1.2 is the latest published OASIS version line.
