# Requirements from the pinned OASIS texts

Normative requirements (MUST, MUST NOT, SHALL, SHALL NOT, REQUIRED) extracted from the six pinned OASIS specification texts on 2026-12-10. Apply the sections matching your target family and role.

## Energy Interoperation 1.0

Source: https://docs.oasis-open.org/energyinterop/ei/v1.0/os/energyinterop-v1.0-os.html (OASIS Standard, 11 June 2014)

- **§ 1.5 Namespace.** Implementations MUST use the declared XML namespace URIs (`http://docs.oasis-open.org/ns/energyinterop/201110`, `/enroll`, `/payloads`, `/wsdl`).
- **§ 4.3.2.2 Observational Data expressed as Streams.** When the boundaries of Intervals in a Stream are expressed with Date and Time, all Intervals in that Sequence SHALL be expressed with a Date and Time and the selected boundary SHALL be the same (all Begin Date and Time OR all End Date and Time; for observations, use End Date and Time).
- **§ 5.2.2 Application Specific Extensions.** Application Specific Extensions MUST NOT redefine the semantics of Energy Interoperation: prices SHALL be communicated as defined in EMIX Price Base, schedules SHALL be communicated using WS-Calendar semantics, and products/measured items SHALL be expressed using EMIX Item Base. Parties exchanging Application Specific Extensions SHALL extend Signal Types and Report Types to indicate their specific Payloads.
- **§ 5.3.3.1 Details of the Signal.** Before exchanging application-specific payloads in signals, parties MUST extend Application Specific Signal Base and agree on the Signal Type; the Signal Type MUST conform to the EI Extension pattern (Appendix C).
- **§ 5.4.1.2 The Report Types.** Parties extending the enumerated Report Type string MUST define the report payload requirements.
- **§ 8 & § 8.2 Enroll Service.** All implementations SHALL support Resources. Standard entity type values are listed in Table 8-1; other values MAY be used but MUST be prefixed by `x-` (Appendix C).
- **§ 9.2 Special Semantics of the Event Request Operations.** Any replacement or update SHALL convey the current Modification Number (the Modification Number returned in Replies is for assessment only).
- **§ 9.2.1 Event Ordering.** If Priority remains indeterminate within a set of Intervals after rules 1-4, a Reply containing Events with indeterminate order MUST maintain that order in response to successive Requests while they remain indeterminate.
- **§ 11.1 & § 11.3 Availability and EiOpt Service.** An `EiOpt` used in a message MUST have a bounded interval (the Opt Interval) in the Opt `Vavailability`. Exactly one `Vavailability` MUST be provided in `EiCreateOptIn` and `EiCreateOptOut`. Opt schedules SHALL override any Availability in place while an Opt is in effect.
- **§ 15.1.1 General Conformance Requirements.** The implementation's conformance statement MUST specify the version of Energy Interoperation claimed and MUST describe any extensions to information structures, services, service operations, or payloads.
- **§ 15.1.2–§ 15.1.6 Conformance Clauses.** Full Conformance (§ 15.1.2) and Conformance (§ 15.1.3) require conformance to the specification, XML schemas, and WSDL files; restricted operations SHALL be documented. Alternate Interoperation (§ 15.1.4, § 15.1.5) permits networking technologies other than Web services, which MUST be described in the conformance statement along with any extensions or departures. Named Profile conformance (§ 15.1.6) requires claiming base conformance excepting only profile-specified deviations.

## Energy Interoperation CTS 1.0

Source: https://docs.oasis-open.org/energyinterop/ei-cts/v1.0/cs01/ei-cts-v1.0-cs01.html (Committee Specification 01, 2 September 2025)

