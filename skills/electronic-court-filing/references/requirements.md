# Normative requirements from the pinned specifications

These requirements were extracted from the pinned OASIS Electronic Court Filing (ECF) specification texts on 2026-12-10. Apply the sections matching the target version line and MDE role.

## ECF 5.01

Source: https://docs.oasis-open.org/legalxml-courtfiling/ecf/v5.01/cs01/ecf-v5.01-cs01.html (Committee Specification 01, 29 Sep 2023)

### Architecture and MDE conformance

- **§ 3.1 Major Design Elements.** A complete ECF 5.01 system MUST include at least one each of the Filing Assembly, Filing Review, and Court Record MDEs. When multiple MDEs are implemented by a single court, vendor, or application, the application MUST maintain the ECF 5.01 specified operations between each MDE so other applications can interoperate. An MDE MUST support all required operations for that MDE.
- **§ 3.2.1 / § 3.2.2 Processes.** Operations marked required in the Filing and Service Process MUST be implemented in a normative ECF 5.01 system; required operations in the Scheduling Process MUST occur when a Court Scheduling MDE is implemented.
- **§ 9 Conformance.** An implementation conforms with ECF 5.01 if it meets the requirements in Introduction (§ 1), Service Model (§ 3), Information Model (§ 4), and Court Policy (§ 5), including conformance with the XSD schemas and Genericode code lists referenced in § 4 and § 5.

### Information model, augmentations, attachments, and errors

- **§ 4.2 Case Augmentations.** Multiple augmentations MAY substitute for the same augmentation point, but each augmentation MUST NOT substitute more than once for the same augmentation point. Augmentations substituting for `nc:CaseAugmentationPoint` MUST appear in order: `j:CaseAugmentation`, `ecf:CaseAugmentation`, ECF case-type-specific augmentations (`appellate`, `bankruptcy`, `citation`, `civil`, `criminal`, `domestic`, `juvenile`), then implementation-specific case augmentations. Case type and category SHOULD be indicated with `ecf:CaseTypeCode`; the presence or absence of a case-type augmentation SHOULD NOT be treated as the case-type indicator.
- **§ 4.4 Attachments.** Binary document content SHOULD be transmitted as one or more attachments. Each attachment MUST include a content identifier unique to the specific message exchange and referenced via `nc:BinaryURI`. Base-64 embedding via `nc:Base64BinaryObject` is deprecated in ECF 5.01.
- **§ 4.5 Error Handling.** Errors MUST be reported with `cbrn:ErrorCodeText`. Successful request and response messages MUST return `cbrn:ErrorCodeText` of `0`. Failed messages MUST NOT return `0` and SHOULD return an appropriate court-policy error code with detail in `cbrn:ErrorCodeDescriptionText`. Codes `0` to `99` are reserved for the ECF specification and MUST NOT be used for implementation-specific errors; implementation-specific error codes MUST be `>= 100` and defined in a court-specific `ErrorCodeText.gc` code list.

### Court policy

- **§ 5 Court Policy.** A court MUST have only one active, authoritative set of human-readable and machine-readable court policies at a given time, and each MUST carry a version number.
- **§ 5.1 Human-Readable Court Policy.** Each court MUST publish a human-readable court policy containing: (1) unique court identifier, (2) location of the machine-readable court policy, (3) definition of a lead document, (4) how filer identifiers are maintained, (5) how the court processes/dockets filings, (6) any ECF-optional elements mandated by the court, (7) data property restrictions other than code lists, and (8) any other local e-filing rules.
- **§ 5.2 Machine-Readable Court Policy.** Some form of machine-readable court policy (`policyresponse:GetPolicyResponseMessage`) MUST exist and MUST be provided to the Filing Assembly MDE via `GetCourtPolicy` or another means.
- **§ 5.2.1 Court-Specific Augmentations.** Court-specific augmentations MUST be defined as NIEM NDR § 10.4 augmentations and referenced via `policyresponse:DevelopmentPolicy/policyresponse:SchemaExtension` with `policyresponse:ExtensionCanonicalURI`, `policyresponse:ExtensionCanonicalVersionURI`, and `policyresponse:ExtensionLocationURI`.
- **§ 5.2.2 Court-Specific Code Lists.** Courts SHOULD publish Genericode 1.0 code lists; values SHOULD be a superset of the specification-provided list (`nc:BinaryFormatText` in `BinaryFormatText.gc` MUST conform to IANA Media Types and need not be a superset; `IdentificationCategoryDescriptionText.gc` MUST be a superset). Implementations MUST define `LocationCountryName.gc`. All court-specific lists MUST be itemized in court policy via `policyresponse:RuntimePolicy/policyresponse:CodeListExtension` with version and URL.

### Operation, identifier, and message business rules

