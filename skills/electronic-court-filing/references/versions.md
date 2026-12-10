# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, or upgrading between ECF versions. Sources: the pinned OASIS specification texts listed in [Sources](../SKILL.md#sources), checked 2026-12-10.

## Version lines

| Id                     | Line                      | Status    | Revision                                                     | Family          | Summary                                                                   |
| ---------------------- | ------------------------- | --------- | ------------------------------------------------------------ | --------------- | ------------------------------------------------------------------------- |
| `ecf-5.01`             | ECF 5.01                  | current   | Committee Specification 01 (2023-09-29)                      | core            | Default core ECF line: NIEM 4.0, UBL 2.2, 6 MDEs, scheduling, Genericode. |
| `ecf-webservices-5.01` | ECF Web Services SIP 5.01 | current   | Committee Specification 01 (2023-09-29)                      | webservices-sip | Companion SOAP 1.1 / HTTP 1.1 / MTOM/XOP transport profile for ECF 5.01.  |
| `ecf-4.1`              | ECF 4.1                   | supported | Committee Specification 01 (2023-09-29)                      | core            | Maintenance/enhancement release on NIEM 2.x for existing ECF 4.x courts.  |
| `ecf-4.01`             | ECF 4.01 Plus Errata 02   | legacy    | OASIS Standard incorporating Approved Errata 02 (2015-07-07) | core            | Superseded by ECF 4.1 and ECF 5.01; read and upgrade from, never author.  |

Statuses: **current** is the default target; **supported** is released and still a valid target when a named consumer needs it; **legacy** is superseded, read and upgraded from but never authored.

## Which version to use

- Default to `ecf-5.01` together with `ecf-webservices-5.01` for all new ECF implementations.
- Drop to `ecf-4.1` only when interoperating with a named court or e-filing manager that operates on the NIEM 2.x ECF 4.x line.
- Treat `ecf-4.01` artifacts as inputs to an upgrade to `ecf-4.1` or `ecf-5.01`. Never author new `ecf-4.01` integrations.

## What changed

### ECF 5.01 (vs. ECF 4.01 / 4.1)

- **Six MDEs instead of four** (§ 2.1, § 3.1): adds the `Court Policy MDE` (separating policy retrieval from Filing Review MDE to support multi-FilingReview deployments) and the optional `Court Scheduling MDE` (using OASIS WS-Calendar). Renames `Legal Service MDE` to `Service MDE`.
- **New operations** (§ 2.1, § 3.2, § 6.1): adds `CancelFiling`, `ServeProcess` (limited electronic service of process), Document Stamp operations, and scheduling operations (`GetCourtSchedule`, `RequestCourtDate`, `ReserveCourtDate`, `NotifyCourtDate`). Renames `RecordFiling` to `RecordDocketing` (`docket:RecordDocketingMessage`).
- **NIEM 4.0 and UBL 2.2** (§ 2.1, § 2.1.1, § 2.1.2): upgrades from NIEM 2.x to NIEM 4.0 (using NIEM 4.0 augmentation points such as `nc:CaseAugmentationPoint` and `structures:id`/`structures:ref` rules) and UBL 2.2 (`cac:Address`, `cac:AllowanceCharge`, `cac:Payment`).
- **Genericode code lists and error codes** (§ 2.1, § 4.5, § 5.2.2): aligns with NIEM Code Lists 1.0 using Genericode 1.0, reserves `cbrn:ErrorCodeText` `0`–`99` for ECF (`0` = success) and requires `>= 100` in `ErrorCodeText.gc` for implementation-specific errors.
- **Attachments** (§ 4.4): deprecates base-64 embedded documents (`nc:Base64BinaryObject`) in favor of MIME attachments referenced via `nc:BinaryURI`.

### ECF Web Services SIP 5.01