- **§ 2.2 Trading semantics from FIX Protocol.** A Party MAY not understand Negotiation or MAY skip subscribing to Tickers, but any Party MUST be able to Trade.
- **§ 2.4 Time in CTS.** An implementation MAY use native types for CTS `InstantType` and `DurationType` (used in `IntervalType`), and if so MUST describe the details in its § 14 Conformance statement.
- **§ 3.2 CTS Streams: Expressing Time Series.** At least one of `Stream Interval Price Value` and `Stream Interval Quantity Value` MUST be present.
- **§ 5.3.1 Interval Tenders and Stream Tenders.** Market Segments that support Stream Tenders SHALL also support Stream Quotes (if they support Quotes) and Stream Transactions.
- **§ 7.2 Information Model for the Position Facet.** If an Actor has positions in more than one Product with different durations (e.g., one-hour and one-minute Products), the returned Position SHALL use the shorter Duration to denote the total amount.
- **§ 9 The Negotiation Facet.** A message accepting a Quote contains a matching Transaction and MUST reference the accepted Quote.
- **§ 11.5 Information Model for Ticker Payloads.** The `Side` in Ticker Payload Base MUST match `Side` in any referenced object (`QuoteTickerType`, `RfqTickerType`, `TenderTickerType`, `TransactionTickerType` `TenderBase.Side`).
- **§ 13.1, § 13.2.2, § 13.3 Market Mechanisms.** Each Market enabling delivery reconciliation MUST have ONE `CTS_SPOT` Segment (at most one per Market), which MUST have a Quote Ticker if imputed transactions are generated. Each Market enabling price distribution MUST have ONE `CTS_PRICE_DISTRIBUTION` Segment (at most one per Market) with a Quote Ticker, and Quotes sent via that Quote Ticker MUST be non-tradeable.
- **§ 14.2 Claiming Conformance to Common Transactive Services.** A conformance statement MUST:
  1. List all Facets supported in full or in part, which MUST include the Tender and Transaction Facets plus § 2.4 and § 2.5.
  2. State whether Stream Tenders and Quotes are supported and any limitations.
  3. Describe all payload extensions.
  4. Describe the serialization Binding(s) used (including for extensions), since CS01 defines no standardized wire bindings.
  5. Describe how each payload definition conforms to the UML and/or profiled definitions.
  6. Indicate multiplicity for message payload attributes where the spec allows flexibility.
  7. Describe any extension facets defined.
  8. Describe Subscription Facet (§ 10) support and list all supported Tickers (§ 11).
  9. Describe how Session, Instrument, Market, Segment, and Instrument Data and subscriptions (§ 12, § 13) are produced and delivered.
  10. Describe which Market Mechanisms (§ 13.1, Appendix B) are presented.
  11. Describe how `DurationType`, `InstantType`, and `IntervalType` are implemented.
  12. State whether warrants are supported.

## EMIX 1.0

Source: https://docs.oasis-open.org/emix/emix/v1.0/cs02/emix-v1.0-cs02.html (Committee Specification 02, 11 January 2012)

- **§ 7.1 Overview of Standard Terms.** If a power product description type is present as the only Product Description in a market context and Product Quantity is included where disallowed, Product Quantity SHALL be ignored.
- **§ 12.3 Conformance Rules for TeMIX.** For a given Market Context, all Product Elements MUST be defined in Standard Terms except the TeMIX-permitted per-interval elements; all TeMIX Product Elements MUST be understood; all elements not in TeMIX Product Elements MUST be ignored; TeMIX Intervals are transacted separately and MUST NOT have Links to other Intervals; TeMIX MUST conform to all EMIX Conformance Requirements.
- **§ 13.6.1 Power Ramp Segments.** For a Generation Resource, Staging Ramps are processed in order of increasing End Power (`End Power > Begin Power` per ramp) and Recovery Ramps in decreasing End Power (`End Power < Begin Power`). For a Load Resource, Staging Ramps are processed in order of decreasing End Power (`End Power < Begin Power`) and Recovery Ramps in increasing End Power (`End Power > Begin Power`).
- **§ 14 Ancillary Services Products.** All definitions and performance requirements for ancillary services SHALL be expressed through Terms.
- **§ 16.1 Power Quality Warrant.** Power Quality Indicators MUST be recorded per the requirements and definitions in the Measurement Protocol (Table 16-3).
- **§ 17 Conformance and Rules for EMIX and Referencing Specifications.** Specifications referencing EMIX SHALL define conformance rules by transaction type and market context. Applications MUST apply WS-Calendar Inheritance and then EMIX Inheritance to Compose the exchange for each Interval before evaluating conformance and completeness.
- **§ 17.1 & § 17.1.1 Inheritance in EMIX Base.** EMIX Base SHALL follow WS-Calendar Conformance rules. Override Rule (I3): if and only if there is no value for an attribute of a Gluon or Interval, it SHALL inherit the value from its nearest Ancestor per the Proximity Rule. Specific attributes listed in § 17.1.2 MUST NOT be inherited.
- **§ 17.2 Time Zone Specification.** The time zone MUST be explicitly expressed in any conforming EMIX Artifact, either via ISO 8601 `utc-time` (zulu time) or a WS-Calendar `TZID` in the Lineage (as extended by Standard Terms). If neither is included, the Artifact is non-conforming and attempted use MUST result in an error condition.
- **§ 17.3 & § 17.4 Standard Terms and Optimizing Inheritance.** Inheritance MUST follow § 17.1.1 (I1, I2, I3), continuing from the nearest Gluon in the Lineage to the associated Standard Terms. If the Designated Interval in a Series has a Price and Quantity, all Intervals in the Sequence MUST have a Price and Quantity and there is neither Price nor Quantity in the Product.

