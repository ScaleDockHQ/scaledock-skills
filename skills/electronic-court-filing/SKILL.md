---
name: electronic-court-filing
description: >-
  OASIS Electronic Court Filing (ECF) 5.01: build and validate XML court e-filing messages, MDE services, court policy, and SOAP/MTOM Web Services SIP bindings. Covers ECF 5.01, ECF Web Services SIP 5.01, ECF 4.1 (supported), and ECF 4.01 Plus Errata 02 (legacy). Use when implementing or validating court e-filing MDEs, ReviewFiling/RecordDocketing workflows, NIEM-based filing messages, or Genericode court policies. Triggers: OASIS ECF, LegalXML Electronic Court Filing, MDE, ReviewFiling, RecordDocketing, GetPolicy, ServeFiling, WebServicesProfile-5.01.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# Electronic Court Filing (ECF)

OASIS LegalXML Electronic Court Filing (ECF) defines XML message exchanges, Major Design Elements (MDEs), court policies, and service interaction profiles for electronic filing and service between filers and courts.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: MDE producer or consumer (`Filing Assembly`, `Filing Review`, `Court Record`, `Court Policy`, `Court Scheduling`, or `Service` MDE).
- Target version: `ECF 5.01` with `ECF Web Services SIP 5.01` (default). `ECF 4.1` is supported for NIEM 2.x consumers. `ECF 4.01 Plus Errata 02` is legacy: read it and upgrade from it, never author it. See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS LegalXML Electronic Court Filing TC index for a newer revision or version line, and update the pins.

## Invariants

1. **Required MDEs and operation boundaries** (ECF 5.01 § 3.1). A complete ECF 5.01 system MUST include at least one Filing Assembly, Filing Review, and Court Record MDE. An MDE MUST support all required operations for that MDE, and applications combining multiple MDEs MUST preserve ECF 5.01 operations between them for interoperability.
2. **Authoritative versioned court policy** (ECF 5.01 § 5, § 5.1, § 5.2). Each court MUST publish a single active, authoritative, versioned human-readable court policy (with the eight required items in § 5.1) and provide a versioned machine-readable `policyresponse:GetPolicyResponseMessage` via `GetCourtPolicy` or another mechanism.
3. **Case augmentation ordering and uniqueness** (ECF 5.01 § 4.2). Each augmentation MUST NOT substitute more than once for the same augmentation point. Substitutions for `nc:CaseAugmentationPoint` MUST appear in order: `j:CaseAugmentation`, `ecf:CaseAugmentation`, ECF case-type-specific augmentations, then implementation-specific augmentations.
4. **Error code reservation** (ECF 5.01 § 4.5). Errors MUST be reported in `cbrn:ErrorCodeText`. Successful messages MUST return `0`; failed messages MUST NOT return `0`. Codes `0`–`99` are reserved for the ECF specification; implementation-specific codes MUST be `>= 100` and defined in a court-specific `ErrorCodeText.gc` Genericode list.
5. **Document attachments and identifiers** (ECF 5.01 § 4.4, § 6.2.1). Binary document content SHOULD be sent as attachments rather than base-64 embedded (`nc:Base64BinaryObject` is deprecated in ECF 5.01). Each attachment MUST carry a transmission-unique `nc:BinaryURI` content identifier.
6. **Transaction and message identifiers** (ECF 5.01 § 6.2.3–§ 6.2.6). Every message except `payment:PaymentMessage` MUST include at least one message identifier (`nc:DocumentIdentification` with `nc:IdentificationID` and `nc:IdentificationSourceText`), and synchronous/asynchronous responses MUST echo the original message identifier. The Filing Review MDE MUST assign a filing identifier during `ReviewFiling` that MUST appear in all subsequent messages of that transaction.
7. **Filing document hierarchy and clerk review** (ECF 5.01 § 6.1.4, § 6.4.1). Lead documents MUST use `filing:FilingLeadDocument`, with at most one level of connected documents in `filing:FilingConnectedDocument` referencing the lead document via `nc:DocumentAssociation`/`nc:PrimaryDocument` (`structures:ref`) and `ecf:DocumentRelatedCode` set to `parent`. Clerk review dispositions MUST be recorded in `ecf:LeadDocumentReview`/`ecf:ConnectedDocumentReview`, with explanations for rejected filings or documents.
8. **Web Services SIP 5.01 binding** (ECF Web Services SIP 5.01 § 2.1–§ 2.9, § 3). Transmissions MUST use SOAP 1.1 over HTTP 1.1 with MTOM/XOP (`SOAP MTOM 1.0`), carry `urn:oasis:names:tc:legalxml-courtfiling:schema:xsd:WebServicesProfile-5.01` in `<SendingMDEProfileCode>` (except `PaymentMessage` and `PaymentReceiptMessage`), identify the operation as the qualified name of the first child of the SOAP Body, place attachments in separate RFC 2045 MIME parts with unique `Content-ID`s, and publish a WSDL importing the normative MDE WSDL definitions.

