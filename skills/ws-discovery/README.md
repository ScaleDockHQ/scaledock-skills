# ws-discovery

An agent skill for the OASIS WS-DD 1.1 suite: WS-Discovery 1.1, Devices Profile for Web Services (DPWS) 1.1, and SOAP-over-UDP 1.1.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill ws-discovery
```

Then ask your agent to implement or review a WS-Discovery Target Service, Client, Discovery Proxy, DPWS Device, Hosted Service, or SOAP-over-UDP binding.

## What it covers

- **WS-Discovery 1.1**: ad hoc multicast (UDP 3702, `239.255.255.250`, `FF02::C`) and managed HTTP discovery modes, Hello/Bye/Probe/Resolve exchanges, Type and Scope matching rules, `d:AppSequence`, compact signatures, and DDoS protections.
- **DPWS 1.1**: Messaging constraints (HTTP chunked, SOAP 1.2, WS-Addressing 1.0, MTOM), Device and Hosted Service roles, Directed HTTP Probe, WS-Transfer Get, WS-MetadataExchange GetMetadata, Hosting relationships, WS-Eventing Push delivery, TLS Secure Channel, and Appendix B constant overrides.
- **SOAP-over-UDP 1.1**: UDP datagram and IP source rules, one-way and request-response message exchange patterns, multicast scoping, retransmission with preserved `[message id]`, and the `soap.udp://` URI scheme.

## Versions

| Line              | Status  |
| ----------------- | ------- |
| WS-Discovery 1.1  | current |
| DPWS 1.1          | current |
| SOAP-over-UDP 1.1 | current |

`references/versions.md` lists each version line, its family, and upgrade guidance.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Web Services Dynamic Discovery (WS-Discovery) Version 1.1](https://docs.oasis-open.org/ws-dd/discovery/1.1/os/wsdd-discovery-1.1-spec-os.html): OASIS Standard, 1.1 (2009-07-01).
- [Devices Profile for Web Services (DPWS) Version 1.1](https://docs.oasis-open.org/ws-dd/dpws/1.1/os/wsdd-dpws-1.1-spec-os.html): OASIS Standard, 1.1 (2009-07-01).
- [SOAP-over-UDP Version 1.1](https://docs.oasis-open.org/ws-dd/soapoverudp/1.1/os/wsdd-soapoverudp-1.1-spec-os.html): OASIS Standard, 1.1 (2009-07-01).

## License

MIT
