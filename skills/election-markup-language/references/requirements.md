# Requirements from the pinned text

These requirements were read directly from the pinned OASIS Election Markup Language (EML) specifications on 2026-12-10. Apply the ones that match the role and declared interface capability matrix. Section numbers match the published OASIS HTML documents.

## EML 7.0

Source: https://docs.oasis-open.org/election/eml/v7.0/cs01/eml-v7.0-cs01.html

### Terminology and Conformance

- **1.1 Terminology.** "The key words 'MUST', 'MUST NOT', 'REQUIRED', 'SHALL', 'SHALL NOT', 'SHOULD', 'SHOULD NOT', 'RECOMMENDED', 'MAY', and 'OPTIONAL' in this document are to be interpreted as described in [RFC2119]."
- **6 Conformance.** "To conform to this specification, a system MUST implement all parts of this specification that are relevant to the interfaces for which conformance is claimed. The required schema set will normally be part of the conformance criteria and should indicate schema version numbers."
- **6 Conformance.** "The data being exchanged SHOULD be validated for accuracy using both the XSD schema and the CAM templates to ensure that it is conformant."
- **6 Conformance.** "We RECOMMEND that the business process flows and associated message exchanges are fully documented."

### Schema Structure, IDs, and Namespaces

- **4.1 Structure.** "All messages use the EML element from the election core as their document element. Elements declared in the individual schema documents are used as descendents of the EML element."
- **4.1 Structure.** "Where they [optional aspects] are prohibited, their use must be changed from an optional to prohibited classification, and where they are mandatory, their use must be changed from an optional to required classification."
- **4.3 IDs.** "Each schema element has an Id attribute that relates to the message numbering scheme. Each message also carries this number." Process-related identifiers (e.g., electoral roll number) are coded as elements; channel/system-generated identifiers are coded as attributes.
- **4.6 Namespaces.** Core and message schemas use `urn:oasis:names:tc:evs:schema:eml` (`eml`). W3C XML Schema uses `http://www.w3c.org/2001/XMLSchema` (`xs`) and XML Schema Instance uses `http://www.w3.org/2001/XMLSchema-instance` (`xsi`). W3C XML Signature uses `http://www.w3.org/2000/09/xmldsig#` (`ds`). Extensible Name Language uses `urn:oasis:names:tc:ciq:xnl:4` (`xNL`) and Extensible Address Language uses `urn:oasis:names:tc:ciq:xal:4` (`xAL`).

### Validation and Additional Constraints

- **4.5 EML Message Validation.** "The recommended approach is to validate incoming messages against the EML schemas (with the application-specific EML externals schema), then further validate against the relevant Schematron schema or OASIS CAM template."
- **4.8 Additional Constraints.** "It is recommended that these additional constraints be expressed using the Schematron language although other validators, e.g. OASIS CAM, can be used. ... Any document that is valid to a localization expressed in Schematron must also be a valid EML document."

### Splitting of Messages

- **4.10 Splitting of Messages.** "When a message is split, each part must be a complete, valid EML document. ... Those parts outside the repeated element that relate to the message as a whole, such as the TransactionId, must have the same values in each part message. ... Each message in the sequence must contain the same TransactionId, and must indicate the repeated element according to the table below. Only the messages shown in the table may be split in this way."
  - `150-geographicdistrict` -> `ElectionDistricts`
  - `330-electionlist` -> `VoterDetails`
  - `340-pollinginformation` -> `Polling`
  - `410-ballots` -> `Ballot`
  - `460-votes` -> `CastVote`
  - `470-vtokenlog` -> `VTokens`
  - `480-auditlog` -> `LoggedSeal`
  - `505-ballotdelivery` -> `LocalityBoundaries`
- **4.10 Splitting of Messages.** A splittable message sent in one piece may still include splitting elements with `SequenceNumber="1"` and `NumberInSequence="1"`.

### Error Messages and Universal Additional Rules

- **4.11 Error Messages.** EML `130` reports errors using five series (`<series>-<3-digit-code>`, where message-specific errors replace the last three digits of the series with the message number): `1000` (XML well-formedness or Schema validation error), `2000` (Seal error), `3000` (EML rule error), `4000` (Localization rule error), `5000` (System specific error).
- **4.12.1 XML Well-Formedness or Schema Validation Error.** `1000-001` Message is not well-formed; `1000-002` Message is not valid.
- **4.12.2 Seal Errors.** `2000-001` The Seal does not match the data.
- **4.12.3 EML Additional Rules (apply regardless of localization).**
  - `3000-001`: If there are processing units in `AuditInformation`, one must have the role of `sender`.
  - `3000-002`: If there are processing units in `AuditInformation`, one must have the role of `receiver`.
  - `3000-003`: This message must not contain the elements used for splitting (applies to all non-splittable messages).
  - `3000-004`: The value of the `Id` attribute of the `EML` element is incorrect.
  - `3000-005`: The message type must match the `Id` attribute of the `EML` element.
  - `3000-006`: All messages that are split must include the correct sequenced element name (applies to `150`, `330`, `340`, `410`, `460`, `470`, `480`, `505`).

### Message-Specific Additional Rules (§ 5.4)

- **Election Event (110), `3110-001`.** Allowed channels must not be declared at both the election event level and the contest level.
- **Response (130), `3130-001`.** If the message is not accepted, there must be an `Errors` element.
- **Response to Nomination (220), `3220-001`.** If the nomination has not been accepted, a reason for rejection is required in the `Remark` element.
- **Voter Registration (310), `3310-001`.** The `Proxy` must not have a `VToken` or `VTokenQualified`.
- **Election List (330), `3330-002`.** The polling district can only be included for either the voter or the election.
- **Election List (330), `3330-003`.** The polling place can only be included for either the voter or the election.
- **Options Nomination Response (620), `3620-001`.** If the nomination has not been accepted, a reason for rejection is required in the `Remark` element.

## EML 6.0 (legacy)

Source: https://docs.oasis-open.org/election/eml/v6.0/cs01/EML-Specification-v6.0-cs01.html

- **1.2 Terminology.** "The key words 'MUST', 'MUST NOT', 'REQUIRED', 'SHALL', 'SHALL NOT', 'SHOULD', 'SHOULD NOT', 'RECOMMENDED', 'MAY', and 'OPTIONAL' in this document are to be interpreted as described in [RFC2119]."
- **4.4 Displaying Messages.** Uses `SchemaVersion="6.0"` on `<EML>`.
- **4.6 Namespaces.** Uses `urn:oasis:names:tc:evs:schema:eml` (`eml`) for EML schemas and xNAL v3.0 namespaces `urn:oasis:tc:ciq:xsdschema:xNL:3.0` (`xNL`) and `urn:oasis:tc:ciq:xsdschema:xAL:3.0` (`xAL`).
- **4.10 / 4.12.3 Splitting.** Same splitting and `3000-001`..`3000-006` rules as EML 7.0, except `EML 505 - ballot delivery` does not exist in EML 6.0.
- **6. Conformance.** "To conform to this specification, a system must implement all parts of this specification that are relevant to the interfaces for which conformance is claimed. The required schema set will normally be part of the conformance criteria and should indicate schema version numbers."
