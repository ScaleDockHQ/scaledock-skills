# Requirements from the pinned OASIS EDXL specifications

These normative requirements were extracted from the four pinned OASIS Committee Specification 02 texts checked on 2026-12-10. Apply every requirement that matches the target EDXL family and role.

## EDXL-DE 2.0

Source: https://docs.oasis-open.org/emergency/edxl-de/v2.0/cs02/edxl-de-v2.0-cs02.html

- **§ 1.5 Terminology.** `REQUIRED` means that empty elements or `NULL` values are NOT allowed; `CONDITIONAL` means potentially `REQUIRED` or `OPTIONAL` depending on surrounding context.
- **§ 3.2.1 `<EDXLDistribution>` and `<distributionID>`.** `<EDXLDistribution>` MUST be used once and only once as the top-level container when an EDXL envelope is desired. `<distributionID>` is unique for the sender, MUST be a properly formed (escaped if necessary) XML string, and its string length MUST be less than 1024 characters.
- **§ 3.2.1 `<senderID>`.** Uniquely identifies human parties, systems, services, or devices in the form `actor@domain-name` and MUST be a properly formed XML string.
- **§ 3.2.1 `<distributionStatus>`.** Value MUST be one of `Actual`, `Exercise`, `System`, `Test`, `Unknown`, or `NoAppropriateDefault`.
- **§ 3.2.1 `<combinedConfidentiality>`.** MUST be present if a `<confidentiality>` element is present in any `<contentObject>` element. Its value MUST be `Unclassified` or `Classified` (generally the most restrictive of the contained `<confidentiality>` values, or more restrictive).
- **§ 3.2.1 `<language>`.** Valid language values follow RFC 3066 and MUST be a properly formed XML string.
- **§ 1.3.4, § 3.2.3 `<contentObject>`.** Each `<contentObject>` MUST contain exactly one of `<contentXML>` or `<otherContent>`. Multiple `<contentID>` instances MAY occur within `<contentDescriptor>`, each a properly formed XML string with length less than 1024 characters. Element names inside `<other>` MUST NOT duplicate other element names in `<contentObject>`.
- **§ 3.2.4 `<otherContent>`.** CONDITIONAL — MUST be used once if `<contentXML>` is not used. MUST contain `<contentData>`, `<uri>`, or both; if both are present, `<uri>` MUST reference a location containing the same data as `<contentData>`. MIME `<mimeType>` follows RFC 2046 with length less than 1024 characters. `<digest>` MUST be a hexadecimal SHA-1 hash followed by Base64 encoding carried in a non-CDATA element.
- **§ 3.2.5 `<contentXML>`.** CONDITIONAL — MUST be used once and only once if `<otherContent>` is not used. All content within `<contentXML>` MUST be explicitly namespaced as defined in the enclosing `<contentObject>` tag.
- **§ 4 Conformance.** An XML 1.0 element is a conforming EDXL-DE-v2.0 Message if and only if: (a) it meets the general requirements in Section 3; (b) its namespace name is `urn:oasis:names:tc:emergency:EDXL:DE:2.0` and it is valid according to `EDXL-DE-v2.0.xsd`; and (c) its content and descendants meet all mandatory requirements in the corresponding subsections of Section 3.

## EDXL-SitRep 1.0

Source: https://docs.oasis-open.org/emergency/edxl-sitrep/v1.0/cs02/edxl-sitrep-v1.0-cs02.html

- **§ 1.4 Terminology.** Elements MUST be classified as `Required`, `Optional`, or `Conditional`; `Conditional` means an element MUST be used according to specified rules within a particular report message type.
- **§ 3.2.1.2 Identifying Message Sender.** The EDXL-DE `<senderID>` (or an element with identical definition and properties in another routing mechanism) MUST be present when distributing an EDXL-SitRep message; `<senderRole>` MAY be present.
- **§ 3.2.1.3 DateTime Message Sent.** Alphabetic time zone designators such as `Z` MUST NOT be used. The time zone for UTC MUST be represented as `-00:00` or `+00:00`.
- **§ 3.2.1.5 Multiple Report Types.** Multiple SitRep reports or report types in a single message are carried as multiple `<contentObject>` elements in EDXL-DE; each `<contentObject>` MUST be well-formed XML or non-XML content.
- **§ 3.4 Situation Report Root and Report Types.** A SitRep message MUST be carried as the payload of EDXL-DE or another distribution mechanism satisfying DE required parameters (`Report`, `Update`, `Cancel`, `Request`, `Response`, `Ack`, `Error`).
- **§ 3.4.1, § 4.2.2 `<forTimePeriod>`.** `<forTimePeriod>` is REQUIRED and both child elements `<fromDateTime>` and `<toDateTime>` are REQUIRED. `<forTimePeriod>` MUST include at least one operational period (and MAY include more) and SHOULD cover all time since the last report of this type was submitted.
- **§ 4, § 4.2, § 4.2.1 Data Dictionary and `IReport`.** Where no cardinality is specified, an element MUST be used once and only once. The root element MUST appear once and only once. `IReport` MUST NOT be used directly in any EDXL-SitRep message; implementations instantiate one of the five concrete report types (`FieldObservation`, `SituationInformation`, `ResponseResourcesTotals`, `CasualtyAndIllnessSummary`, `ManagementReportingSummary`).
- **§ 4.4.2 `IncidentInformationType`.** `SituationInformation` MUST carry one or multiple incident names, including previous names if the incident name changed and alternate names assigned by other jurisdictions, organizations, or agencies.
- **§ 4.5 `ResponseResourcesTotals`.** For each resource `TypeCategoryKind`, a `Count` MUST be present.
- **§ 4.6, § 4.6.1 `CasualtyAndIllnessSummary`.** Fatality information or responder status information MUST be actual, and never estimated. Although the report type is optional as a whole, if any element from the `CasualtyAndIllnessSummary` group is completed, a full report MUST be created and transmitted with roll-up summary numbers by period.
- **§ 5.1, § 5.3.1, § 5.4 Conformance.** An XML 1.0 element is a conforming EDXL-SitRep Message if and only if it meets Section 3.3 general requirements, uses namespace `urn:oasis:names:tc:emergency:EDXL:SitRep:1.0:msg` with one of the five concrete report local names, validates against `EDXL-SitRep.xsd`, and satisfies all Element Reference Model, Message Rules, and normative Section 4 Data Dictionary constraints. A conforming Producer produces conforming messages wherever an EDXL-SitRep message is expected; a conforming Consumer MUST be capable of ingesting every conforming message.

