# Requirements from the pinned specifications

Normative requirements read from the three OASIS WS-DD 1.1 Standards on 2026-12-10. Apply every requirement that matches the endpoint's role and operational mode.

## WS-Discovery 1.1

Source: https://docs.oasis-open.org/ws-dd/discovery/1.1/os/wsdd-discovery-1.1-spec-os.html

### Namespaces and bindings

- **§ 1.5 XML Namespaces.** Implementations MUST use `http://docs.oasis-open.org/ws-dd/ns/discovery/2009/01` as the WS-Discovery XML namespace URI, with WS-Addressing 1.0 (`http://www.w3.org/2005/08/addressing`) and SOAP 1.1 or 1.2 (SOAP 1.2 is RECOMMENDED per § 3.1.1).
- **§ 3.1.1 Ad hoc mode over IP multicast.** Multicast discovery messages MUST use `DISCOVERY_PORT` UDP port `3702`, IPv4 multicast address `239.255.255.250`, and IPv6 link-local multicast address `FF02::C`. Messages over UDP MUST use SOAP-over-UDP, and senders MUST use the example transmission algorithm in Appendix I (Appendix A) of SOAP-over-UDP to compensate for UDP unreliability.
- **§ 3.1.2 Managed mode over HTTP.** Unicast HTTP discovery messages MUST use the SOAP HTTP Binding defined in Section 7 of SOAP 1.2 Part 2.
- **§ 3.1.3 Application Level Transmission Delay.** Before sending designated messages (Hello, Probe Match), a Target Service MUST wait for a timer set to a random value between `0` and `APP_MAX_DELAY` (default `500 ms`; MAY be revised by other specifications such as DPWS).

### Hello and Bye

- **§ 4.1 Hello.** In ad hoc mode, `[destination]` (`a:To`) MUST be `urn:docs-oasis-open-org:ws-dd:ns:discovery:2009:01`. In managed mode, `[destination]` MUST be the `[address]` of the Discovery Proxy's Endpoint Reference. `d:AppSequence` MUST be included in ad hoc mode to allow ordering. `a:RelatesTo` MUST be included only by a Discovery Proxy and if and only if Hello is sent unicast in response to a multicast Probe or Resolve.
- **§ 4.1.1 Target Service (Hello).** A Target Service MUST send a Hello when it joins a network or when its metadata changes (`d:MetadataVersion` increments). It MUST wait a random `APP_MAX_DELAY` timer before sending. In ad hoc mode, Hello MUST be sent multicast; in managed mode, Hello MUST be sent unicast to the Discovery Proxy and SHOULD include complete metadata.
- **§ 4.1.2 Client (Hello).** Clients SHOULD listen for Hello messages to store or update metadata, and upon detecting a Discovery Proxy SHOULD switch to managed mode. To prevent network storms, Clients and Discovery Proxies SHOULD NOT delete cached metadata or repeat a Probe/Resolve solely due to differing metadata under the same `d:MetadataVersion` (§ 4.1.1).
- **§ 4.1.3 Discovery Proxy (Hello).** In ad hoc mode, a Discovery Proxy MUST send a Hello for itself (type `d:DiscoveryProxy`), MUST listen for multicast Hello messages, and when configured for multicast suppression MUST listen for multicast Probe/Resolve and respond with a unicast Hello to the Client (SHOULD send without waiting for a delay timer). In managed mode, it MUST listen for unicast Hello messages.
- **§ 4.2.1 Target Service (Bye).** A Target Service SHOULD send a Bye when leaving a network (e.g., controlled shutdown) and MAY send it without waiting for a timer. A Target Service MUST NOT send a Bye when its metadata changes. Bye MUST be sent multicast in ad hoc mode and unicast to the Discovery Proxy in managed mode.

### Probe, Probe Match, Resolve, and Resolve Match

