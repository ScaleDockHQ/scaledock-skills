# Versions and upgrades

Read this when choosing a target specification family and version line, or checking the pinned OASIS revisions. Sources: the published OASIS specification texts listed in [Sources](../SKILL.md#sources), checked on 2026-12-10.

## Version lines

| Id                        | Family                | Line                             | Status  | Revision                                       | Publisher                                    |
| ------------------------- | --------------------- | -------------------------------- | ------- | ---------------------------------------------- | -------------------------------------------- |
| `ei-1.0`                  | `ei`                  | Energy Interoperation 1.0        | current | OASIS Standard (11 June 2014)                  | OASIS Energy Interoperation TC               |
| `ei-cts-1.0`              | `ei-cts`              | Energy Interoperation CTS 1.0    | current | Committee Specification 01 (2 September 2025)  | OASIS Energy Interoperation TC               |
| `emix-1.0`                | `emix`                | EMIX 1.0                         | current | Committee Specification 02 (11 January 2012)   | OASIS Energy Market Information Exchange TC  |
| `ws-calendar-1.0`         | `ws-calendar`         | WS-Calendar 1.0                  | current | Committee Specification 01 (30 July 2011)      | OASIS Web Services Calendar (WS-Calendar) TC |
| `ws-calendar-pim-1.0`     | `ws-calendar-pim`     | WS-Calendar PIM 1.0              | current | Committee Specification 02 (21 August 2015)    | OASIS Web Services Calendar (WS-Calendar) TC |
| `ws-calendar-streams-1.0` | `ws-calendar-streams` | Schedule Signals and Streams 1.0 | current | Committee Specification 01 (18 September 2016) | OASIS Web Services Calendar (WS-Calendar) TC |

Statuses: **current** is the default target for its specification family; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of a next line.

## Which version to use

- **Energy Interoperation 1.0 (`ei-1.0`)**: use for VTN/VEN demand response, pricing signals, enrollment, event distribution, availability/opt schedules, and XML/WSDL or alternate-interoperation profiles (such as OpenADR 2.0 profiles).
- **Energy Interoperation CTS 1.0 (`ei-cts-1.0`)**: use for transactive energy markets and resource trading (Tenders, Transactions, Positions, Negotiation Quotes/RFQs, Subscriptions, Tickers, Spot/Price Distribution Market Mechanisms). CTS is a platform-independent model without fixed wire bindings in CS01; implementations declare their serialization binding in their conformance statement.
- **EMIX 1.0 (`emix-1.0`)**: use for energy product descriptions, prices, power ramp segments, ancillary services, power quality warrants, and TeMIX transactive energy market profiles referenced by Energy Interoperation.
- **WS-Calendar 1.0 (`ws-calendar-1.0`)**: use when implementing XML/xCal-based schedules directly referenced by Energy Interoperation 1.0 and EMIX 1.0.
- **WS-Calendar PIM 1.0 (`ws-calendar-pim-1.0`)**: use as the platform-independent UML schedule model for new PSMs and specifications (including Schedule Signals and Streams 1.0 and CTS 1.0 time concepts).
- **Schedule Signals and Streams 1.0 (`ws-calendar-streams-1.0`)**: use for compact time-series sequences of Intervals (schedules, signals, observational data) built on WS-Calendar PIM 1.0.

## What changed

### Energy Interoperation 1.0 (`ei-1.0`)

- OASIS Standard approved 11 June 2014.
- Pinned text: https://docs.oasis-open.org/energyinterop/ei/v1.0/os/energyinterop-v1.0-os.html
- Declared XML namespaces: `http://docs.oasis-open.org/ns/energyinterop/201110`, `/enroll`, `/payloads`, `/wsdl`.

### Energy Interoperation CTS 1.0 (`ei-cts-1.0`)

- Committee Specification 01 approved 2 September 2025; supersedes The Energy Mashup Lab CTS 1.0 draft (30 November 2020) and builds on Energy Interoperation 1.0 and FIX Protocol trading semantics.
- Pinned text: https://docs.oasis-open.org/energyinterop/ei-cts/v1.0/cs01/ei-cts-v1.0-cs01.html

### EMIX 1.0 (`emix-1.0`)

- Committee Specification 02 approved 11 January 2012.
- Pinned text: https://docs.oasis-open.org/emix/emix/v1.0/cs02/emix-v1.0-cs02.html
- Declared XML namespaces: `http://docs.oasis-open.org/ns/emix/2011/06`, `/siscale`, `/power`, `/power/resource`.

### WS-Calendar 1.0 (`ws-calendar-1.0`)

- Committee Specification 01 approved 30 July 2011.
- Pinned text: https://docs.oasis-open.org/ws-calendar/ws-calendar-spec/v1.0/cs01/ws-calendar-spec-v1.0-cs01.html

### WS-Calendar PIM 1.0 (`ws-calendar-pim-1.0`)

- Committee Specification 02 approved 21 August 2015.
- Pinned text: https://docs.oasis-open.org/ws-calendar/ws-calendar-pim/v1.0/cs02/ws-calendar-pim-v1.0-cs02.html

### Schedule Signals and Streams 1.0 (`ws-calendar-streams-1.0`)

- Committee Specification 01 approved 18 September 2016.
- Pinned text: https://docs.oasis-open.org/ws-calendar/streams/v1.0/cs01/streams-v1.0-cs01.html

## Upgrading

Each family above is on its 1.0 line; there is no earlier published 0.x or 1.x OASIS line to upgrade from. When migrating from Energy Interoperation 1.0 transactive services to CTS 1.0, map EI Tender/Quote/Transaction interactions onto the CTS 1.0 Facets (Tender, Transaction, Negotiation, Position, Subscription, Tickers) and declare serialization bindings per CTS 1.0 § 14.2.

## Preview

No preview line is listed. The six pinned current specifications are the latest published OASIS stages checked on 2026-12-10.
