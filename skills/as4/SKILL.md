---
name: as4
description: >-
  AS4 & ebMS 3.0: exchange B2B messages over SOAP and MIME. Covers AS4 Profile 1.0, AS4 Four-Corner Profile 1.0, ebMS 3.0 Core, and CPPA 3.0. Use when implementing or configuring AS4 Access Points, ebMS 3.0 Message Service Handlers (MSH), Processing Modes (P-Modes), or CPPA 3.0 profiles and agreements. Triggers: AS4, ebMS 3.0, ebXML Messaging, Four-Corner, BDX-AS4, P-Mode, CPPA 3.0.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# AS4, ebMS 3.0, and CPPA 3.0

The OASIS AS4 messaging stack profiles ebXML Messaging Services 3.0 (ebMS 3.0) over SOAP 1.2 and MIME for secure, reliable business document exchange, adds a Four-Corner Network interoperability profile (BDX-AS4) with SMP discovery, and pairs with Collaboration Protocol Profile and Agreement 3.0 (CPPA 3.0) for machine-readable partner configuration. With this skill the agent designs, implements, configures, or validates AS4 Access Points, ebMS 3.0 Message Service Handlers (MSHs), P-Modes, and CPPA 3.0 documents.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: Sending MSH / Access Point (Corner 2), Receiving MSH / Access Point (Corner 3), Pull Initiator/Responder, or CPPA 3.0 CPP/CPA producer or unifier.
- Target version: AS4 Profile 1.0 (default), AS4 Four-Corner Profile 1.0 (for four-corner networks), ebMS 3.0 Core (underlying messaging layer), and CPPA 3.0 (partner profiles and CPA formation). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revisions in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS TC indexes for a newer revision or version line, and update the pins.

## Invariants

1. **Message unit bundling limits** (ebMS 3.0 Core § 5.2.4). The `eb:Messaging` element MUST NOT contain more than one `eb:UserMessage` element, and MUST NOT contain more than one `eb:SignalMessage` unit of the same type.
2. **UTC timestamps and bare MessageId values** (ebMS 3.0 Core § 5.2.2). `eb:MessageInfo/eb:Timestamp` MUST be expressed as UTC `xsd:dateTime`, and `eb:MessageId` / `eb:RefToMessageId` values MUST conform to RFC 2822 without angle-bracket delimiters.
3. **Detached X.509 signatures covering header and payloads** (AS4 Profile 1.0 § 5.1.3, § 5.1.4, § 5.1.5). Implementations are REQUIRED to use WS-Security X.509 Certificate Token Profile and Detached XML Signatures (Enveloped Signatures are prohibited), signing the entire `eb:Messaging` header block, the SOAP Body, and all MIME payload parts with the `Attachment-Content-Only` transform.
4. **Encrypt payloads, never the `eb:Messaging` header** (AS4 Profile 1.0 § 5.1.6, § 5.1.7). When encrypting an AS4 user message, implementations MUST encrypt all payload parts (SOAP Body and/or MIME body parts) and SHALL NOT encrypt the `eb:Messaging` header; use TLS for header confidentiality.
5. **Gzip compression signaling** (AS4 Profile 1.0 § 3.1). Compressed attachments MUST carry `eb:Property[@name="CompressionType"]` on the corresponding `eb:PartInfo` and use MIME content type `application/gzip`.
6. **Reception awareness retries preserve `MessageId` and digests** (AS4 Profile 1.0 § 3.2). Resent user messages MUST keep the original `eb:MessageId`, and when non-repudiation of receipt is required, payload digest values MUST remain identical across retries.
7. **Four-Corner synchronous signed receipts and errors** (AS4 Four-Corner Profile 1.0 § 2.2.22, § 2.2.23, § 2.2.24, § 2.2.33). Receiving Access Points MUST respond synchronously with a signed `eb:Receipt` containing a single `ebbpsig:NonRepudiationInformation` element, and MUST return ebMS Error messages synchronously in the HTTP response.
8. **Four-Corner SMP discovery and no `AgreementRef/@pmode`** (AS4 Four-Corner Profile 1.0 § 2.2.11, § 2.2.25). Sending Access Points MUST retrieve `PMode[1].Protocol.Address` from the recipient's SMP service, and MUST NOT include `AgreementRef/@pmode` or `PMode.Agreement/@type` (§ 2.2.8).
9. **CPPA 3.0 schema validity and deterministic CPA formation** (CPPA 3.0 § 2.3.1, § 3.4). Valid CPPA 3.0 documents MUST conform to the CPPA3 XSD and embedded schema constraints; CPA formation MUST validate both input CPPs first and guarantee at most one output CPA.

## Workflow

1. **Pick the target specifications.** Select the applicable OASIS lines (AS4 Profile 1.0, AS4 Four-Corner Profile 1.0, ebMS 3.0 Core, CPPA 3.0) and conformance profile (`ebHandler`, `Light Client`, `Minimal Client`, or Four-Corner Access Point).
   -> [`references/versions.md`](references/versions.md)
   ✓ Target specifications, conformance profile, and role are recorded.
2. **Apply the pinned requirements.** Walk the normative requirements in [`references/requirements.md`](references/requirements.md) for each applicable specification and implement or verify every rule that applies to the role.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable requirement is implemented or explicitly marked out of scope for the role, with its section citation.
3. **Validate packaging, P-Modes, security, and error handling.** Confirm SOAP 1.2 + MIME framing, P-Mode parameter values, WS-Security signing/encryption transforms, synchronous/asynchronous receipt and error flows, and (when used) CPPA 3.0 schema and unification rules.
   ✓ Message headers, signatures, receipts, errors, and P-Mode or CPPA artifacts match the cited sections.

## Verify before done

- [ ] The artifact cites the pinned OASIS revisions from [Sources](#sources).
- [ ] Every applicable normative requirement in [`references/requirements.md`](references/requirements.md) holds.
- [ ] Detached XML signatures cover `eb:Messaging`, SOAP Body, and all MIME payload parts with `Attachment-Content-Only`; `eb:Messaging` is never encrypted.
- [ ] For Four-Corner networks, `AgreementRef/@pmode` is absent, receipts carry `ebbpsig:NonRepudiationInformation` synchronously, and errors are returned synchronously.

## Reference index

- **`references/versions.md`**: every tracked OASIS version line, status, revision, and how the four specifications relate. Load for step 1.
- **`references/requirements.md`**: normative requirements with section numbers extracted from all four pinned OASIS specifications. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [AS4 Profile of ebMS 3.0 Version 1.0](https://docs.oasis-open.org/ebxml-msg/ebms/v3.0/profiles/AS4-profile/v1.0/os/AS4-profile-v1.0-os.html): OASIS Standard, OASIS Standard, 2013-01-23, checked 2026-12-10.
- [AS4 Interoperability Profile for Four-Corner Networks Version 1.0](https://docs.oasis-open.org/bdxr/bdx-as4/v1.0/cs01/bdx-as4-v1.0-cs01.html): Committee Specification 01, Committee Specification 01, 2021-11-12, checked 2026-12-10.
- [OASIS ebXML Messaging Services Version 3.0: Part 1, Core Features](https://docs.oasis-open.org/ebxml-msg/ebms/v3.0/core/os/ebms_core-3.0-spec-os.html): OASIS Standard, OASIS Standard, 2007-10-01, checked 2026-12-10.
- [Collaboration Protocol Profile and Agreement Version 3.0](https://docs.oasis-open.org/ebcore/cppa/v3.0/cs01/cppa-v3.0-cs01.html): Committee Specification 01, Committee Specification 01, 2020-09-24, checked 2026-12-10.