- Defines profile URI `urn:oasis:names:tc:legalxml-courtfiling:schema:xsd:WebServicesProfile-5.01` (§ 2.1).
- Mandates SOAP 1.1 over HTTP 1.1 with W3C SOAP 1.1 Binding for MTOM 1.0 (`SOAP MTOM 1.0`) replacing WS-I Attachments Profile 1.0 (§ 1.2.7, § 2.2).
- Normative WSDL definitions for all six MDEs importing `schema/wrappers.xsd` from ECF 5.01 (§ 1.2.4, § 3).

### ECF 4.1 (vs. ECF 4.01 Plus Errata 02)

- Minor enhancement release addressing message and schema issues identified by ECF 4.0/4.01 implementers (§ 1.3); not guaranteed to be backward-compatible with ECF 4.0/4.01 (§ 1.2).
- Adds explicit MDE Operations section (§ 5) enumerating provided and consumed operations for each of the four MDEs.
- Clarifies asynchronous response routing in § 3.3.1.7: when `<RequireAsynchronousResponsesIndicator>` in `CourtPolicyResponseMessage` is `true`, both `<SendingMDELocationID>` and `<SendingMDEProfileCode>` MUST be included in messages that support them.

## Upgrading

### `ecf-4.01` to `ecf-4.1`

1. Re-generate or update XML bindings against the ECF 4.1 XSD schemas and Genericode code lists (§ 4, § 8), noting that ECF 4.1 is not guaranteed backward-compatible with ECF 4.01 (§ 1.2).
2. Verify each MDE implements all required provided and consumed operations listed in ECF 4.1 § 5.
3. Check `CourtPolicyResponseMessage` for `<RequireAsynchronousResponsesIndicator>`; when `true`, populate `<SendingMDELocationID>` and `<SendingMDEProfileCode>` on all applicable messages (§ 3.3.1.7).
4. Validate sample messages against ECF 4.1 XSDs and court constraint schemas (§ 2.4.5, § 8).

### `ecf-4.01` or `ecf-4.1` to `ecf-5.01` (with `ecf-webservices-5.01`)

1. Migrate XML schemas from NIEM 2.x to NIEM 4.0 and UBL 2.2; replace ECF 4.x `CoreFilingMessage` and `RecordFiling` with `filing:FilingMessage` and `RecordDocketing` (`docket:RecordDocketingMessage`) (§ 2.1, § 4.1, § 6.1.8).
2. Order case augmentations substituting for `nc:CaseAugmentationPoint` per § 4.2 (`j:CaseAugmentation`, `ecf:CaseAugmentation`, case-type augmentation, implementation-specific augmentation) and enforce NIEM NDR `structures:ref` rules (empty element with `xsi:nil="true"`).
3. Move `GetPolicy` hosting to a `Court Policy MDE` if separating policy from `Filing Review MDE` (§ 3.1, § 5.2), and update court policy extensions to use `policyresponse:SchemaExtension` and `policyresponse:CodeListExtension` (§ 5.2.1, § 5.2.2).
4. Replace embedded `nc:Base64BinaryObject` payloads with MTOM/XOP MIME attachments referenced via `nc:BinaryURI` (§ 4.4; Web Services SIP § 2.8, § 2.9).
5. Update error reporting to `cbrn:ErrorCodeText` (`0` for success; `>= 100` in `ErrorCodeText.gc` for court-specific errors) (§ 4.5).
6. Update the Web Services SIP binding to `urn:oasis:names:tc:legalxml-courtfiling:schema:xsd:WebServicesProfile-5.01` and import the six normative ECF 5.01 MDE WSDL files (§ 2.1, § 3).
7. Validate all messages, policies, and WSDLs against ECF 5.01 § 9 and Web Services SIP 5.01 § 4 conformance requirements.

## Preview

No preview line is listed. The pinned Committee Specification 01 releases (`ecf-5.01`, `ecf-webservices-5.01`, `ecf-4.1`) are the newest lines published by the OASIS LegalXML Electronic Court Filing TC as of 2026-12-10.
