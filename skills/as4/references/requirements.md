# Requirements from the pinned text

These normative requirements were extracted from the pinned OASIS specifications on 2026-12-10. Apply the sections that match the active specification line and role.

## AS4 Profile 1.0

Source: https://docs.oasis-open.org/ebxml-msg/ebms/v3.0/profiles/AS4-profile/v1.0/os/AS4-profile-v1.0-os.html

- **§ 2.1.1 Feature Set (ebHandler):** Message partition channels (MPC) MUST be supported in addition to the default channel, so that selective pulling by a partner MSH is possible. AS4 handlers MUST be able to use the `@mpc` attribute and process it as expected.
- **§ 2.1.1 Feature Set (ebHandler):** Support for attachments, Message Properties, and processing messages that contain both a signal message unit (`eb:SignalMessage`) and a user message unit (`eb:UserMessage`) MUST be supported on both sending and receiving sides.
- **§ 2.1.2 WS-I Conformance Profiles:** Compliance with the referenced WS-I profiles is REQUIRED whenever related features are used (for `ebHandler`, only SOAP 1.2 is required, so SOAP 1.1-dependent requirements do not apply).
- **§ 2.1.3 Processing Mode Parameters:** An AS4 handler MUST support and understand every P-Mode parameter marked as required for its conformance profile.
- **§ 2.3.1 Feature Set (Minimal Client):** One-way/Push and One-way/Pull MEPs MUST be supported as Initiating partner (Pull is relaxed in the Minimal Sender Conformance Clause); support for Receipts (`PMode[1].Security.SendReceipt=true`), WS-ReliableMessaging, and Reception Awareness is NOT REQUIRED.
- **§ 3.1 Compression:** The `eb:PartInfo` element in the message header relating to a compressed message part MUST have an `eb:Property` element with `@name="CompressionType"`, and the content type of the compressed attachment MUST be `"application/gzip"`.
- **§ 3.2 Reception Awareness and Duplicate Detection:** Reception awareness error handling is REQUIRED. When resending a User message because an expected `eb:Receipt` was not received, `eb:MessageInfo/eb:MessageId` of the resent message and the original User message MUST be the same. When non-repudiation of receipt is required, the sender MUST ensure the hash values for the digests included in the Receipt (`ebbpsig:MessagePartNRInformation`) do not vary from the original message to retries.
- **§ 4.3 Processing Mode Parameter (Multi-Hop):** When multi-hop is enabled on a P-Mode, the ebMS header in AS4 user messages MUST have a SOAP 1.2 `role` attribute set to `http://docs.oasis-open.org/ebxml-msg/ebms/v3.0/ns/part2/200811/nextmsh`.
- **§ 4.4 AS4 Endpoint Requirements (Multi-Hop):** AS4 endpoints MUST NOT send initiating error messages, and are NOT REQUIRED to support `wsa:ReplyTo` or `wsa:FaultTo` when generating responses.
- **§ 5.1.3 Security Element:** When using digital signatures or encryption, an AS4 MSH implementation is REQUIRED to use the Web Services Security X.509 Certificate Token Profile (`WSS11-X509`).
- **§ 5.1.4 Signing Messages:** AS4 MSH implementations are REQUIRED to use Detached Signatures as defined by `[XMLDSIG]` when signing AS4 user or signal messages (Enveloped Signatures are not supported or authorized). Implementations are REQUIRED to include the entire `eb:Messaging` SOAP header block and the (possibly empty) SOAP Body in the signature; `eb:Messaging` SHOULD be referenced using the `id` attribute.
- **§ 5.1.5 Signing SOAP with Attachments Messages:** AS4 MSH implementations are REQUIRED to use the `Attachment-Content-Only` transform when building application payloads with SOAP with Attachments (`Attachment-Complete` is not supported), and are REQUIRED to include the entire `eb:Messaging` header block and all MIME body parts of included payloads in the signature.
- **§ 5.1.6 Encrypting Messages:** If an AS4 user message is encrypted, AS4 MSH implementations MUST encrypt ALL payload parts (including the SOAP Body if payload data is packaged there) and SHALL NOT encrypt the `eb:Messaging` header. If confidentiality of `eb:Messaging` header data is required, implementations SHOULD use transport-level security.
- **§ 5.1.7 Encrypting SOAP with Attachments Messages:** When encrypting SOAP with Attachments payloads, AS4 MSH implementations are REQUIRED to encrypt the MIME body parts of included payloads.
- **§ 5.1.8 Generating Receipts:** When a Receipt is used solely for reception awareness, the Receipt MUST contain a copy of the `eb:UserMessage` structure of the received AS4 message, and `eb:SignalMessage/eb:MessageInfo/eb:RefToMessageId` contains the message identifier of the received message.
- **§ 5.1.9 MIME Header and Filename Information:** The `Content-Disposition` header on MIME body parts, when used, MUST carry file name information; implementations MUST support setting it when sending and reading it when receiving, and SHOULD use TLS/SSL when filenames must be kept confidential.

