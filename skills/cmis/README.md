# cmis

An agent skill for the OASIS Content Management Interoperability Services (CMIS) specification: domain model, services, query language, and AtomPub, Web Services, and Browser (JSON) bindings.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill cmis
```

Then ask your agent to implement, consume, or review a CMIS 1.1 repository or client, or upgrade from CMIS 1.0.

## What it covers

- CMIS 1.1 domain model (six base object types, secondary types, type mutability, versioning, ACLs, change log, retentions and holds) and SQL-92 query subset
- CMIS services and all three protocol bindings: AtomPub, Web Services (SOAP/MTOM), and Browser (JSON/HTML forms)
- Version selection and upgrades from CMIS 1.0 to CMIS 1.1

## Versions

| Line     | Status                |
| -------- | --------------------- |
| CMIS 1.1 | current               |
| CMIS 1.0 | legacy (upgrade from) |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [CMIS 1.1 Plus Errata 01](https://docs.oasis-open.org/cmis/CMIS/v1.1/errata01/os/CMIS-v1.1-errata01-os-complete.html): OASIS Standard Incorporating Approved Errata 01, 1.1 Plus Errata 01 (2015-09-19).
- [CMIS 1.1](https://docs.oasis-open.org/cmis/CMIS/v1.1/os/CMIS-v1.1-os.html): OASIS Standard, 1.1 (2013-05-23).
- [CMIS 1.0](https://docs.oasis-open.org/cmis/CMIS/v1.0/os/cmis-spec-v1.0.html): OASIS Standard, 1.0 (2010-05-01).

## License

MIT
