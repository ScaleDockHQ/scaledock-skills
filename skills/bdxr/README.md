# bdxr

An agent skill for the OASIS Business Document Exchange (BDXR) specification family: SMP 2.0, SMP 1.0, BDXL 1.0, and XHE 1.0.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill bdxr
```

Then ask the agent to implement or review BDXL DNS U-NAPTR discovery, SMP REST metadata publishing or lookup, or XHE XML headers and envelopes.

## What it covers

- BDXL 1.0 dynamic discovery using DNS U-NAPTR records (`Meta:SMP`, `Meta:CPPA`, `Register:SMP`, `Register:CPPA`).
- SMP 2.0 and SMP 1.0 REST bindings, identifier encoding, data models, redirects, extensions, and enveloped XML signatures.
- XHE 1.0 standalone envelopes and embedded headers, payload rules, XML namespaces, and digital signatures.
- The version lines in the table below, pinned to the revisions in `metadata.json`.

## Versions

| Line     | Status    |
| -------- | --------- |
| SMP 2.0  | current   |
| SMP 1.0  | supported |
| BDXL 1.0 | current   |
| XHE 1.0  | current   |

`references/versions.md` says which line to use and how to upgrade between SMP 1.0 and SMP 2.0.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Service Metadata Publishing (SMP) Version 2.0](https://docs.oasis-open.org/bdxr/bdx-smp/v2.0/os/bdx-smp-v2.0-os.html): OASIS Standard, OASIS Standard (14 February 2021).
- [Service Metadata Publishing (SMP) Version 1.0](https://docs.oasis-open.org/bdxr/bdx-smp/v1.0/os/bdx-smp-v1.0-os.html): OASIS Standard, OASIS Standard (01 August 2017).
- [Business Document Metadata Service Location Version 1.0](https://docs.oasis-open.org/bdxr/BDX-Location/v1.0/os/BDX-Location-v1.0-os.html): OASIS Standard, OASIS Standard (01 August 2017).
- [Exchange Header Envelope (XHE) Version 1.0](https://docs.oasis-open.org/bdxr/xhe/v1.0/os/xhe-v1.0-os-oasis.html): OASIS Standard, OASIS Standard (25 April 2021).

## License

MIT