## AS4 Four-Corner Profile 1.0

Source: https://docs.oasis-open.org/bdxr/bdx-as4/v1.0/cs01/bdx-as4-v1.0-cs01.html

- **§ 2.1 Introduction:** A conformant Access Point in a four-corner network implementing this specification MUST comply with the P-Mode parameter values and configurations specified in section 2.
- **§ 2.2.2 PMode.Initiator.Party:** The Party ID of the sending Access Point (Corner 2) MUST be identical to the Subject CN field of the certificate used for signing the AS4 User Message. The receiving Access Point SHOULD validate that Subject CN matches `//eb:From/eb:PartyId` and SHOULD reject mismatches with `EBMS:0103` (`PolicyNonCompliance`).
- **§ 2.2.7–2.2.8 PMode.Agreement:** `PMode.Agreement` MUST be a URI defined by the implementing network or community. A sending Access Point MUST NOT use the `PMode.Agreement/@type` attribute.
- **§ 2.2.11 PMode[1].Protocol.Address:** The sending Access Point MUST retrieve the destination URL from the final recipient's SMP service: `Endpoint/AddressURI` for SMP 2.0 or `Endpoint/EndpointURI` for SMP 1.0.
- **§ 2.2.13–2.2.15 BusinessInfo.Service and Action:** `PMode[1].BusinessInfo.Service` MUST be set to the Process Identifier from the SMP response (`Process/ID` in SMP 2.0 or `Process/ProcessIdentifier` in SMP 1.0), or `bdx:noprocess` when not part of a business process, with `@type` set to the Scheme Identifier when applicable. `PMode[1].BusinessInfo.Action` MUST match the SMP Service/Document Identifier.
- **§ 2.2.16 PMode[1].BusinessInfo.MPC:** The default MPC MUST be used.
- **§ 2.2.17 EndpointParticipantIdentifier:** When Corner 3 needs to send a response document to Corner 2, this property MUST contain Corner 2's complete Participant Identifier as registered in the SMP, formatted as `[{identifier scheme}::]{participant ID}` without URL percent-encoding.
- **§ 2.2.19–2.2.21 Signature Algorithm, Hash, and Certificate:** The signing Access Point MUST use `http://www.w3.org/2001/04/xmldsig-more#rsa-sha256` with hash `http://www.w3.org/2001/04/xmlenc#sha256` and MUST include the public X.509 certificate as an `X509v3` binary security token per WSS X.509 Certificate Token Profile 1.1.1.
- **§ 2.2.22–2.2.24 SendReceipt, NonRepudiation, ReplyPattern:** A receiving Access Point MUST respond synchronously with a signed `eb:Receipt` message containing non-repudiation information as a single `ebbpsig:NonRepudiationInformation` element.
- **§ 2.2.25 PMode.ID:** A sending Access Point MUST NOT use `PMode.ID` to reference a predefined P-Mode configuration; an `AgreementRef/@pmode` attribute MUST NOT be present in a conformant AS4 message.
- **§ 2.2.26–2.2.30 Reception Awareness and Duplicate Detection:** A sending Access Point MUST implement reception awareness and follow network retry policies when defined. A receiving Access Point MUST detect duplicate messages within its message retention span and SHOULD eliminate duplicates.
- **§ 2.2.32–2.2.34 Error Handling:** A sending Access Point MUST notify the calling application on permanent delivery failure. A receiving Access Point MUST provide the ebMS Error Message synchronously in the HTTP response. `SenderErrorsTo` MUST NOT be used to configure asynchronous error signal messages.
- **§ 2.2.35 Encryption:** A sending Access Point MUST encrypt messages according to network or community policies when defined; when AS4 encryption is used, it MUST conform to this specification.