- **§ 6.1.4 ReviewFiling.** A Filing Assembly MDE MUST submit at least one `filing:FilingMessage` via `ReviewFiling` on the Filing Review MDE, recording departure time in `nc:DocumentPostDate`. Reviewed and dispositioned documents MUST record clerk review results in `docket:RecordDocketingMessage` and/or `reviewfilingcallback:NotifyFilingReviewCompleteMessage` using `ecf:LeadDocumentReview` and `ecf:ConnectedDocumentReview` (with `ecf:DocumentReviewStatus` and explanations for rejections).
- **§ 6.1.5 ServeFiling.** `ServeFiling` MUST NOT be used to serve parties in a new case or persons/organizations not yet made party to the case. If a court supports electronic service, each Filing Assembly MDE MUST support service operations for its clients.
- **§ 6.1.7 CancelFiling.** When a filing is cancelled, `reviewfilingcallback:NotifyFilingReviewCompleteMessage` MUST set `ecf:FilingReviewStatusCode` to `cancelled` and include the filing identifier.
- **§ 6.1.8 RecordDocketing & § 6.1.9 NotifyDocketingComplete.** If the clerk accepts the filing, the Filing Review MDE MUST invoke `RecordDocketing` on the Court Record MDE. When `<RequireAsynchronousResponsesIndicator>` in court policy is `true`, the Court Record MDE MUST invoke `NotifyDocketingComplete` on the Filing Review MDE.
- **§ 6.2.1–§ 6.2.10 Identifiers.**
  - Attachment identifiers (`nc:BinaryURI`) MUST be unique within a message transmission (§ 6.2.1).
  - Case identifiers (`ecf:CaseTrackingID`) MUST be provided when previously assigned (§ 6.2.2).
  - Court identifiers (`nc:OrganizationIdentification/nc:IdentificationID`) MUST be universally unique to a court and present whenever `j:CaseCourt` appears (§ 6.2.3).
  - Filing identifiers MUST be assigned by the Filing Review MDE during `ReviewFiling` (`nc:DocumentIdentification` with `nc:IdentificationCategoryDescriptionText` = `filingID`) and included in all subsequent messages of that transaction (§ 6.2.4).
  - Every message except `payment:PaymentMessage` MUST have at least one message identifier (`nc:DocumentIdentification` with `nc:IdentificationID` and `nc:IdentificationSourceText`); all synchronous and asynchronous responses MUST also include the original request's message identifier (§ 6.2.5).
  - Document identifiers MUST be unique within a court and returned to the originating MDE in asynchronous responses (§ 6.2.6).
  - Event identifiers MUST be unique within a case (§ 6.2.7); MDE identifiers MUST be unique within a communications infrastructure (§ 6.2.8); participant identifiers MUST be unique within an e-filing system (§ 6.2.9); service recipient identifiers MUST be unique within the Service MDE (§ 6.2.10).
- **§ 6.4.1 filing:FilingMessage.** Must express the filing party/parties and any party whose document is being responded to. Lead documents MUST use `filing:FilingLeadDocument`, with at most one level of connected documents in `filing:FilingConnectedDocument` referencing the lead document via `nc:DocumentAssociation`/`nc:PrimaryDocument` (`structures:ref`) and `ecf:DocumentRelatedCode` = `parent`.
- **§ 6.4.3 docket:RecordDocketingMessage.** Court record systems SHOULD retain complete message transmissions (envelopes and headers) for evidentiary purposes. Clerk edits SHOULD go into `docket:CorrectedCase` / `ecf:ReviewedDocument` (containing complete information if used); if `docket:CorrectedCase` is omitted, clerk case modifications MUST be reflected in `nc:Case`.
- **§ 7.1 & § 8.1 Profile Requirements.** Service interaction profiles MUST define transport protocol, MDE addressing, operation addressing, request/invocation, and synchronous response mode (§ 7.1). Document signature profiles (except Null) MUST assert signer name, signed date, and allow multiple signatures per document (§ 8.1).

## ECF Web Services SIP 5.01

Source: https://docs.oasis-open.org/legalxml-courtfiling/ecf-webservices/v5.01/cs01/ecf-webservices-v5.01-cs01.html (Committee Specification 01, 29 Sep 2023)