- **§ 5.1 Matching Types and Scopes.** A Probe Match MUST include a Target Service if and only if all Types (matching by XML QName namespace URI and local name) and all Scopes in the Probe match the Target Service. Unrecognized Scope matching rules MUST NOT match. Defined matching rule URIs:
  - `http://docs.oasis-open.org/ws-dd/ns/discovery/2009/01/rfc3986` (default): case-insensitive scheme and authority, case-sensitive segment-wise path prefix (no `.` or `..` segments), query/fragment excluded; S1 and S2 MUST be canonicalized and trailing `/` MUST be removed before comparison.
  - `http://docs.oasis-open.org/ws-dd/ns/discovery/2009/01/uuid`: RFC 4122 UUID URN 128-bit equality.
  - `http://docs.oasis-open.org/ws-dd/ns/discovery/2009/01/ldap`: case-insensitive `ldap` scheme, matching host/port, and RDNSequence prefix match on DN.
  - `http://docs.oasis-open.org/ws-dd/ns/discovery/2009/01/strcmp0`: case-sensitive exact string match.
  - `http://docs.oasis-open.org/ws-dd/ns/discovery/2009/01/none`: matches if and only if the Target Service has no Scopes; a Probe using this rule MUST NOT contain any Scopes.
- **§ 5.2–5.3 Probe and Probe Match.** A Probe MUST be sent multicast to `urn:docs-oasis-open-org:ws-dd:ns:discovery:2009:01` in ad hoc mode or unicast to the Discovery Proxy in managed mode. In ad hoc mode, a matching Target Service MUST wait a random `APP_MAX_DELAY` timer and unicast a Probe Match to `[reply endpoint]` (SHOULD respond only once per `[message id]`); a non-matching Target Service MUST NOT respond (§ 5.3.1). In `ProbeMatch`, `a:RelatesTo` MUST equal the Probe's `[message id]`.
- **§ 6.1–6.3 Resolve and Resolve Match.** A Resolve Match MUST include a Target Service if and only if the `[address]` property of the Endpoint Reference in the Resolve matches the Target Service's EPR `[address]` per RFC 3986 Section 6 (§ 6.1). In ad hoc mode, a matching Target Service MUST unicast a Resolve Match to `[reply endpoint]` (SHOULD respond only once per `[message id]`), and a non-matching Target Service MUST NOT respond (§ 6.3.1).

### Application sequencing, security, and conformance

- **§ 7 Application Sequencing.** In `/s:Envelope/s:Header/d:AppSequence`:
  - `@InstanceId` MUST be incremented by `>= 1` each time the service goes down, loses state, and restarts (SHOULD NOT be incremented otherwise).
  - `@SequenceId` (optional) MUST be unique within `@InstanceId` and compared per RFC 3986 Section 6.2.1.
  - `@MessageNumber` MUST be incremented by `>= 1` for each message sent, and transport-level retransmission MUST preserve this value.
- **§ 8.1 Security Model.** To prevent DDoS amplification, a Target Service or Discovery Proxy SHOULD NOT respond to a message without a valid signature and MUST NOT respond to a message without a valid signature if `[reply endpoint]` is not `http://www.w3.org/2005/08/addressing/anonymous`. A Client MAY discard a Probe Match or Resolve Match received `MATCH_TIMEOUT` (`APP_MAX_DELAY + 100 ms` default) or more after the last Probe/Resolve was sent, or if signature verification fails.
- **§ 8.2 Compact Signature Format.** UDP messages SHOULD be signed using `d:Security/d:Sig` (`d:Security` SHOULD NOT have `mustUnderstand="true"`). `@Scheme` (e.g., `http://docs.oasis-open.org/ws-dd/ns/discovery/2009/01/rsa` for Exclusive C14N + SHA-1 + RSA-SHA1) MUST be compared per RFC 3986 Section 6.2.1. `@KeyId` MUST be specified for public key tokens and MUST be the Base64-encoded SHA-1 thumbprint of the raw signing token octets. `@PrefixList`, if present, MUST NOT be empty and MUST include prefixes declaring namespaces for `d:Types`.
- **§ 9 Conformance.** An endpoint MUST implement at least one role (Target Service, Client, or Discovery Proxy) and at least one mode (ad hoc or managed), and MUST satisfy all MUST/REQUIRED requirements for each implemented role and mode.

## DPWS 1.1

Source: https://docs.oasis-open.org/ws-dd/dpws/1.1/os/wsdd-dpws-1.1-spec-os.html

### Namespaces and messaging