## ebMS 3.0 Core

Source: https://docs.oasis-open.org/ebxml-msg/ebms/v3.0/core/os/ebms_core-3.0-spec-os.html

- **§ 2.2.5 The One-Way/Push MEP:** The exchanged `eb:UserMessage` unit MUST NOT relate to any other User Message unit (no `eb:RefToMessageId` element). Over a two-way transport, the response MAY carry an ebMS Signal Message, but MUST NOT carry a User Message referring to the request.
- **§ 2.2.6 The One-Way/Pull MEP & § 3.2 Supporting Message Pulling:** The pulled `eb:UserMessage` unit MUST NOT include `eb:RefToMessageId`. If no message is available in the specified MPC, an ebMS Error signal of severity `warning` and short description `EmptyMessagePartitionChannel` MUST be returned on the response leg.
- **§ 2.2.7 The Two-Way/Sync MEP:** The request User Message MUST NOT include `eb:RefToMessageId`, and the reply User Message MUST refer to the request via `eb:RefToMessageId`.
- **§ 5.2.2 `eb:Messaging/eb:UserMessage` (MessageInfo):** `eb:Timestamp` is REQUIRED and MUST be expressed as UTC (`xsd:dateTime`). `eb:MessageId` is REQUIRED, MUST be globally unique conforming to RFC 2822, and MUST NOT include angle-bracket delimiters (same for `eb:RefToMessageId`).
- **§ 5.2.2 `eb:Messaging/eb:UserMessage` (PartyInfo):** `eb:From` and `eb:To` are REQUIRED and occur once. Each contains one or more `eb:PartyId` elements (identifying the same organization, with unique `@type` values) and one `eb:Role` element. If `eb:PartyId/@type` is omitted, the `eb:PartyId` content MUST be a URI (otherwise report `ValueInconsistent`).
- **§ 5.2.2 `eb:Messaging/eb:UserMessage` (CollaborationInfo):** `eb:Service` and `eb:Action` are REQUIRED. If `eb:Service/@type` is omitted, `eb:Service` MUST be a URI (otherwise report `ValueInconsistent`). `eb:Action` SHALL be unique within its `eb:Service`. Unrecognized `Service` or `Action` values MUST produce `ValueNotRecognized` with severity `error`.
- **§ 5.2.3 `eb:Messaging/eb:SignalMessage`:** `eb:MessageInfo` and the signal child element (`PullRequest`, `Receipt`, or one or more `Error` elements) are REQUIRED. When `eb:Receipt` is present, it SHOULD contain a single `ebbpsig:NonRepudiationInformation` element, and `eb:MessageInfo/eb:RefToMessageId` MUST refer to the receipted message.
- **§ 5.2.4 Message Unit Bundling:** The `eb:Messaging` element MUST NOT contain more than one `eb:UserMessage` element. It MAY contain multiple `eb:SignalMessage` elements, but MUST NOT contain more than one Signal Message Unit of the same type.
- **§ 6.3 ebMS Error Message:** If `eb:SignalMessage/eb:MessageInfo/eb:RefToMessageId` is present, every `eb:Error` element in that signal MUST relate to the identified message; if absent, the `eb:Error` elements MUST NOT relate to a particular ebMS message. `@errorCode` and `@severity` (`warning` or `failure`) are REQUIRED.
- **§ 6.6 Error Reporting & § 6.7.1–6.7.3 Error Tables:** When reporting ebMS processing errors of severity `failure` via a SOAP Fault, the Fault message MUST also include the `eb:SignalMessage/eb:Error` element in the `eb:Messaging` header. Standard ebMS (`@origin="ebms"`), Security (`@origin="security"`), and Reliable Messaging (`@origin="reliability"`) errors MUST be supported/escalated.