## WS-Calendar 1.0

Source: https://docs.oasis-open.org/ws-calendar/ws-calendar-spec/v1.0/cs01/ws-calendar-spec-v1.0-cs01.html (Committee Specification 01, 30 July 2011)

- **§ 1.5 Namespace.** Implementations MUST use the declared XML namespace URI (`http://docs.oasis-open.org/ns/ws-calendar/timestamp/201103`).
- **§ 3.1.2 Intervals.** Implementers SHALL refer to RFC 5545 and xCal for normative element descriptions, except Duration which is defined as in ISO 8601.
- **§ 3.1.5 State Changes.** Specifications claiming conformance to WS-Calendar SHALL state how they communicate state changes.
- **§ 3.2.2 Tolerance.** `Duration Long Tolerance` and `Duration Short Tolerance` SHALL NOT be used when Start and End Tolerances are both specified.
- **§ 4.2.1 & § 4.2.2 Inheritance.** Override Rule (I3): if and only if there is no value for an attribute of a Gluon or Interval, it SHALL inherit from its nearest Ancestor per the Proximity Rule. Specific attributes listed in § 4.2.2 MUST or MUST NOT be inherited as specified.
- **§ 4.2.3 General Conformance Issues.** If the distinction between Unanchored and Anchored Intervals is critical for a set of interactions, the referencing specification SHALL indicate the proper form for each exchange.
- **§ 4.2.5.1 Intervals.** WS-Calendar Intervals SHALL have a Duration, and SHALL have a `Duration` AND either a `dtStart` OR a `dtEnd`. If a non-compliant Interval is received with both `dtStart` and `dtEnd`, `dtEnd` SHALL be ignored.
- **§ 4.2.5.2 Other Elements.** A Tolerance Property component SHALL NOT include Start, Stop, and Duration elements simultaneously (at most two of the three). In Partitions, the Description, Summary, and Priority of each Interval SHALL be excluded.
- **§ 4.2.6 Conformance of Bound Intervals and Sequences.** Bound Intervals SHALL have values assigned for `dtStart` and `duration` (explicitly or through inheritance) and SHALL have no value assigned for `dtEnd`.
- **§ 4.3 Referencing Specifications.** Referencing specifications SHALL specify inheritance rules that SHALL NOT violate or override the Proximity, Direction, or Override Rules, SHALL designate covariant elements, and SHALL define the business meaning of zero-duration Intervals.

## WS-Calendar PIM 1.0

Source: https://docs.oasis-open.org/ws-calendar/ws-calendar-pim/v1.0/cs02/ws-calendar-pim-v1.0-cs02.html (Committee Specification 02, 21 August 2015)

