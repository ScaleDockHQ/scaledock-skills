# oasis-dss

An agent skill for the OASIS Digital Signature Service (DSS) specifications: remote creation and verification of XML and CMS digital signatures and timestamps, plus service metadata discovery.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill oasis-dss
```

Then ask your agent to implement, validate, review, or upgrade an OASIS DSS client, server, or metadata document.

## What it covers

- DSS Core 2.0 signing (`SignRequest`/`SignResponse`), verification (`VerifyRequest`/`VerifyResponse`), asynchronous polling (`PendingRequest`), XML and JSON syntaxes, and HTTP POST / SOAP 1.2 bindings.
- DSS Metadata 1.0 service metadata structures (`Provider`, `Protocol`, `Profile`, `Operation`, `Policy`) and `/.well-known/dss-info` discovery.
- DSS Core 1.0 (supported) interoperability and migration to DSS Core 2.0.

## Versions

| Line             | Status    |
| ---------------- | --------- |
| DSS Core 2.0     | current   |
| DSS Metadata 1.0 | current   |
| DSS Core 1.0     | supported |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Digital Signature Service Core Protocols, Elements, and Bindings Version 2.0](https://docs.oasis-open.org/dss-x/dss-core/v2.0/cs02/dss-core-v2.0-cs02.html): Committee Specification 02, 2.0 CS02 (2019-12-11).
- [Digital Signature Service Metadata Version 1.0](https://docs.oasis-open.org/dss-x/dss-md/v1.0/cs02/dss-md-v1.0-cs02.html): Committee Specification 02, 1.0 CS02 (2019-12-11).
- [Digital Signature Service Core Protocols, Elements, and Bindings Version 1.0](https://docs.oasis-open.org/dss/v1.0/oasis-dss-core-spec-v1.0-os.html): OASIS Standard, 1.0 OS (2007-04-11).

## License

MIT
