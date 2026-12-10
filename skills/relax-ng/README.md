# relax-ng

An agent skill for the OASIS RELAX NG specifications: XML syntax and validation model, Compact Syntax, and DTD Compatibility.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill relax-ng
```

Then ask the agent to author, translate, or validate a RELAX NG schema.

## What it covers

- RELAX NG 1.0 data model, XML full syntax, simplification rules, semantics, simple-syntax restrictions, and validator conformance.
- RELAX NG Compact Syntax 1.0 grammar, lexical stages, declarations, annotations, formal constraints, and XML translation conformance.
- RELAX NG DTD Compatibility 1.0 `a:defaultValue`, `ID`/`IDREF`/`IDREFS` datatypes and soundness, and `a:documentation` rules.

## Versions

| Line                           | Status  |
| ------------------------------ | ------- |
| RELAX NG 1.0                   | current |
| RELAX NG Compact Syntax 1.0    | current |
| RELAX NG DTD Compatibility 1.0 | current |

`references/versions.md` says which line to use and how the three specifications relate.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [RELAX NG Specification](https://www.oasis-open.org/committees/relax-ng/spec-20011203.html): OASIS Committee Specification, 3 December 2001.
- [RELAX NG Compact Syntax](https://www.oasis-open.org/committees/relax-ng/compact-20021121.html): OASIS Committee Specification, 21 November 2002.
- [RELAX NG DTD Compatibility](https://www.oasis-open.org/committees/relax-ng/compatibility-20011203.html): OASIS Committee Specification, 3 December 2001.

## License

MIT
