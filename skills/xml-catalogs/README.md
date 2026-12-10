# xml-catalogs

An agent skill for OASIS XML Catalogs: mapping XML external identifiers (public and system identifiers) and arbitrary URI references to alternate URI references.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill xml-catalogs
```

Then ask the agent to author, validate, or implement a resolver for OASIS XML Catalogs 1.1.

## What it covers

- Authoring and validating XML Catalog entry files (`urn:oasis:names:tc:entity:xmlns:xml:catalog`)
- External identifier resolution (`public`, `system`, `rewriteSystem`, `systemSuffix`, `delegatePublic`, `delegateSystem`) and `prefer` mode semantics
- URI resolution (`uri`, `rewriteURI`, `uriSuffix`, `delegateURI`) and `nextCatalog` chaining
- Public identifier and URI normalization, `urn:publicid:` unwrapping, `<?oasis-xml-catalog?>` processing instructions, and resource failure recovery
- The version lines in the table below, pinned to the revisions in `metadata.json`

## Versions

| Line             | Status                |
| ---------------- | --------------------- |
| XML Catalogs 1.1 | current               |
| XML Catalogs 1.0 | legacy (upgrade from) |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [XML Catalogs 1.1](https://groups.oasis-open.org/higherlogic/ws/public/download/14809/xml-catalogs.html): OASIS Standard, OASIS Standard V1.1 (2005-10-07).
- [XML Catalogs 1.0](https://www.oasis-open.org/committees/entity/spec-2001-08-06.html): OASIS Committee Specification, Committee Specification 1.0 (2001-08-06).

## License

MIT
