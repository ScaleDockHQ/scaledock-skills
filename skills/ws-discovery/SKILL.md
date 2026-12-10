---
name: ws-discovery
description: >-
  WS-Discovery 1.1, DPWS 1.1 and SOAP-over-UDP 1.1: discover and operate networked Web services and devices over multicast UDP and HTTP. Covers WS-Discovery 1.1 (ad hoc and managed modes, Hello, Bye, Probe, Resolve, compact signatures), DPWS 1.1 (Device, Hosted Service, metadata, WS-Eventing, TLS security), and SOAP-over-UDP 1.1 (datagram rules, soap.udp URI, retransmission). Use when implementing or reviewing WS-Discovery, DPWS, ONVIF/printer/IoT device discovery, or SOAP-over-UDP endpoints. Triggers: WS-Discovery, DPWS, SOAP-over-UDP, WS-DD, port 3702, 239.255.255.250, FF02::C, ProbeMatch, ResolveMatch.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# WS-Discovery, DPWS, and SOAP-over-UDP

The OASIS Web Services Discovery and Web Services Devices Profile (WS-DD) Technical Committee publishes three composable OASIS Standards (1 July 2009): **WS-Discovery 1.1** for locating services in ad hoc or managed networks, **DPWS 1.1** for resource-constrained Web service devices, and **SOAP-over-UDP 1.1** for binding SOAP envelopes to UDP datagrams. Use this skill to design, implement, or audit Clients, Target Services, Discovery Proxies, Devices, and Hosted Services against the pinned texts.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: Target Service, Client, or Discovery Proxy (WS-Discovery 1.1); Device, Hosted Service, or Client (DPWS 1.1); Sender or Receiver (SOAP-over-UDP 1.1).
- Mode: Ad hoc mode (multicast UDP) or Managed mode (unicast HTTP via a Discovery Proxy).
- Target version: WS-Discovery 1.1 (default), DPWS 1.1 (default), and SOAP-over-UDP 1.1 (default). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS WS-DD index for a newer revision or version line, and update the pins.

## Invariants

1. **XML namespaces** (WS-Discovery 1.1 § 1.5; DPWS 1.1 § 1.3). Implementations MUST use `http://docs.oasis-open.org/ws-dd/ns/discovery/2009/01` for WS-Discovery, `http://docs.oasis-open.org/ws-dd/ns/dpws/2009/01` for DPWS, and `http://www.w3.org/2005/08/addressing` for WS-Addressing 1.0.
2. **Ad hoc IP multicast and managed HTTP bindings** (WS-Discovery 1.1 § 3.1.1–3.1.2). Ad hoc multicast messages MUST use UDP port `3702`, IPv4 `239.255.255.250` or IPv6 `FF02::C` (link-local), SOAP-over-UDP, and `[destination]` `urn:docs-oasis-open-org:ws-dd:ns:discovery:2009:01`. Managed mode HTTP messages MUST use the SOAP 1.2 Part 2 Section 7 HTTP Binding.
3. **SOAP-over-UDP datagram and WS-Addressing rules** (SOAP-over-UDP 1.1 § 2.1–2.2, § 3, § 3.3–3.4). Each UDP payload MUST be a single SOAP envelope under 65,536 octets using WS-Addressing with a `[message id]` property; responses in request-response MEPs MUST NOT be multicast; retransmissions MUST preserve the same `[message id]`.
4. **Application-level transmission delay** (WS-Discovery 1.1 § 3.1.3, § 4.1.1, § 5.3.1). Target Services MUST wait a random delay in `[0, APP_MAX_DELAY]` before sending Hello or Probe Match messages (`500 ms` default in WS-Discovery 1.1; overridden to `2,500 ms` in DPWS 1.1 Appendix B).
5. **Exact matching for Probe and Resolve** (WS-Discovery 1.1 § 5.1, § 5.3.1, § 6.1, § 6.3.1). A Probe Match MUST include a Target Service if and only if all requested Types (by QName) and all requested Scopes (by the indicated matching rule) match; non-matching Target Services MUST NOT respond to multicast Probes or Resolves.
6. **Application sequencing and metadata versioning** (WS-Discovery 1.1 § 4.1.1, § 4.2.1, § 7). A Target Service MUST send Hello on network join or metadata change and MUST NOT send Bye when only metadata changes. In `d:AppSequence`, `@InstanceId` MUST increment by at least 1 after state loss/reboot and `@MessageNumber` MUST increment by at least 1 per message (preserved across transport retransmissions).
7. **Discovery DDoS protection** (WS-Discovery 1.1 § 8.1). A Target Service or Discovery Proxy MUST NOT respond to a message without a valid signature if `[reply endpoint]` is not `http://www.w3.org/2005/08/addressing/anonymous`.
8. **DPWS Device identity and profile constraints** (DPWS 1.1 § 2.4–2.5, § 3, § 4, § 6.3, § 6.6). A Device MUST be a compliant WS-Discovery Target Service, persist a stable globally unique Endpoint Reference `[address]` across re-initializations (R0005, R0006), support SOAP 1.2 over UTF-8 and HTTP chunked transfer-coding (R0001, R0034, R5001), include `dpws:Device` when sending Types (R1020), support `rfc3986` and `strcmp0` Scope matching (R1019), support WS-Transfer Get (R5007) and HTTP Directed Probe (R1015), and when operating securely MUST use HTTPS/TLS and MUST NOT advertise HTTP `xAddrs` (R5009, R5012, R4057).

