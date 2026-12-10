# energy-interoperation

An agent skill for the OASIS Energy Interoperation, Common Transactive Services (CTS), EMIX, and WS-Calendar specifications.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill energy-interoperation
```

Then ask the agent to design, implement, or validate Energy Interoperation VTN/VEN services, CTS transactive energy markets, EMIX products and prices, or WS-Calendar interval streams.

## What it covers

- Energy Interoperation 1.0 services, signals, reports, enrollment, events, availability/opt schedules, and conformance
- Energy Interoperation Common Transactive Services (CTS) 1.0 facets (Tender, Transaction, Position, Negotiation, Subscription, Tickers, Market Mechanisms) and conformance
- EMIX 1.0 product/resource models, TeMIX rules, power ramps, warrants, time zones, and two-stage inheritance composition
- WS-Calendar 1.0, WS-Calendar PIM 1.0, and Schedule Signals and Streams 1.0 intervals, gluons, tolerances, gaps, inheritance, and stream UIDs

## Versions

| Line                             | Status  |
| -------------------------------- | ------- |
| Energy Interoperation 1.0        | current |
| Energy Interoperation CTS 1.0    | current |
| EMIX 1.0                         | current |
| WS-Calendar 1.0                  | current |
| WS-Calendar PIM 1.0              | current |
| Schedule Signals and Streams 1.0 | current |

`references/versions.md` says which line to use for each family.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Energy Interoperation Version 1.0](https://docs.oasis-open.org/energyinterop/ei/v1.0/os/energyinterop-v1.0-os.html): OASIS Standard, 11 June 2014.
- [Energy Interoperation Common Transactive Services (CTS) Version 1.0](https://docs.oasis-open.org/energyinterop/ei-cts/v1.0/cs01/ei-cts-v1.0-cs01.html): Committee Specification 01, 2 September 2025.
- [Energy Market Information Exchange (EMIX) Version 1.0](https://docs.oasis-open.org/emix/emix/v1.0/cs02/emix-v1.0-cs02.html): Committee Specification 02, 11 January 2012.
- [WS-Calendar Version 1.0](https://docs.oasis-open.org/ws-calendar/ws-calendar-spec/v1.0/cs01/ws-calendar-spec-v1.0-cs01.html): Committee Specification 01, 30 July 2011.
- [WS-Calendar Platform Independent Model (PIM) Version 1.0](https://docs.oasis-open.org/ws-calendar/ws-calendar-pim/v1.0/cs02/ws-calendar-pim-v1.0-cs02.html): Committee Specification 02, 21 August 2015.
- [Schedule Signals and Streams Version 1.0](https://docs.oasis-open.org/ws-calendar/streams/v1.0/cs01/streams-v1.0-cs01.html): Committee Specification 01, 18 September 2016.

## License

MIT