## EDXL-HAVE 2.0

Source: https://docs.oasis-open.org/emergency/edxl-have/v2.0/cs02/edxl-have-v2.0-cs02.html

- **§ 3 Normative Schema Precedence.** Section 3 is normative unless otherwise stated. If any differences exist between any XML schema and its associated model, diagram, table, or prose text, the XML schema SHALL always take precedence.
- **§ 4.1.1 `<have>` (`defaultLanguage`).** `defaultLanguage` MUST comply with RFC 3066; free text within the document is assumed to be in this language unless overridden.
- **§ 4.1.2 `FacilityType`.** Each facility MUST carry a facility identifier that is unique from the sender's perspective (and SHOULD be globally unique). Location MUST include a `<wgs84Location>` element whose SRS attribute MUST be `http://www.opengis.net/def/crs/EPSG/0/4326`; it MAY also include one or more `<geoLocationExtended>` elements.
- **§ 4.1.3 `BedCapacityType`.** Vacant/available bed counts represent licensed, physically available, staffed beds that can immediately support patients under normal circumstances; negative values indicate the service is operating beyond normal capacity.
- **§ 4.1.4–4.1.6 Enumerated Status Values.** `StabilityType` MUST be one of `stable`, `improving`, or `deteriorating`. `OffLoadKind` MUST be one of `land`, `air`, or `other`. `OffloadStateKind` MUST be one of `normal` or `delayed`.
- **§ 5.1–5.3 Conformance.** Conformance targets are `EDXL-HAVE Message` and `EDXL-HAVE Message Producer` (no consumer conformance target is defined). An XML 1.0 element is a conforming EDXL-HAVE-v2.0 Message if and only if: (a) it meets the general requirements in Section 4; (b) its namespace name is `urn:oasis:names:tc:emergency:edxl:have:2.0` and it is valid against the normative EDXL-HAVE-v2.0 XML Schema; and (c) its content and descendants meet all mandatory requirements in Section 4. Only complete, schematically valid messages may be called an "EDXL-HAVE 2.0 Message".

## EDXL-TEP 1.1

Source: https://docs.oasis-open.org/emergency/edxl-tep/v1.1/cs02/edxl-tep-v1.1-cs02.html

- **§ 1.4 Terminology.** `REQUIRED` means empty elements or `NULL` values are NOT allowed. Inclusive interval notation `[lb..ub]` complements keywords (`[1..1]` means REQUIRED exactly once; `[0..*]` means OPTIONAL any number of times).
- **§ 3, § 4 Normative Schema Precedence and Default Cardinality.** Where discrepancies exist between the XML schema and the data dictionary, Element Reference Model, diagrams, or prose, the normative XML schema MUST/SHALL take precedence. Where no cardinality is specified in Section 4, the element MUST be used once and only once.
- **§ 3.2.2, § 3.2.3.4 Value Lists and Extensions.** Existing vetted value lists SHOULD be referenced for defaults. When redefining an enumerated list (partially or completely), the EDXL Extension mechanism MUST be used to signal interoperability risk.
- **§ 3.4.1.2 Identifying Message Sender.** The EDXL-DE 2.0 `<SenderID>` (or an identical element in another routing mechanism) MUST be present when distributing an EDXL-TEP message; `<SenderRole>` MAY be present.
- **§ 3.4.1.3 DateTime Message Sent.** Alphabetic time zone designators such as `Z` MUST NOT be used. The time zone for UTC MUST be represented as `-00:00` or `+00:00`.
- **§ 3.4.1.4–3.4.1.5 Multiple Messages and Signatures.** Each `<ContentObject>` in an enclosing EDXL-DE 2.0 message MUST be well-formed `<ContentXML>` or `<OtherContent>`. If an optional digital signature is included to authenticate a TEP message, it MUST be provided as a graphic image carried by the EDXL-DE message header as a separate content object.
- **§ 4.6 `Transport`.** CONDITIONAL: if `providerKind` is `EMS`, then `unitNumber` is REQUIRED.
- **§ 5 Conformance.** An XML 1.0 instance beginning with `<TEPMessage>` as its root element is a conforming EDXL-TEP-v1.1 Message if and only if: (a) it meets the general requirements in Section 4; (b) its namespace name is `urn:oasis:names:tc:emergency:edxl:tep:1.1` and it is valid according to `edxl-tep-v1.1.xsd`; and (c) its content and descendants meet all mandatory constraints in the corresponding subsections of Section 4. Only complete, schematically valid messages may be called a "TEP Message".