## Workflow

1. **Pick the version and applicable specs.** Select WS-Discovery 1.1, DPWS 1.1, and/or SOAP-over-UDP 1.1 based on the endpoint's role and whether DPWS profile overrides apply.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version lines and DPWS constant overrides (if applicable) are recorded.
2. **Apply the pinned requirements for the role.** Walk the normative requirements for WS-Discovery 1.1, DPWS 1.1, and SOAP-over-UDP 1.1 in [`references/requirements.md`](references/requirements.md) and implement each requirement that applies to the role and mode.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable MUST/REQUIRED requirement is implemented and every non-applicable one is noted with its spec section.
3. **Check interoperability and security.** Verify multicast scoping (IPv4 TTL / IPv6 hop-limit = 1), UDP size limits (`MAX_UDP_ENVELOPE_SIZE = 4,096` octets for DPWS), duplicate `[message id]` suppression, compact signatures (`d:Security/d:Sig`) or DPWS TLS Secure Channel rules, and `MATCH_TIMEOUT` handling.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Security, timeout, and retransmission behavior match the pinned specs.

## Verify before done

- [ ] Namespaces, `[action]` URIs, `[destination]` URN (`urn:docs-oasis-open-org:ws-dd:ns:discovery:2009:01`), and multicast assignments (`3702`, `239.255.255.250`, `FF02::C`) match WS-Discovery 1.1 § 1.5 and § 3.1.1.
- [ ] Every SOAP-over-UDP datagram is `< 65,536` octets (`<= 4,096` octets recommended/capped for DPWS), includes WS-Addressing `[message id]`, never multicasts a response, and keeps `[message id]` unchanged on retransmission.
- [ ] Target Services enforce `APP_MAX_DELAY` jitter, silent non-match on multicast Probe/Resolve, and DDoS rejection of unsigned non-anonymous `[reply endpoint]`.
- [ ] DPWS Devices satisfy all applicable `Rxxxx` requirements in [`references/requirements.md`](references/requirements.md), including stable EPR address, `dpws:Device` Type, HTTP Directed Probe, WS-Transfer Get, and TLS/HTTPS rules when secured.

## Reference index

- **`references/versions.md`**: version lines for WS-Discovery 1.1, DPWS 1.1, and SOAP-over-UDP 1.1, status, and upgrade notes. Load for step 1.
- **`references/requirements.md`**: normative requirements with section numbers and DPWS requirement IDs extracted from all three OASIS Standards. Load for steps 2 and 3.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Web Services Dynamic Discovery (WS-Discovery) Version 1.1](https://docs.oasis-open.org/ws-dd/discovery/1.1/os/wsdd-discovery-1.1-spec-os.html): OASIS Standard, 1.1 (2009-07-01), checked 2026-12-10.
- [Devices Profile for Web Services (DPWS) Version 1.1](https://docs.oasis-open.org/ws-dd/dpws/1.1/os/wsdd-dpws-1.1-spec-os.html): OASIS Standard, 1.1 (2009-07-01), checked 2026-12-10.
- [SOAP-over-UDP Version 1.1](https://docs.oasis-open.org/ws-dd/soapoverudp/1.1/os/wsdd-soapoverudp-1.1-spec-os.html): OASIS Standard, 1.1 (2009-07-01), checked 2026-12-10.
