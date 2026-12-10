# as4

An agent skill for the OASIS AS4, ebMS 3.0 Core, Four-Corner AS4 (BDX-AS4), and CPPA 3.0 specifications.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill as4
```

Then ask the agent to implement, configure, or validate AS4 Access Points, ebMS 3.0 Message Service Handlers, P-Modes, or CPPA 3.0 profiles and agreements.

## What it covers

- AS4 Profile 1.0 conformance profiles (`ebHandler`, `Light Client`, `Minimal Client`), compression, reception awareness, duplicate detection, and WS-Security signing and encryption.
- AS4 Four-Corner Profile 1.0 (BDX-AS4) P-Mode parameters, SMP endpoint discovery, synchronous signed non-repudiation receipts, and synchronous error reporting.
- ebMS 3.0 Core messaging model, MEPs (One-Way/Push, One-Way/Pull, Two-Way/Sync), `eb:Messaging` header packaging, message unit bundling, and error reporting.
- CPPA 3.0 Collaboration Protocol Profiles (CPPs), Agreements (CPAs), delegation channels, and default CPA formation rules.

## Versions

| Line                        | Status  |
| --------------------------- | ------- |
| AS4 Profile 1.0             | current |
| AS4 Four-Corner Profile 1.0 | current |
| ebMS 3.0 Core               | current |
| CPPA 3.0                    | current |

`references/versions.md` explains how the four specification lines fit together and which one to target.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [AS4 Profile of ebMS 3.0 Version 1.0](https://docs.oasis-open.org/ebxml-msg/ebms/v3.0/profiles/AS4-profile/v1.0/os/AS4-profile-v1.0-os.html): OASIS Standard, 2013-01-23.
- [AS4 Interoperability Profile for Four-Corner Networks Version 1.0](https://docs.oasis-open.org/bdxr/bdx-as4/v1.0/cs01/bdx-as4-v1.0-cs01.html): Committee Specification 01, 2021-11-12.
- [OASIS ebXML Messaging Services Version 3.0: Part 1, Core Features](https://docs.oasis-open.org/ebxml-msg/ebms/v3.0/core/os/ebms_core-3.0-spec-os.html): OASIS Standard, 2007-10-01.
- [Collaboration Protocol Profile and Agreement Version 3.0](https://docs.oasis-open.org/ebcore/cppa/v3.0/cs01/cppa-v3.0-cs01.html): Committee Specification 01, 2020-09-24.

## License

MIT
