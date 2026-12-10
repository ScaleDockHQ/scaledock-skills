# electronic-court-filing

An agent skill for the OASIS LegalXML Electronic Court Filing (ECF) specification family, including MDE operations, NIEM-based XML filing messages, court policy, and the Web Services Service Interaction Profile.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill electronic-court-filing
```

Then ask your agent to implement, validate, or upgrade an ECF MDE service, filing message, court policy, or SOAP/MTOM Web Services SIP binding.

## What it covers

- ECF 5.01 six-MDE architecture (`Filing Assembly`, `Filing Review`, `Court Record`, `Court Policy`, `Court Scheduling`, and `Service` MDEs), NIEM 4.0 case augmentations, Genericode code lists, error handling, identifiers, and clerk review rules.
- ECF Web Services Service Interaction Profile (SIP) 5.01: SOAP 1.1 over HTTP 1.1 with MTOM/XOP, MDE and operation addressing, MIME attachment delimiters, WS-I BSP 1.1 / WS-RM 1.1, and normative WSDL imports.
- ECF 4.1 (supported NIEM 2.x line) and upgrade guidance from legacy ECF 4.01 Plus Errata 02.

## Versions

| Line                      | Status                |
| ------------------------- | --------------------- |
| ECF 5.01                  | current               |
| ECF Web Services SIP 5.01 | current               |
| ECF 4.1                   | supported             |
| ECF 4.01 Plus Errata 02   | legacy (upgrade from) |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Electronic Court Filing Version 5.01](https://docs.oasis-open.org/legalxml-courtfiling/ecf/v5.01/cs01/ecf-v5.01-cs01.html): Committee Specification 01, 29 Sep 2023.
- [Electronic Court Filing Web Services Service Interaction Profile Version 5.01](https://docs.oasis-open.org/legalxml-courtfiling/ecf-webservices/v5.01/cs01/ecf-webservices-v5.01-cs01.html): Committee Specification 01, 29 Sep 2023.
- [Electronic Court Filing Version 4.1](https://docs.oasis-open.org/legalxml-courtfiling/ecf/v4.1/cs01/ecf-v4.1-cs01.html): Committee Specification 01, 29 Sep 2023.
- [Electronic Court Filing Version 4.01 Plus Errata 02](https://docs.oasis-open.org/legalxml-courtfiling/specs/ecf/v4.01/ecf-v4.01-spec/errata02/os/ecf-v4.01-spec-errata02-os-complete.html): OASIS Standard incorporating Approved Errata 02, 07 Jul 2015.

## License

MIT
