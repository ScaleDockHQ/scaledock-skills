# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, or upgrading between lines. Sources: the OASIS specification texts listed in [Sources](../SKILL.md#sources). Statuses reflect the pinned OASIS Election and Voter Services TC publications checked on 2026-12-10: EML 7.0 CS01 explicitly replaces and supersedes EML 6.0 CS01.

## Version lines

| Id        | Line    | Status  | Revision                   | Posture | Publisher                               |
| --------- | ------- | ------- | -------------------------- | ------- | --------------------------------------- |
| `eml-7.0` | EML 7.0 | current | EML v7.0 CS01 (2011-10-27) |         | OASIS Committee Specification 01 (2011) |
| `eml-6.0` | EML 6.0 | legacy  | EML v6.0 CS01 (2010-08-19) |         | OASIS Committee Specification 01 (2010) |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `eml-7.0` (EML 7.0 CS01) for all new EML producers, validators, and localization profiles.
- Treat `eml-6.0` (EML 6.0 CS01) as legacy input only: accept it when an interface capability matrix lists `V6.0` for backward compatibility (§ 6), or upgrade it to `eml-7.0`, but never author new `eml-6.0` artifacts.

## What changed

### EML 7.0 (`eml-7.0`)

Per EML 7.0 § 1.6 ("Changes in this Version") and the corresponding normative sections:

- **UOCAVA / Electronic Ballot Delivery (§ 1.6, § 3.2.4, § 5.1, § 5.4).** Added updates for the USA's UOCAVA (Uniform and Overseas Citizens Assistance in Voting Act) application, introducing the Electronic Ballot Delivery Process (§ 3.2.4) and the `EML 505 - ballot delivery` schema (§ 5.1, § 5.4), which is splittable on `LocalityBoundaries` (§ 4.10).
- **Australian Electoral Commission updates (§ 1.6).** Applied schema updates to match new requirements from the Australian Electoral Commission.
- **W3C XML Signature update (§ 1.6).** Updated the dSig schema reference to the W3C 2002/2008 XML Signature specification (namespace `http://www.w3.org/2000/09/xmldsig#`, prefix `ds`, § 4.6).
- **xNAL v3.0 to xNAL v4.0 (§ 1.6, § 4.6).** Replaced xNAL v3.0 namespaces (`urn:oasis:tc:ciq:xsdschema:xNL:3.0`, `urn:oasis:tc:ciq:xsdschema:xAL:3.0`) with xNAL v4.0 namespaces (`urn:oasis:names:tc:ciq:xnl:4` with prefix `xNL`, and `urn:oasis:names:tc:ciq:xal:4` with prefix `xAL`).
- **Message Headers (§ 5.3).** Grouped common message header details and change history into a dedicated `5.3 Message Headers` section for consistent header handling across exchanges.
- **New Conformance criteria (§ 1.6, § 6).** Strengthened § 6 with RFC 2119 keywords: systems MUST implement all parts relevant to claimed interfaces, exchanged data SHOULD be validated with both XSD schemas and OASIS CAM templates, and business process flows and message exchanges are RECOMMENDED to be fully documented.

### EML 6.0 (`eml-6.0`)

- Publisher status: OASIS Committee Specification 01 (2010-08-19), superseded by EML 7.0 CS01 (2011-10-27).
- Uses `SchemaVersion="6.0"` (§ 4.4), xNAL v3.0 namespaces (`urn:oasis:tc:ciq:xsdschema:xNL:3.0` and `urn:oasis:tc:ciq:xsdschema:xAL:3.0`, § 4.6), and omits `EML 505 - ballot delivery`.

## Upgrading

### `eml-6.0` to `eml-7.0`

1. **Update the version marker (§ 4.4).** Change `SchemaVersion="6.0"` on the `<EML>` root element to `SchemaVersion="7.0"`.
2. **Migrate xNAL namespaces (§ 1.6, § 4.6).** Replace `urn:oasis:tc:ciq:xsdschema:xNL:3.0` with `urn:oasis:names:tc:ciq:xnl:4` (`xNL`) and `urn:oasis:tc:ciq:xsdschema:xAL:3.0` with `urn:oasis:names:tc:ciq:xal:4` (`xAL`), and update any custom EML externals schema imports to xNAL v4.0.
3. **Update XML Signature schemas (§ 1.6).** Point dSig validation and signing to the W3C 2002/2008 XML Signature schema shipped with EML 7.0.
4. **Adopt new schemas and headers where applicable (§ 4.10, § 5.3, § 5.4).** Align message headers with § 5.3; if implementing electronic blank ballot delivery for overseas/uniformed voters, adopt `EML 505 - ballot delivery` (splittable on `LocalityBoundaries`).
5. **Re-validate with XSD and CAM/Schematron (§ 4.5, § 6).** Validate upgraded messages against EML 7.0 XSD schemas and CAM templates (or Schematron rules), update the interface capability matrix to declare `V7.0` generation, and document business process flows per § 6.

## Preview

No preview line is listed. EML 7.0 CS01 (`eml-7.0`) is the newest line this skill tracks.