- **§ 1.2.1–§ 1.2.8 Referenced Specifications.** Compliance is REQUIRED with XML Schema 1.0, Namespaces in XML, SOAP 1.1, WSDL 1.1, XML-Signature, WS-I Basic Profile 1.1 (with SOAP 1.1 Binding for MTOM 1.0 / XOP 1.0 replacing WS-I Attachments Profile 1.0 and Simple SOAP Binding Profile), and WS-I Basic Security Profile 1.1 (with E0002 security tokens and R3103 Detached Signature).
- **§ 2.1 Service Interaction Profile Identifier.** Identified by URI `urn:oasis:names:tc:legalxml-courtfiling:schema:xsd:WebServicesProfile-5.01`. Except for `PaymentMessage` and `PaymentReceiptMessage`, all ECF 5.01 messages sent via this profile MUST include this URI in `<SendingMDEProfileCode>`. Supporting courts MUST list it in `<SupportedMessageProfile>` in `CourtPolicyResponseMessage`.
- **§ 2.2 Transport Protocol.** Every message transmission MUST be encapsulated in a SOAP 1.1 message over HTTP 1.1 per WS-I BP 1.1 and SOAP MTOM 1.0. A SOAP envelope MUST contain one or more ECF 5.01 messages and MAY contain one or more attachments.
- **§ 2.3 MDE Addressing.** Transmissions MUST identify sending and receiving MDEs with universally unique permanent HTTP or HTTPS URLs matching `<soap:address location="...">` in the implementation WSDL.
- **§ 2.4 & § 2.5 Operation Addressing & Invocation.** Every transmission MUST identify an ECF-required or court-policy-enabled operation, or be a synchronous response. Unsupported operations MUST return `<cbrn:MessageContentError>` or a `SOAPFault`. The qualified operation name MUST be the first child element of the SOAP Body (per SOAP 1.1 § 7.1).
- **§ 2.6 & § 2.7 Synchronous & Asynchronous Responses.** Synchronous responses MUST use the MIME binding in SOAP MTOM 1.0 § 4.1.1. Asynchronous responses MUST be delivered back to the sending MDE via the Web Services SIP conforming to § 2.5.
- **§ 2.8 & § 2.9 Delimiters & Attachment Identifiers.** ECF 5.01 messages MUST be in the SOAP Body; attachments MUST be in separate RFC 2045 MIME parts, each with a unique RFC 2045 `Content-ID`.
- **§ 2.10–§ 2.16 Security, Reliability, and Auditing.** Digital signatures MUST conform to WS-I BSP 1.1 § 8 / XMLDSIG (§ 2.10). Messages/attachments MUST be encrypted with the recipient's public key or unencrypted (§ 2.12). When authentication is required, credentials MUST follow RFC 2617 (§ 2.13). Requests with WS-RM 1.1 reliability headers MUST receive WS-RM 1.1 headers in response (§ 2.14). Implementations MUST preserve the complete SOAP message (envelope, attachments, signatures) for auditing (§ 2.16).
- **§ 3 Service Definitions & § 4 Conformance.** Implementations MUST publish a WSDL importing one or more normative MDE WSDLs (`CourtPolicyMDE.wsdl`, `CourtRecordMDE.wsdl`, `CourtSchedulingMDE.wsdl`, `FilingAssemblyMDE.wsdl`, `FilingReviewMDE.wsdl`, `ServiceMDE.wsdl`), which import `schema/wrappers.xsd` from ECF 5.01, and meet all requirements in § 1–§ 3.

## ECF 4.1 (supported)

Source: https://docs.oasis-open.org/legalxml-courtfiling/ecf/v4.1/cs01/ecf-v4.1-cs01.html (Committee Specification 01, 29 Sep 2023)

- **§ 2.2 Major Design Elements.** Defines four MDEs (`Filing Assembly`, `Filing Review`, `Court Record`, `Legal Service`); a complete ECF 4.1 system MUST include at least one Filing Assembly, Filing Review, and Court Record MDE, and each MDE MUST support all required operations for that MDE (enumerated in § 5).
- **§ 2.4 Court Policy.** A court MUST have one active authoritative policy; human-readable and machine-readable policies MUST share the same release dates and carry version numbers (SHOULD follow `MAJOR.MINOR.PATCH`). Human-readable policy MUST include the eight required items (§ 2.4.1).
- **§ 3.3.1.7 Asynchronous Responses.** When `<RequireAsynchronousResponsesIndicator>` in `CourtPolicyResponseMessage` is `true`, both `<SendingMDELocationID>` and `<SendingMDEProfileCode>` MUST be included in all ECF 4.1 messages that contain those elements.
- **§ 6.1, § 7.1, § 8 Conformance.** Service interaction profiles MUST satisfy § 6.1; document signature profiles (except Null) MUST satisfy § 7.1; implementations conform by meeting § 1–§ 6 including the XSD schemas and Genericode code lists in § 3–§ 4.

## ECF 4.01 Plus Errata 02 (legacy — read and upgrade from only)

Source: https://docs.oasis-open.org/legalxml-courtfiling/specs/ecf/v4.01/ecf-v4.01-spec/errata02/os/ecf-v4.01-spec-errata02-os-complete.html (OASIS Standard incorporating Approved Errata 02, 07 Jul 2015)

- **§ 2.2 & § 2.4 Architecture & Court Policy.** Four MDEs (`Filing Assembly`, `Filing Review`, `Court Record`, `Legal Service`); machine-readable policy is served by the Filing Review MDE via `GetCourtPolicy` (§ 2.4.2). If court-specific constraint schemas are used, instances MUST validate against both ECF schemas and court constraint schemas (§ 2.4.5).
- **§ 3.2.4–§ 3.2.8 Core Process Rules.** `ReviewFiling` submits to Filing Review MDE; `RecordFiling` records in Court Record MDE; `NotifyDocketingComplete` and `NotifyFilingReviewComplete` return callbacks; `NotifyFilingReviewComplete` MUST include a FIPS 180-4 SHA-256 document hash and, when paid and accepted, a payment receipt (§ 3.2.8).
- **§ 3.3.1.3 Court Identifiers.** Court identifiers MUST follow `<Internet domain of the court administrator>:<unique identifier within the court system>`.
- **§ 7 Conformance.** Conforms by meeting § 1–§ 6 including the XSD schemas and Genericode code lists in § 3 and § 4.
