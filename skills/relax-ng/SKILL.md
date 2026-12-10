---
name: relax-ng
description: >-
  RELAX NG 1.0: validate XML with XML and Compact Syntax. Covers RELAX NG 1.0, RELAX NG Compact Syntax 1.0, RELAX NG DTD Compatibility 1.0. Use when authoring, translating, or validating RELAX NG (.rng / .rnc) schemas or DTD Compatibility annotations and datatypes. Triggers: RELAX NG, RNG, RNC, RelaxNG, XML schema validation.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# RELAX NG

RELAX NG is a schema language for XML published by the OASIS RELAX NG Technical Committee, comprising the XML syntax and validation model (RELAX NG 1.0), the non-XML compact notation (RELAX NG Compact Syntax 1.0), and DTD Compatibility annotations and datatypes (RELAX NG DTD Compatibility 1.0). With this skill the agent authors, translates, and checks RELAX NG schemas and validates XML instances against them.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: schema author, XML/compact translator, validator implementer, or DTD Compatibility processor.
- Target version: RELAX NG 1.0 (default); RELAX NG Compact Syntax 1.0 (default for `.rnc`); RELAX NG DTD Compatibility 1.0 (default when using default values, `ID`/`IDREF`/`IDREFS`, or `a:documentation`). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first and check the OASIS RELAX NG TC index for newer revisions or errata.

## Invariants

1. **XML 1.0 and Namespaces well-formedness** (RELAX NG 1.0 § 2). Both schemas and instances must be well-formed XML 1.0 conforming to XML Namespaces, evaluated on the infoset with `[all declarations processed]` true and no unexpanded entity references.
2. **Schema namespace and `datatypeLibrary` URI** (RELAX NG 1.0 § 3). All RELAX NG elements use `http://relaxng.org/ns/structure/1.0`. `datatypeLibrary` must be an absolute `anyURI` with no fragment identifier, or the empty string (the built-in library of `string` and `token`, § 6.2.9).
3. **Simplification order and constraints** (RELAX NG 1.0 § 4). Simplification rules § 4.1–§ 4.21 apply sequentially at the data model level; `externalRef` (§ 4.6), `include` (§ 4.7), and non-element `ref` expansion (§ 4.19) must not loop; `combine` on `define` or `start` allows at most one uncombined declaration and never mixes `choice` and `interleave` (§ 4.17); `xmlns` and `http://www.w3.org/2000/xmlns` are forbidden as attribute names (§ 4.16).
4. **Prohibited paths and content-type rules** (RELAX NG 1.0 § 7.1, § 7.2). After simplification, schemas must not match any prohibited path (such as `attribute//ref`, `attribute//attribute`, `list//interleave`, `start//empty`), and every element content pattern must have a valid content-type (`empty`, `complex`, or `simple`), prohibiting grouping or interleaving simple content with child-matching patterns outside `list`.
5. **No duplicate attributes or overlapping interleave** (RELAX NG 1.0 § 7.3, § 7.4). Attribute name classes in a `group` or `interleave` must be disjoint; attributes with `anyName` or `nsName` must be inside `oneOrMore`; `interleave` operands must not share element names or both contain `text`.
6. **Compact Syntax explicit grouping and translation** (RELAX NG Compact Syntax 1.0 § 2, § 6, App. A.1). There is no operator precedence among `|`, `&`, `,`, and `-` — parentheses are required when mixing them. A correct compact schema must satisfy the BNF, all formal constraints, and translate to a correct RELAX NG 1.0 schema.
7. **DTD Compatibility separation and restrictions** (RELAX NG DTD Compatibility 1.0 § 2, § 3, § 4, § 5). Compatibility and soundness are independent of RELAX NG correctness and validity. `a:defaultValue` requires fixed `name` children, a `choice` ancestor with `empty`, context-independent datatypes, and matching defaults across competing definitions (§ 3); `ID`/`IDREF`/`IDREFS` datatypes require an `attribute` parent with fixed element/attribute `name` children and consistent ID-types across competing attributes (§ 4).

## Workflow

1. **Pick the version and syntax.** Confirm whether the deliverable uses RELAX NG 1.0 XML syntax (`.rng`), RELAX NG Compact Syntax 1.0 (`.rnc`), and whether RELAX NG DTD Compatibility 1.0 features are needed.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target specification lines and role are recorded.
2. **Apply the pinned requirements.** Walk the applicable sections in [`references/requirements.md`](references/requirements.md) for the chosen syntax, simplification/restriction rules, and optional DTD Compatibility features.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable rule is satisfied and cited by section.
3. **Check restrictions and conformance.** Verify simplification constraints (§ 4.16–§ 4.19), simple-syntax restrictions (§ 7.1–§ 7.4), Compact Syntax formal constraints (App. A.1), and DTD Compatibility conditions (§ 3–§ 5) as applicable.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ No prohibited paths, illegal content-types, duplicate attributes, or compatibility violations remain.

## Verify before done

- [ ] Schema elements use `http://relaxng.org/ns/structure/1.0` (XML syntax) or translate cleanly to it (Compact Syntax).
- [ ] All simplification constraints (RELAX NG 1.0 § 4) and simple-syntax restrictions (§ 7.1–§ 7.4) hold.
- [ ] In Compact Syntax, mixed `|`, `&`, `,`, and `-` operators are explicitly parenthesized and declaration constraints (App. A.1) hold.
- [ ] Any `a:defaultValue`, `ID`/`IDREF`/`IDREFS`, or `a:documentation` usage satisfies RELAX NG DTD Compatibility 1.0 § 3–§ 5 and uses `http://relaxng.org/ns/compatibility/annotations/1.0` and/or `http://relaxng.org/ns/compatibility/datatypes/1.0`.
- [ ] Every rule applied traces back to a pinned source in [Sources](#sources).

## Reference index

- **`references/versions.md`**: version lines, families, publisher statuses, and selection rules. Load for step 1.
- **`references/requirements.md`**: normative rules, simplification constraints, restrictions, lexical/translation rules, and DTD Compatibility requirements with section numbers. Load for steps 2 and 3.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [RELAX NG Specification](https://www.oasis-open.org/committees/relax-ng/spec-20011203.html): OASIS Committee Specification, 3 December 2001, checked 2026-12-10.
- [RELAX NG Compact Syntax](https://www.oasis-open.org/committees/relax-ng/compact-20021121.html): OASIS Committee Specification, 21 November 2002, checked 2026-12-10.
- [RELAX NG DTD Compatibility](https://www.oasis-open.org/committees/relax-ng/compatibility-20011203.html): OASIS Committee Specification, 3 December 2001, checked 2026-12-10.