## CPPA 3.0

Source: https://docs.oasis-open.org/ebcore/cppa/v3.0/cs01/cppa-v3.0-cs01.html

- **§ 2.2.2 Document Metadata:** In CPPs with Channel elements using X.509 certificates, `ActivationDate` and `ExpirationDate` MUST be consistent with the validity intervals of those certificates.
- **§ 2.2.8 Delegation:** Receivers SHOULD use `DelegationChannel` elements to determine whether third-party senders are authorized to send business data on behalf of another party; senders SHOULD use them to route messages.
- **§ 2.2.9 Channel Features:** Inline channel feature child elements MUST NOT have an `id` attribute; shared feature definitions directly under `CPP` or `CPA` MUST provide an `id` attribute for cross-referencing.
- **§ 2.2.13 Authorization:** If `allowed` or `denied` properties appear at multiple levels (`CPP`, `ServiceSpecification`, `ServiceBinding`, `ActionBinding`), each lower level MUST express a further restriction (subset of `allowed`, superset of `denied`).
- **§ 2.2.14 Signatures:** CPP and CPA documents MAY carry an enveloped XML Signature, which MUST be valid per W3C XML Signature (`XMLDSIG-CORE` / `XMLDSIG-CORE1`).
- **§ 2.3.1 Normative Schema and Schema Documentation:** A valid CPPA3 document MUST validate against the CPPA3 XML schema and observe all additional constraints in the embedded schema documentation; a valid CPP MUST have a `CPP` root element.
- **§ 3.4 Operation (CPA Formation):** Implementations MUST validate both input CPP documents against the CPPA3 schema before unification. Default CPA formation MUST guarantee at most one result output (depth-first backtracking with cut; non-commutative in argument order).
- **§ 3.4.1–3.4.3 Common Formation Patterns:** Boolean simple elements MUST be normalized (`"1"` and `"true"`) before matching. Attributes other than `id`, `propertySetId`, `supportsIPv4`, and `supportsIPv6` MUST match in presence and value across both inputs.
- **§ 3.4.6–3.4.7 AgreementInfo and Party Information:** When two `ProfileIdentifier` elements appear in a CPA, the first MUST come from the `PartyInfo` CPP and the second from the `CounterPartyInfo` CPP. The CPA MUST include all referenced `Certificate` and `TrustAnchorSet` elements and SHOULD NOT include unreferenced ones.
- **§ 3.4.8–3.4.11 Service, Action, and Channel Unification:** Matching `ServiceSpecification` pairs MUST invert `PartyRole` / `CounterPartyRole` and match any `uuid`, `name`, or `version` attributes. Matching `ActionBinding` pairs MUST have opposite `sendOrReceive` (`"send"` vs `"receive"`) and matching `replyTo`. Referenced `transport` definitions and referenced channels MUST be present on both sides and unify into the output CPA.
- **§ 3.4.20 Certificates and Trust Anchors:** When a receiver specifies `SigningTrustAnchorSetRef` and/or `SigningCertificatePolicy` and a sender specifies `SigningCertificateRef`, formation MUST validate that the signing certificate chains to a root in the trust anchor set and satisfies at least one referenced policy.
- **§ 3.4.22 MPC:** When using Pull mode with `ebMS3Channel`, the Receiver Party MUST NOT specify an MPC name during CPA formation (otherwise formation fails), because the Pull server (Sender) determines the MPC name.
- **§ 3.4.26 RestartInterval and JoinInterval:** `RestartInterval` (in `TransportRestart`) and `JoinInterval` (in `Splitting`) MUST NOT be specified in the Sender CPP; if present on the Receiver, they are copied to the CPA.
