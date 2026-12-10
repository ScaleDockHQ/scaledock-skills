# Versions and upgrades

Read this when choosing target specifications in the OASIS AS4 stack, selecting a conformance profile, or checking pinned revisions. Sources: the specification text of each line, listed in [Sources](../SKILL.md#sources).

## Version lines

| Id              | Line                        | Status  | Revision                               | Posture | Publisher                         |
| --------------- | --------------------------- | ------- | -------------------------------------- | ------- | --------------------------------- |
| `as4-1.0`       | AS4 Profile 1.0             | current | OASIS Standard, 2013-01-23             |         | OASIS ebXML Messaging Services TC |
| `bdx-as4-1.0`   | AS4 Four-Corner Profile 1.0 | current | Committee Specification 01, 2021-11-12 |         | OASIS BDXR TC                     |
| `ebms-3.0-core` | ebMS 3.0 Core               | current | OASIS Standard, 2007-10-01             |         | OASIS ebXML Messaging Services TC |
| `cppa-3.0`      | CPPA 3.0                    | current | Committee Specification 01, 2020-09-24 |         | OASIS ebXML Core (ebCore) TC      |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- **ebMS 3.0 Core (`ebms-3.0-core`)**: Always the underlying messaging foundation for SOAP/MIME packaging, MEPs, `eb:Messaging` headers, P-Modes, and error codes.
- **AS4 Profile 1.0 (`as4-1.0`)**: Default profile of ebMS 3.0 Core for B2B document exchange. Choose `ebHandler` (§ 2.1) for full send/receive gateways, `Light Client` (§ 2.2) for lightweight endpoints, or `Minimal Client` (§ 2.3) for send-only/minimal clients.
- **AS4 Four-Corner Profile 1.0 (`bdx-as4-1.0`)**: Apply on top of AS4 Profile 1.0 when operating Access Points (Corner 2 and Corner 3) in a four-corner network with SMP discovery.
- **CPPA 3.0 (`cppa-3.0`)**: Use when describing party messaging capabilities in a CPP, forming a CPA by unifying two CPPs, or expressing delegation channels for ebMS 3.0 / AS4 exchanges.

## What changed

### AS4 Profile 1.0

- Publisher status on 2026-12-10: OASIS Standard (2013-01-23).
- Pinned text: https://docs.oasis-open.org/ebxml-msg/ebms/v3.0/profiles/AS4-profile/v1.0/os/AS4-profile-v1.0-os.html
- Profiles ebMS 3.0 Core with simplified conformance profiles, gzip payload compression (§ 3.1), reception awareness and duplicate detection (§ 3.2), non-repudiation receipts (§ 3.4), and WS-Security X.509 signing/encryption rules (§ 5.1).

### AS4 Four-Corner Profile 1.0

- Publisher status on 2026-12-10: Committee Specification 01 (2021-11-12).
- Pinned text: https://docs.oasis-open.org/bdxr/bdx-as4/v1.0/cs01/bdx-as4-v1.0-cs01.html
- Constrains AS4 P-Mode parameters (§ 2.2) for four-corner Access Points, mandates SMP endpoint lookup (§ 2.2.11), synchronous signed non-repudiation receipts (§ 2.2.22–2.2.24), and synchronous HTTP error responses (§ 2.2.33).

### ebMS 3.0 Core

- Publisher status on 2026-12-10: OASIS Standard (2007-10-01).
- Pinned text: https://docs.oasis-open.org/ebxml-msg/ebms/v3.0/core/os/ebms_core-3.0-spec-os.html
- Defines the ebMS 3.0 messaging model, MEPs (§ 2.2), Message Partition Channels and pulling (§ 3), Processing Modes (§ 4), SOAP/MIME message packaging (§ 5), and error handling (§ 6).

### CPPA 3.0

- Publisher status on 2026-12-10: Committee Specification 01 (2020-09-24).
- Pinned text: https://docs.oasis-open.org/ebcore/cppa/v3.0/cs01/cppa-v3.0-cs01.html
- Modernizes ebXML CPP/CPA to support ebMS 3.0, AS4, delegation channels (§ 2.2.8), trust anchors (§ 3.4.20), and deterministic CPA formation from two CPPs (§ 3).

## Upgrading

There are no older legacy lines tracked in this skill. All four specification families are pinned at their current OASIS publications.

## Preview

No preview line is listed. The pinned current texts are the newest publications tracked by this skill.
