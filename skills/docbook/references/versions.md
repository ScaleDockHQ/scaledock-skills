# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, or upgrading between DocBook 5.x releases. Sources: the OASIS Standard texts listed in [Sources](../SKILL.md#sources), checked 2026-12-10.

## Version lines

| Id            | Line        | Status    | Revision                   | Posture | Summary                                                                               |
| ------------- | ----------- | --------- | -------------------------- | ------- | ------------------------------------------------------------------------------------- |
| `docbook-5.2` | DocBook 5.2 | current   | OASIS Standard, 2024-02-06 |         | Default target; adds synopsis elements, `danger`, `formalgroup`, `meta`, and `*xi`.   |
| `docbook-5.1` | DocBook 5.1 | supported | OASIS Standard, 2016-11-22 |         | Introduces Assemblies for topic-based authoring, ITS 2.0 (`dbits`), and RDFa Lite.    |
| `docbook-5.0` | DocBook 5.0 | legacy    | OASIS Standard, 2009-11-01 |         | First RELAX NG + Schematron rewrite; superseded by 5.1 and 5.2. Upgrade from it only. |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `docbook-5.2` (DocBook 5.2).
- Drop to `docbook-5.1` (DocBook 5.1) only for a named consumer or toolchain that does not yet accept DocBook 5.2 schemas.
- Treat `docbook-5.0` (DocBook 5.0) documents as read-only inputs to an upgrade.

## What changed

### DocBook 5.2 (`docbook-5.2`)

Per DocBook 5.2 § 1.1 and § 2:

- Added programming-language synopsis elements: `enumsynopsis`, `macrosynopsis`, `packagesynopsis`, `typedefsynopsis`, and `unionsynopsis`.
- Added the `danger` admonition element.
- Added the `formalgroup` element to support subfigures and grouped formal objects.
- Added transclusion fixup attributes.
- Added the `class` attribute on `section` et al. to support legal sections.
- Added the `meta` element inside `info`.
- Added XInclude-enabled schema variants `assemblyxi.rng` and `dbitsxi.rng` alongside `docbook.rng`, `docbookxi.rng`, `assembly.rng`, and `dbits.rng`.
- Updated the informative DTD public identifier to `-//OASIS//DTD DocBook V5.2//EN//XML` (§ 2.4).
- Adopted ISO/IEC Directives, Part 2 Clause 7 key words (`shall`, `should`, `may`, `can`).

### DocBook 5.1 (`docbook-5.1`)

Per DocBook 5.1 § 1.1, § 2.1, § 4, and Appendix B:

- Introduced **DocBook Assemblies** (`assembly.rnc` / `assembly.sch`) and `topic` elements for topic-oriented authoring (Appendix B.1.1).
- Added the **DocBook + ITS 2.0** schema (`dbits.rnc`) conforming to W3C ITS 2.0 Conformance Type 1 (§ 4).
- Added **RDFa Lite** attributes directly to DocBook (Appendix B.3).
- Added the `result` element, `outputformat` effectivity attribute (removing `format` from `output`), CALS table accessibility attributes including `scope`, `link` inside `extendedlink`, and `dedication` inside `article` (Appendix B.4).
- Changed the Schematron namespace to the official ISO Schematron URI (Appendix B.4).
- Updated the informative DTD public identifier to `-//OASIS//DTD DocBook V5.1//EN//XML` (§ 3).

### DocBook 5.0 (`docbook-5.0`)

Per DocBook 5.0 § 2 and Appendix A:

- Rewrote DocBook as a native RELAX NG grammar with Schematron assertions (§ 2, § 2.12).
- Declared XML namespace `http://docbook.org/ns/docbook` and required `version` on the root element (§ 2.5).
- Unified `*info` elements into `info` (§ 2.3), enforced required titles (§ 2.4), separated HTML and CALS table models (§ 2.7), introduced universal linking (`linkend` and `xlink:href`, removing `ulink`, § 2.9), simplified ToC markup (`toc`/`tocdiv`/`tocentry`, § 2.11), and registered MIME media type `application/docbook+xml` (Appendix A).

## Upgrading

### 5.0 to 5.1

1. Update the root `version` attribute from `5.0` to `5.1` (and informative DTD public identifier to `-//OASIS//DTD DocBook V5.1//EN//XML` if present).
2. Switch schema references and XML catalogs to the DocBook 5.1 RELAX NG (`docbook.rnc`, `assembly.rnc`, `dbits.rnc`, `docbookxi.rnc`) and ISO Schematron (`*.sch`) artifacts (§ 2.1).
3. Check for tighter 5.1 constraints introduced in Appendix B.4 (for example, `indexterm` must not contain `secondary` without `primary`; `output/@format` was replaced by the `outputformat` effectivity attribute).
4. Validate against **both** the DocBook 5.1 RELAX NG grammar and Schematron assertions (§ 4).

### 5.1 to 5.2

1. Update the root `version` attribute from `5.1` to `5.2` (and informative DTD public identifier to `-//OASIS//DTD DocBook V5.2//EN//XML` if present, § 2.4).
2. Point XML catalogs and validators at the DocBook 5.2 RELAX NG (`rng/`), Schematron (`sch/`), `catalog.xml`, and NVDL artifacts (§ 2).
3. If using XInclude with assemblies or ITS 2.0, adopt the new `assemblyxi.rng` or `dbitsxi.rng` authoring schemas (§ 1.1, § 2.3) and continue resolving XInclude before final validation against the non-XInclude schema.
4. Validate against **both** the DocBook 5.2 RELAX NG grammar and Schematron assertions (§ 3).

### 5.0 to 5.2

Apply the 5.0 to 5.1 checks, set root `version="5.2"`, point catalogs at the 5.2 artifacts, and validate against both DocBook 5.2 RELAX NG and Schematron (§ 3).

## Preview

No preview line is listed. DocBook 5.2 (OASIS Standard, 2024-02-06) is the newest line this skill tracks.
