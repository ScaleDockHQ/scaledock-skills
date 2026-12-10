# niem

An agent skill for the OASIS NIEMOpen specifications: NIEM Naming and Design Rules (NDR) 6.0, NIEM Model 6.0, and Conformance Targets Attribute Specification (CTAS) 3.0.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill niem
```

Then ask the agent to design, subset, extend, or validate NIEM schemas, CMF models, XML or JSON-LD messages, and conformance target assertions.

## What it covers

- Naming, namespace, XSD profile, schema document set, XML message, and JSON-LD message rules from NIEM NDR 6.0.
- NIEM Model 6.0 namespace organization (Core, Domains, Codes, Adapters, Auxiliary, External, Utility) and model conformance conditions.
- Conformance target attribute syntax, effective attribute resolution, and IRI claim semantics from CTAS 3.0.

## Versions

| Line           | Status  |
| -------------- | ------- |
| NIEM NDR 6.0   | current |
| NIEM Model 6.0 | current |
| CTAS 3.0       | current |

`references/versions.md` says which line to use and summarizes what changed in NIEM 6.0.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [NIEM Naming and Design Rules (NDR) Version 6.0](https://docs.oasis-open.org/niemopen/ndr/v6.0/os/niem-ndr-v6.0-os.html): OASIS Standard, Version 6.0 (05 December 2025).
- [NIEM Model Version 6.0](https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/niem-model-v6.0-ps02.html): OASIS Project Specification 02, Version 6.0 PS02 (10 March 2025).
- [Conformance Targets Attribute Specification (CTAS) Version 3.0](https://docs.oasis-open.org/niemopen/ctas/v3.0/ps01/ctas-v3.0-ps01.html): OASIS Project Specification 01, Version 3.0 PS01 (22 February 2023).

## License

MIT
