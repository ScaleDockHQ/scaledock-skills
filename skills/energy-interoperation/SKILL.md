---
name: energy-interoperation
description: >-
  OASIS Energy Interoperation 1.0 & CTS 1.0: demand response, transactive energy, EMIX market payloads and WS-Calendar schedules. Covers Energy Interoperation 1.0, Energy Interoperation CTS 1.0, EMIX 1.0, WS-Calendar 1.0, WS-Calendar PIM 1.0, Schedule Signals and Streams 1.0. Use when implementing VTN/VEN services, transactive energy markets, EMIX products/prices, or WS-Calendar interval streams. Triggers: Energy Interoperation, EI 1.0, EI-CTS, Common Transactive Services, EMIX, WS-Calendar, VTN, VEN, demand response, transactive energy.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# Energy Interoperation

OASIS Energy Interoperation defines information models and service interactions for demand response, transactive energy, energy market information exchange, and time-interval schedules across the Energy Interoperation, EMIX, and WS-Calendar specifications. With this skill the agent designs, implements, or validates VTN/VEN services, Common Transactive Services (CTS) market actors and facets, EMIX price/product artifacts, and WS-Calendar / Streams schedules against the pinned OASIS texts.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: VTN (Virtual Top Node), VEN (Virtual End Node), CTS Party/Actor, CTS Market/Segment, EMIX producer/consumer, or WS-Calendar schedule producer/consumer.
- Target version: Energy Interoperation 1.0 (default), Energy Interoperation CTS 1.0 (default), EMIX 1.0 (default), WS-Calendar 1.0 (default), WS-Calendar PIM 1.0 (default), Schedule Signals and Streams 1.0 (default). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill, re-read every URL in [Sources](#sources) and check the OASIS TC indexes for a newer revision or version line.

## Invariants

1. **Preserve EI/EMIX/WS-Calendar semantic boundaries** (Energy Interoperation 1.0 § 5.2.2). Application-specific extensions must not redefine core semantics: prices SHALL use EMIX Price Base, schedules SHALL use WS-Calendar semantics, and products/measured items SHALL use EMIX Item Base.
2. **Use `x-` prefixes for custom extensions** (Energy Interoperation 1.0 § 8, § 8.2, § 5.3.3.1). Custom enrollee types MUST be prefixed with `x-`, and custom signal payloads MUST extend Application Specific Signal Base and conform to the EI Extension pattern; all implementations SHALL support Resources.
3. **Maintain Event ordering and Opt precedence** (Energy Interoperation 1.0 § 9.2.1, § 11.1, § 11.3). Replies with indeterminate event order MUST preserve that order across successive requests; `EiOpt` MUST have a bounded Opt Interval, `EiCreateOptIn`/`EiCreateOptOut` MUST provide exactly one `Vavailability`, and Opt schedules SHALL override Availability while in effect.
4. **Support core CTS trading facets and Side consistency** (Energy Interoperation CTS 1.0 § 2.2, § 5.3.1, § 9, § 11.5, § 14.2). Any CTS Party MUST be able to Trade (Tender and Transaction facets are mandatory in conformance); Quote acceptance MUST reference the accepted Quote; `Side` in `TenderBase` MUST match `Side` in Ticker Payload Base; Segments supporting Stream Tenders SHALL also support Stream Quotes (if Quotes are supported) and Stream Transactions.
5. **Enforce CTS Market Mechanism cardinality** (Energy Interoperation CTS 1.0 § 13.1, § 13.2.2, § 13.3). A Market enabling delivery reconciliation MUST have at most one `CTS_SPOT` Segment (with a Quote Ticker if imputed transactions are generated); a Market enabling price distribution MUST have at most one `CTS_PRICE_DISTRIBUTION` Segment whose Quote Ticker quotes MUST be non-tradeable.
6. **Compose before evaluating EMIX conformance and require explicit time zones** (EMIX 1.0 § 17, § 17.1.1, § 17.2, § 17.3). Applications MUST apply WS-Calendar Inheritance and then EMIX Inheritance (including Standard Terms) before evaluating completeness; every conforming EMIX Artifact MUST explicitly express a time zone via ISO 8601 UTC (`Z`) or a `TZID` in its Lineage, or attempted exchange MUST result in an error condition.
7. **Bind WS-Calendar Intervals with `dtStart` + `duration` only** (WS-Calendar 1.0 § 4.2.5.1, § 4.2.6; WS-Calendar PIM 1.0 § 6.4). Intervals SHALL have a Duration and either `dtStart` or `dtEnd` (if both are received, `dtEnd` SHALL be ignored); bound Intervals SHALL have `dtStart` and `duration` (explicit or inherited) and SHALL NOT have `dtEnd`.
8. **Respect WS-Calendar inheritance and Streams UID/order rules** (WS-Calendar 1.0 § 4.2.1, § 4.3; WS-Calendar PIM 1.0 § 4.6, § 5.1; Schedule Signals and Streams 1.0 § 3.2, § 3.3, § 3.4, § 4.2). Inheritance SHALL NOT violate Proximity, Direction, or Override rules; Stream Base behaves as a Gluon; omitting a Temporal Relationship on the Designated Interval requires all Intervals in the Stream Sequence to omit it (implying `FinishToStart` with zero gap sorted by UID); observational Streams using Date/Time SHALL use the same boundary (Begin or End, typically End) across all Intervals in the Sequence.

## Workflow

1. **Pick the specification family and version.** Choose the applicable OASIS line(s) for the role (EI 1.0 for VTN/VEN demand response, EI-CTS 1.0 for transactive energy markets, EMIX 1.0 for energy products/prices, WS-Calendar 1.0 / PIM 1.0 / Streams 1.0 for schedules and time series).
   -> [`references/versions.md`](references/versions.md)
   ✓ Target line(s) and pinned revisions are recorded.
2. **Apply the pinned normative requirements.** Walk the applicable sections in [`references/requirements.md`](references/requirements.md) for the chosen role and specification family.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable normative requirement is implemented or explicitly documented as out of scope in the conformance statement.
3. **Draft or verify the conformance statement.** Each OASIS specification mandates explicit conformance disclosures (supported facets/services, extensions, serialization bindings, time/duration types, inheritance/UID concatenation rules).
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Conformance disclosures match the spec's conformance section (EI 1.0 § 15, CTS 1.0 § 14.2, EMIX 1.0 § 17, WS-Calendar 1.0 § 4, PIM 1.0 § 6, Streams 1.0 § 4).

## Verify before done

- [ ] Target specification revision(s) from [Sources](#sources) are cited in the artifact or conformance statement.
- [ ] Every applicable requirement in [`references/requirements.md`](references/requirements.md) holds for the implemented role.
- [ ] Time zones, bound Interval rules (`dtStart` + `duration`, no `dtEnd`), and inheritance composition order are verified.
- [ ] Any custom extensions, serialization bindings, or restricted operations are documented in the conformance statement.

## Reference index

- **`references/versions.md`**: every version line across the EI, CTS, EMIX, and WS-Calendar families, which line to use, and publisher metadata. Load for step 1.
- **`references/requirements.md`**: normative MUST/SHALL/REQUIRED rules extracted from the pinned OASIS texts with section numbers. Load for steps 2 and 3.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Energy Interoperation Version 1.0](https://docs.oasis-open.org/energyinterop/ei/v1.0/os/energyinterop-v1.0-os.html): OASIS Standard, 11 June 2014, checked 2026-12-10.
- [Energy Interoperation Common Transactive Services (CTS) Version 1.0](https://docs.oasis-open.org/energyinterop/ei-cts/v1.0/cs01/ei-cts-v1.0-cs01.html): Committee Specification 01, 2 September 2025, checked 2026-12-10.
- [Energy Market Information Exchange (EMIX) Version 1.0](https://docs.oasis-open.org/emix/emix/v1.0/cs02/emix-v1.0-cs02.html): Committee Specification 02, 11 January 2012, checked 2026-12-10.
- [WS-Calendar Version 1.0](https://docs.oasis-open.org/ws-calendar/ws-calendar-spec/v1.0/cs01/ws-calendar-spec-v1.0-cs01.html): Committee Specification 01, 30 July 2011, checked 2026-12-10.
- [WS-Calendar Platform Independent Model (PIM) Version 1.0](https://docs.oasis-open.org/ws-calendar/ws-calendar-pim/v1.0/cs02/ws-calendar-pim-v1.0-cs02.html): Committee Specification 02, 21 August 2015, checked 2026-12-10.
- [Schedule Signals and Streams Version 1.0](https://docs.oasis-open.org/ws-calendar/streams/v1.0/cs01/streams-v1.0-cs01.html): Committee Specification 01, 18 September 2016, checked 2026-12-10.
