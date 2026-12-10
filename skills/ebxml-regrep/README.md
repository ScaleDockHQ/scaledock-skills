# ebxml-regrep

An agent skill for OASIS ebXML RegRep Version 4.0 (Overview, ebRIM, ebRS) and the companion ebXML Messaging Protocol Binding for RegRep Version 1.0.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill ebxml-regrep
```

Then ask your agent to design ebRIM metadata, implement RegRep QueryManager or LifecycleManager services, or bind RegRep 4.0 to REST, SOAP, or ebMS3/AS4.

## What it covers

- OASIS ebXML RegRep 4.0 Part 0 (Overview, namespaces, `RegistryLite` and `RegistryFull` conformance profiles).
- OASIS ebXML RegRep 4.0 Part 1 (ebRIM: `RegistryObject`, `ExtrinsicObject`, `Slot`, `Association`, `ClassificationScheme`, `ClassificationNode`, `RegistryPackage`, versioning, and references).
- OASIS ebXML RegRep 4.0 Part 2 (ebRS: `QueryManager`, `LifecycleManager`, `Validator`, `Cataloger`, subscriptions/notifications, federations, security, REST binding, and SOAP binding).
- ebXML Messaging Protocol Binding for RegRep 1.0 (MEPs, `eb:CollaborationInfo`, `ExceptionResponse`, dual-layer correlation, and SOAP-with-Attachments packaging for ebMS 3.0, AS4, and ebMS 2.0).

## Versions

| Line                                            | Status                |
| ----------------------------------------------- | --------------------- |
| OASIS ebXML RegRep 4.0                          | current               |
| OASIS ebXML RegRep 3.0                          | legacy (upgrade from) |
| ebXML Messaging Protocol Binding for RegRep 1.0 | current               |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [OASIS ebXML RegRep Version 4.0 Part 0: Overview Document](https://docs.oasis-open.org/regrep/regrep-core/v4.0/os/regrep-core-overview-v4.0-os.html): OASIS Standard, 25 January 2012.
- [OASIS ebXML RegRep Version 4.0 Part 1: Registry Information Model (ebRIM)](https://docs.oasis-open.org/regrep/regrep-core/v4.0/os/regrep-core-rim-v4.0-os.html): OASIS Standard, 25 January 2012.
- [OASIS ebXML RegRep Version 4.0 Part 2: Services and Protocols (ebRS)](https://docs.oasis-open.org/regrep/regrep-core/v4.0/os/regrep-core-rs-v4.0-os.html): OASIS Standard, 25 January 2012.
- [ebXML Messaging Protocol Binding for RegRep Version 1.0](https://docs.oasis-open.org/ebcore/ebrr-ebms/v1.0/cs01/ebrr-ebms-v1.0-cs01.html): Committee Specification 01, 09 March 2021.

## License

MIT