- **§ 1.3 XML Namespaces.** Implementations MUST use `http://docs.oasis-open.org/ws-dd/ns/dpws/2009/01`.
- **§ 2.1–2.2 URI and UDP.** A SERVICE SHOULD NOT generate a URI exceeding `MAX_URI_SIZE` (`2,048` octets, R0027) and SHOULD NOT send a SOAP envelope larger than the MTU over UDP (R0029). A SERVICE or CLIENT MAY reject a UDP SOAP envelope exceeding `MAX_UDP_ENVELOPE_SIZE` (`4,096` octets, R5018, R5019).
- **§ 2.3 HTTP.** A SERVICE MUST support `transfer-coding="chunked"` (R0001), SOAP HTTP Binding (R0012; CLIENT R5000), SOAP Request-Response MEP Responding SOAP Node (R0013), HTTP one-way MEP returning `202 Accepted` with empty body (R0030), and Request/one-way envelopes over HTTP POST (R0017).
- **§ 2.4 SOAP Envelope.** A SERVICE MUST receive and send SOAP 1.2 envelopes (R0034), MUST support UTF-8 encoding (R5001), and SHOULD NOT send a text SOAP envelope exceeding `MAX_ENVELOPE_SIZE` (`32,767` octets, R0026).
- **§ 2.5 WS-Addressing.** A SERVICE MUST support WS-Addressing 1.0 (R5005). A DEVICE MUST use a stable, globally unique identifier constant across re-initializations, network interfaces, and IPv4/IPv6 addresses as its EPR `[address]` (R0005), MUST persist it across re-initialization and metadata changes (R0006), and SHOULD use a `urn:uuid` IRI (R0004). A HOSTED SERVICE SHOULD use an HTTP transport address as its EPR `[address]` (R0042). A SERVICE MUST include `wsa:RelatesTo` (`wsa:Reply`) in every Response (R0019) and SOAP Fault (R0040), and MUST NOT generate `wsa:InvalidAddressingHeader` for an anonymous `[reply endpoint]` on HTTP requests (R0031).

### Discovery, description, and eventing

- **§ 3 Discovery.** A DEVICE MUST be a compliant WS-Discovery Target Service (R1013); a HOSTED SERVICE SHOULD NOT be a Target Service (R1001). A DEVICE MUST support `rfc3986` and `strcmp0` Scope matching (R1019), MUST include `dpws:Device` when sending Types (R1020), MUST support multicast UDP Probe/Resolve/Hello/Bye (R1009) and unicast UDP Probe Match/Resolve Match (R1016). A DEVICE MUST support receiving a Directed Probe as an HTTP Request at any HTTP transport address where the DEVICE endpoint is available (R1015), returning a `ProbeMatches` response with its `ProbeMatch` (including all Types and Scopes, R1021, R5022) or an empty `ProbeMatches` if non-matching (R1022).
- **§ 4 Description.** A DEVICE MUST support WS-Transfer `Get` over HTTP (R5007) and include only a `wsx:Metadata` element in the `GetResponse` SOAP Body (R2044). A HOSTED SERVICE MUST support WS-MetadataExchange `GetMetadata` over HTTP (R5008). Relationship metadata (`dpws:Relationship/@Type = "http://docs.oasis-open.org/ws-dd/ns/dpws/2009/01/host"`) describes `dpws:Host` and `dpws:Hosted` endpoints (§ 4.2); changing relationship metadata MUST increment `wsd:MetadataVersion` (R2030), and temporary network unavailability MUST NOT trigger a relationship metadata change (R2042). A SERVICE MUST include `dpws:Profile` in its policy (§ 4.4, R2037).
- **§ 5.1 Eventing.** A HOSTED SERVICE MUST support Push Delivery Mode (`http://schemas.xmlsoap.org/ws/2004/08/eventing/DeliveryModes/Push`, R3009). If it does not understand a `Subscribe` message's `NotifyTo` or `EndTo` address, it MUST return a `wsa:DestinationUnreachable` SOAP Fault (R3017, R3018) with that address in the Fault Detail (R5003).

### Security and Appendix B constants