## Workflow

1. **Pick the version.** Use `ECF 5.01` and `ECF Web Services SIP 5.01` unless a named consumer requires `ECF 4.1`. Never author `ECF 4.01 Plus Errata 02`.
   -> [`references/versions.md`](references/versions.md)
   ✓ The target version is recorded, and it is not a legacy line.
2. **Apply the pinned requirements.** Walk the normative rules in [`references/requirements.md`](references/requirements.md) for the chosen MDE role, message schemas, court policy, identifiers, and Web Services SIP binding.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable requirement is implemented or explicitly documented as out of scope for the MDE role, citing its spec section.
3. **Upgrade** (only when asked). Follow the upgrade path from `ECF 4.01 Plus Errata 02` or `ECF 4.1` to `ECF 5.01`.
   -> [`references/versions.md`](references/versions.md)
   ✓ The upgraded artifact conforms to ECF 5.01 XSD schemas, NIEM 4.0 augmentations, Genericode code lists, and Web Services SIP 5.01.

## Verify before done

- [ ] Messages validate against the target ECF XSD schemas and referenced Genericode 1.0 code lists (ECF 5.01 § 9; ECF 4.1 § 8).
- [ ] `cbrn:ErrorCodeText` uses `0` for success and `>= 100` (defined in `ErrorCodeText.gc`) for implementation-specific errors (ECF 5.01 § 4.5).
- [ ] Every applicable requirement in [`references/requirements.md`](references/requirements.md) holds for the implemented MDE(s) and transport profile.
- [ ] For Web Services SIP 5.01, the WSDL imports the normative MDE WSDL(s), `<SendingMDEProfileCode>` carries `urn:oasis:names:tc:legalxml-courtfiling:schema:xsd:WebServicesProfile-5.01`, and attachments use MTOM/XOP MIME parts with unique `Content-ID`s.

## Reference index

- **`references/versions.md`**: version lines (`ecf-5.01`, `ecf-webservices-5.01`, `ecf-4.1`, `ecf-4.01`), selection rules, changes between lines, and upgrade steps. Load for steps 1 and 3.
- **`references/requirements.md`**: normative requirements with section citations from all four pinned OASIS ECF specifications. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`, for example `ubl` for OASIS Universal Business Language payment structures referenced by ECF.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Electronic Court Filing Version 5.01](https://docs.oasis-open.org/legalxml-courtfiling/ecf/v5.01/cs01/ecf-v5.01-cs01.html): Committee Specification 01, 29 Sep 2023, checked 2026-12-10.
- [Electronic Court Filing Web Services Service Interaction Profile Version 5.01](https://docs.oasis-open.org/legalxml-courtfiling/ecf-webservices/v5.01/cs01/ecf-webservices-v5.01-cs01.html): Committee Specification 01, 29 Sep 2023, checked 2026-12-10.
- [Electronic Court Filing Version 4.1](https://docs.oasis-open.org/legalxml-courtfiling/ecf/v4.1/cs01/ecf-v4.1-cs01.html): Committee Specification 01, 29 Sep 2023, checked 2026-12-10.
- [Electronic Court Filing Version 4.01 Plus Errata 02](https://docs.oasis-open.org/legalxml-courtfiling/specs/ecf/v4.01/ecf-v4.01-spec/errata02/os/ecf-v4.01-spec-errata02-os-complete.html): OASIS Standard incorporating Approved Errata 02, 07 Jul 2015, checked 2026-12-10.
