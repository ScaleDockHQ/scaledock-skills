---
name: docbook
description: >-
  DocBook 5.2: author, validate, and assemble technical XML documents. Covers DocBook 5.2 (current), DocBook 5.1 (supported), and DocBook 5.0 (legacy). Use when authoring, validating, customizing, or upgrading DocBook XML documents, assemblies, ITS 2.0, or XInclude schemas. Triggers: DocBook, RELAX NG, Schematron, application/docbook+xml, http://docbook.org/ns/docbook.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# DocBook

DocBook is a general-purpose XML schema published by the OASIS DocBook Technical Committee for books, articles, and technical documentation (especially computer hardware and software). With this skill the agent authors, validates, customizes, assembles, and upgrades conformant DocBook XML documents and schemas.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: author, validator, schema customizer, or assembly/publishing processor.
- Target version: DocBook 5.2 (default). DocBook 5.1 is supported when a named consumer requires it. DocBook 5.0 is legacy: read it and upgrade from it, never author it. See [`references/versions.md`](references/versions.md).
- Schema profile: `docbook` (default), `assembly` (topic-based authoring), `dbits` (ITS 2.0), or the XInclude-enabled variants (`docbookxi`, `assemblyxi`, `dbitsxi`).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill, re-read every URL in [Sources](#sources) and check the OASIS DocBook TC index for a newer revision or version line.

## Invariants

1. **Normative dual validation** (DocBook 5.2 § 3; 5.1 § 4; 5.0 § 4). DocBook is normatively defined by both a RELAX NG grammar (ISO/IEC 19757-2) and a set of Schematron assertions (ISO/IEC 19757-3); a conformant document must be valid according to **both**. Do not rely on a RELAX NG validator that ignores Schematron rules.
2. **Machine-readable schemas prevail** (DocBook 5.2 front matter). In any discrepancy between the prose specification and the separate plain-text schema files (`rng/`, `sch/`, `catalog.xml`, NVDL), the machine-readable schema file prevails.
3. **DocBook XML namespace and root `version` attribute** (DocBook 5.1/5.0 Declared XML Namespace; 5.0 § 2.5, § 2.12). DocBook 5.x documents use the XML namespace `http://docbook.org/ns/docbook` and must declare the `version` attribute on the document root element (enforced via Schematron); descendant elements may carry `version` when mixing versions.
4. **Resolve XInclude before final conformance validation** (DocBook 5.2 § 2.3; 5.1 § 4). The XInclude-enabled schemas (`docbookxi`, `assemblyxi`, `dbitsxi`) allow `xi:include` during authoring, but to ensure full DocBook conformance the document should be processed to resolve all XInclude elements and then validated against the non-XInclude schema.
5. **Topic-based assembly output must be valid DocBook** (DocBook 5.2 § 2.1; 5.1 § 4, Appendix B.1.1). Topics (`topic`, `chapter`, `appendix`, `section`, etc.) combined via an `assembly` outline must produce a valid DocBook document when processed.
6. **ITS 2.0 namespace and conformance** (DocBook 5.2 § 2.2; 5.1 § 4). Use the `dbits` (or `dbitsxi` in 5.2) schema with namespace `http://www.w3.org/2005/11/its` to satisfy W3C ITS 2.0 Conformance Type 1.
7. **Core structural and table constraints** (DocBook 5.0 § 2.3–2.9). Use uniform `info` elements, include required titles on large structures (`article`, `book`, etc.), never mix HTML and CALS table models, use universal linking (`linkend` or `xlink:href`), and respect atomic XML Schema datatypes and attribute co-constraints.
8. **Media type and URI security** (DocBook 5.2 Appendix B; 5.0 Appendix A.1–A.2). Serve DocBook XML as `application/docbook+xml` with XML fragment identifier rules (RFC 3023 / RFC 7303), and account for RFC 2396 § 7 security considerations whenever elements reference arbitrary URIs.

## Workflow

1. **Pick the version and schema profile.** Default to DocBook 5.2 (`docbook`, `assembly`, `dbits`, or `*xi` for authoring). Drop to DocBook 5.1 only for a named consumer; treat DocBook 5.0 as legacy upgrade input only.
   -> [`references/versions.md`](references/versions.md)
   ✓ The target version and schema profile are recorded, and the target is not legacy.
2. **Apply the pinned requirements.** Walk the normative constraints in [`references/requirements.md`](references/requirements.md) for the target version and role (authoring, assembly, ITS 2.0, XInclude, customization, or validation).
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Document markup, namespace, root `version`, and profile rules match the pinned OASIS text.
3. **Validate against both RELAX NG and Schematron.** If authoring with XInclude (`docbookxi`, `assemblyxi`, `dbitsxi`), resolve XInclude elements first, then validate against the non-XInclude RELAX NG grammar and Schematron assertions.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Both RELAX NG grammar validation and Schematron assertion checks pass with zero errors.
4. **Upgrade** (only when asked). Follow the upgrade steps from DocBook 5.0 to 5.1 or 5.2 (or from 5.1 to 5.2) and re-validate against the target schemas.
   -> [`references/versions.md`](references/versions.md)
   ✓ The upgraded document declares the target `version`, validates against both RELAX NG and Schematron, and preserves semantics.

## Verify before done

- [ ] Document uses namespace `http://docbook.org/ns/docbook` and declares the target `version` attribute on the root element.
- [ ] Document validates against **both** the target RELAX NG grammar and Schematron assertions (after resolving XInclude if `*xi` was used).
- [ ] No legacy DocBook 5.0-only artifacts or deprecated 4.x elements are authored when targeting DocBook 5.2 or DocBook 5.1.
- [ ] Where an informative DTD public identifier is required, it matches `-//OASIS//DTD DocBook V5.2//EN//XML` (or `V5.1` for 5.1).

## Reference index

- **`references/versions.md`**: DocBook 5.2, DocBook 5.1, and DocBook 5.0 version lines, status, schema changes, and upgrade steps. Load for steps 1 and 4.
- **`references/requirements.md`**: Normative requirements, schema profiles, identification, conformance, customization, and media type rules extracted from the pinned OASIS texts. Load for steps 2 and 3.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [The DocBook Schema Version 5.2](https://docs.oasis-open.org/docbook/docbook/v5.2/os/docbook-v5.2-os.html): OASIS Standard, 06 February 2024, checked 2026-12-10.
- [DocBook Version 5.1](https://docs.oasis-open.org/docbook/docbook/v5.1/os/docbook-v5.1-os.html): OASIS Standard, 22 November 2016, checked 2026-12-10.
- [The DocBook Schema Version 5.0](https://docs.oasis-open.org/docbook/specs/docbook-5.0-spec-os.html): OASIS Standard, 01 November 2009, checked 2026-12-10.