- **§ 6.3, § 6.5–6.6 Security.** For secure Devices: if a physical transport address is used as EPR `[address]`, it MUST be HTTPS (R5009), and a DEVICE MUST NOT advertise HTTP scheme addresses in WS-Discovery `xAddrs` (R5012). A DEVICE MUST NOT send a Probe Match or Resolve Match in response to a multicast Probe/Resolve from outside the local subnet (R4032, R4036), and a CLIENT MUST discard Probe Match / Resolve Match envelopes received `MATCH_TIMEOUT` or more after the last request (R4065, R4066). All secure Description, Control, and Eventing traffic MUST use a TLS/SSL Secure Channel (R4057), and a DEVICE MUST support HTTP Probe over a Secure Channel (R4072).
- **Appendix B Constants (superseding WS-Discovery 1.1 and SOAP-over-UDP 1.1 defaults for DPWS).**
  - `APP_MAX_DELAY`: `2,500 ms`
  - `DISCOVERY_PORT`: `3702`
  - `MATCH_TIMEOUT`: `10 s`
  - `MAX_ENVELOPE_SIZE`: `32,767 octets`
  - `MAX_UDP_ENVELOPE_SIZE`: `4,096 octets`
  - `MAX_FIELD_SIZE`: `256 Unicode characters`
  - `MAX_URI_SIZE`: `2,048 octets`
  - `MULTICAST_UDP_REPEAT`: `1`, `UNICAST_UDP_REPEAT`: `1`, `UDP_MIN_DELAY`: `50 ms`, `UDP_MAX_DELAY`: `250 ms`, `UDP_UPPER_DELAY`: `450 ms`.

## SOAP-over-UDP 1.1

Source: https://docs.oasis-open.org/ws-dd/soapoverudp/1.1/os/wsdd-soapoverudp-1.1-spec-os.html

- **§ 2.1 Source Address and Port.** The source address MUST be supplied at the IP packet level and MUST be the sender's IPv4 or IPv6 address; receivers SHOULD reject packets with inappropriate source addresses.
- **§ 2.2 Data Octets.** The UDP payload MUST contain a SOAP 1.1 or SOAP 1.2 envelope, MUST fit within a single UDP datagram (overall datagram `< 65,536` octets), and MUST use WS-Addressing mechanisms.
- **§ 3 Message Patterns.** Supports unicast one-way, multicast one-way, unicast request / unicast response, and multicast request / unicast response. SOAP messages transmitted over UDP MUST have a WS-Addressing `[message id]` property.
- **§ 3.2.1 Anonymous `[reply endpoint]`.** The implied value of `[reply endpoint]` over UDP is `http://www.w3.org/2005/08/addressing/anonymous`, meaning replies are sent to the UDP source address and source port of the request.
- **§ 3.3 Multicast.** The response in a request-response message pattern MUST NOT be multicast. The destination IP address of a multicast message MUST be a multicast group. Multicast datagrams SHOULD be scoped to the administrative system; when IPv4 TTL or IPv6 hop-limit is used, setting it to `1` is RECOMMENDED.
- **§ 3.4 Retransmission.** Retransmissions SHOULD use exponential back-off and spreading (non-normative Appendix A defines `UNICAST_UDP_REPEAT=1`, `MULTICAST_UDP_REPEAT=2`, `UDP_MIN_DELAY=50 ms`, `UDP_MAX_DELAY=250 ms`, `UDP_UPPER_DELAY=500 ms`). For every retransmission of a message, `[message id]` MUST remain the same.
- **§ 4 Message Encoding.** Receivers SHOULD use Appendix F of XML 1.0 to determine XML encoding.
- **§ 5.1–5.2 URI Scheme.** Uses `soap.udp://<host>:<port>[/<rel_path>][?<query>]` (RFC 3986 syntax); resolution resolves `<host>` to an IP address and sends SOAP-over-UDP messages to `<port>`.
- **§ 6–7 Security Considerations and Conformance.** Recipients SHOULD verify sender authorization for source/response locations, accept messages only from trusted sources, and MAY reject UDP messages carrying a non-anonymous `[reply endpoint]` to prevent DDoS. Conformant implementations MUST satisfy all MUST/REQUIRED requirements.