- **§ 3.1 Time Intervals and Collections.** A conforming specification MUST describe where and why its Artifact inheritance rules differ from the PIM.
- **§ 4.2.1–§ 4.2.3 Time, Duration, and Tolerance.** Conformed strings SHALL follow RFC 5545 and ISO 8601, with optional `+`/`-` sign for `DurationValueType`. Conforming PSMs MUST describe `DateType`/`TimeType` semantics (including Time Zones), MUST document any differences in `DurationType` expression with a bidirectional mapping to PIM types, and MUST document consistency requirements, limitations, and profiled sets of tolerances. `ToleranceType` attributes SHALL be non-negative (any minus sign SHALL be ignored).
- **§ 4.3.2, § 4.4.2, § 4.5.2 PSM Disclosures.** Conforming PSMs SHALL document Interval description restrictions, any changes to `AttachType` or payload attachment cardinality, and any recurrence inheritance rules.
- **§ 4.6 & § 4.6.2 Relationships and Gaps.** A gap SHALL be treated as a signed `DurationType`; absence of a sign SHALL specify a positive value; absence of a gap attribute SHALL specify zero duration. The PIM SHALL permit only `CHILD` as `RelationshipType` (any PSM allowing other values SHALL document their syntax and semantics). PSMs SHALL document how links are defined/managed and how reference uniqueness is guaranteed.
- **§ 5.1 & § 6.1 Inheritance and Conformance.** Override Rule (I3) applies as in WS-Calendar 1.0. Specifications claiming conformance to the PIM SHALL specify inheritance rules that SHALL NOT modify the Proximity, Direction, or Override Rules, and SHALL designate covarying attributes and defaults.
- **§ 6.4 Conformance of Bound Intervals and Sequences.** Bound Intervals SHALL have values assigned for `dtStart` and `duration` (explicitly or through inheritance) and SHALL have no value assigned for `dtEnd`.

## Schedule Signals and Streams 1.0

Source: https://docs.oasis-open.org/ws-calendar/streams/v1.0/cs01/streams-v1.0-cs01.html (Committee Specification 01, 18 September 2016)

- **§ 3.1 New Semantic Elements in Streams.** `Payload Base` is the abstract Artifact in each Interval; a conforming specification MUST specify both the Payload and inheritance rules for the Payload.
- **§ 3.2 Intervals and Unique Identifiers.** Stream UIDs MUST be unique within the Stream (sortable to order Intervals). Specifications claiming conformance with Streams MUST specify the concatenation mechanism for deriving an addressable WS-Calendar UID by appending the Stream Interval UID to the Stream UID.
- **§ 3.3 Streams: a Restricted Profile for Sequences and Intervals.** If the Designated Interval in a Sequence within a Stream omits a Temporal Relationship, then all Intervals in the Sequence MUST NOT include a Temporal Relation; Intervals are sorted by increasing sequence number (UID) and treated as having an implied `FinishToStart` relation with zero-duration Gap.
- **§ 3.4 & § 4.5 Observational Data expressed as Streams.** When Intervals in a Stream are expressed with Date and Time, all Intervals in that Sequence SHALL be expressed with Date and Time using the same boundary (Begin Date and Time OR End Date and Time; typically End Date and Time for observations).
- **§ 4.2 & § 4.3 Conformance to WS-Calendar PIM and Inheritance.** Conforming applications and specifications SHALL implement WS-Calendar PIM § 5 inheritance and semantic rules (treating Stream Base as a Gluon), SHALL conform to PIM § 6.1, § 6.3, and § 6.4, MUST document all extensions in their conformance statement, SHALL process a Stream as a Gluon in standard Calendar communications, and MUST explicitly define Gluon equivalents and payload inheritance rules.
- **§ 4.4 & § 4.6 Durations, Designated Interval, and Payload Optimization.** Conforming specifications SHALL describe Stream Interval UID construction/concatenation and how to determine the Designated Interval (default: first in time and sequence number). If the Designated Interval in a Series contains only the Payload element, all Intervals in the Sequence MUST include only a payload element.
