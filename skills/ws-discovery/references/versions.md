# Versions and upgrades

Read this when choosing a target version, working across the three WS-DD specifications, or checking for newer revisions. Sources: the specification text of each line, listed in [Sources](../SKILL.md#sources).

## Version lines

| Id                  | Family          | Line              | Status  | Revision                    | Summary                                                                  |
| ------------------- | --------------- | ----------------- | ------- | --------------------------- | ------------------------------------------------------------------------ |
| `ws-discovery-1.1`  | `discovery`     | WS-Discovery 1.1  | current | OASIS Standard (2009-07-01) | Ad hoc multicast and managed HTTP service discovery protocol.            |
| `dpws-1.1`          | `dpws`          | DPWS 1.1          | current | OASIS Standard (2009-07-01) | Device and Hosted Service profile composing WS-Discovery, MEX, Eventing. |
| `soap-over-udp-1.1` | `soap-over-udp` | SOAP-over-UDP 1.1 | current | OASIS Standard (2009-07-01) | UDP transport binding and `soap.udp://` URI scheme for SOAP messages.    |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to the **1.1** OASIS Standard line for every family you implement (`ws-discovery-1.1`, `dpws-1.1`, and `soap-over-udp-1.1`).
- Implement **SOAP-over-UDP 1.1** whenever running WS-Discovery 1.1 in ad hoc mode over UDP.
- Implement **DPWS 1.1** when building or communicating with constrained network devices (printers, scanners, cameras, embedded peripherals) that compose WS-Discovery 1.1 with WS-Transfer, WS-MetadataExchange, WS-Eventing, and TLS. Note that DPWS 1.1 Appendix B overrides several default timing and retry constants from WS-Discovery 1.1 and SOAP-over-UDP 1.1.

## What changed

### WS-Discovery 1.1

- OASIS Standard approved 1 July 2009, standardizing the earlier WS-Discovery 2005/04 submission under the OASIS WS-DD Technical Committee.
- Uses namespace `http://docs.oasis-open.org/ws-dd/ns/discovery/2009/01`, ad hoc destination URN `urn:docs-oasis-open-org:ws-dd:ns:discovery:2009:01`, and WS-Addressing 1.0 (`http://www.w3.org/2005/08/addressing`).
- Pinned text: https://docs.oasis-open.org/ws-dd/discovery/1.1/os/wsdd-discovery-1.1-spec-os.html

### DPWS 1.1

- OASIS Standard approved 1 July 2009, standardizing the earlier DPWS 2006/02 submission.
- Uses namespace `http://docs.oasis-open.org/ws-dd/ns/dpws/2009/01`, SOAP 1.2, WS-Addressing 1.0, WS-Discovery 1.1, WS-Transfer, WS-MetadataExchange, WS-Policy, and WS-Eventing.
- Pinned text: https://docs.oasis-open.org/ws-dd/dpws/1.1/os/wsdd-dpws-1.1-spec-os.html

### SOAP-over-UDP 1.1

- OASIS Standard approved 1 July 2009, standardizing the earlier SOAP-over-UDP 2004/09 submission.
- Aligns with WS-Addressing 1.0 (`http://www.w3.org/2005/08/addressing`) and defines the `soap.udp://` URI scheme and Appendix A retransmission constants.
- Pinned text: https://docs.oasis-open.org/ws-dd/soapoverudp/1.1/os/wsdd-soapoverudp-1.1-spec-os.html

## Upgrading

No older OASIS Standard line precedes 1.1. If migrating from pre-OASIS member submissions (WS-Discovery `2005/04`, DPWS `2006/02`, or WS-Addressing `2004/08`):

1. Update XML namespaces to `http://docs.oasis-open.org/ws-dd/ns/discovery/2009/01`, `http://docs.oasis-open.org/ws-dd/ns/dpws/2009/01`, and `http://www.w3.org/2005/08/addressing`.
2. Update the ad hoc `[destination]` URN to `urn:docs-oasis-open-org:ws-dd:ns:discovery:2009:01` and Scope matching rule URIs to the `.../discovery/2009/01/*` prefix.
3. Verify conformance against the 1.1 OASIS Standard requirements in [`requirements.md`](requirements.md).

## Preview

No preview line is listed. The 1.1 OASIS Standards (1 July 2009) are the current lines published by the OASIS WS-DD Technical Committee.
