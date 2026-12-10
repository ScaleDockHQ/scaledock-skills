---
name: xmile
description: >-
  XMILE 1.0: author, parse and simulate System Dynamics models in OASIS XML Interchange Language for System Dynamics. Covers XMILE 1.0 (OASIS Standard, 14 December 2015). Use when authoring, validating, converting or simulating System Dynamics models, stock-and-flow diagrams or XMILE XML files. Triggers: XMILE, System Dynamics, stock and flow, OASIS XMILE.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# XMILE

XML Interchange Language for System Dynamics (XMILE) Version 1.0 is an OASIS Standard defining an open XML format and core equation language for sharing, interoperating, and simulating System Dynamics (SD) models. With this skill the agent authors, validates, parses, or simulates conformant XMILE 1.0 files and whole-models.

**Follow the workflow below step by step.** Every rule here comes from the pinned specification in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: XMILE File producer/validator or XMILE Simulator implementer (§ 7.1).
- Target version: XMILE 1.0 (default). See [`references/versions.md`](references/versions.md).
- Optional conformance profiles needed: conveyors, queues, arrays, submodels, macros (base, recursive, option-filter), event posters, model views, outputs, inputs, or annotations (§ 7.2, § 7.3).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS XMILE TC index for a newer revision or version line, and update the pins.

## Invariants

Every XMILE 1.0 implementation must meet these requirements from the specification:

1. **UTF-8 root wrapper and namespace** (§ 2, § 7.2.1): Every XMILE file MUST be encoded in UTF-8 and enclosed in `<xmile version="1.0" xmlns="http://docs.oasis-open.org/xmile/ns/XMILE/v1.0">`; both `version` and `xmlns` attributes are REQUIRED.
2. **Header and product metadata** (§ 2.2, § 7.2.1): Every XMILE file MUST include a `<header>` containing `<vendor>` and `<product version="…">` (product `version` is REQUIRED). `<created>` and `<modified>` MUST use ISO 8601 format, and `<uuid>` MUST use IETF RFC 4122 format.
3. **Declared optional capabilities** (§ 2.2.1, § 7.2.1): Any optional feature used in the file (conveyors, queues, arrays, submodels, macros, event posters, model views, outputs, inputs, annotations) MUST be declared under `<options>` in `<header>`, including required attributes (`maximum_dimensions` on `<uses_arrays>`, `recursive_macros` and `option_filters` on `<uses_macros>`).
4. **Simulation specifications** (§ 2.3, § 3.4, § 7.2.1): Every XMILE file MUST contain at least one `<sim_specs>` block (top-level or in the root `<model>`) with REQUIRED `<start>` and `<stop>` times (and time units). Base simulators MUST support Euler's method (`euler`, default) and Runge-Kutta 4 (`rk4`) (§ 3.4.1, § 7.3.1).
5. **Models, submodels and namespaces** (§ 2.1, § 4, § 7.2.1): A file MUST include at least one `<model>`. The root model SHALL be unnamed; all other models (submodels) MUST be uniquely named. Within `<model>`, child tags MUST appear in spec order ending with REQUIRED `<variables>`. Function/macro names and dimension names MUST be uniquely resolvable across the whole-model and cannot overlap variable names within a model.
6. **Core equation language and identifiers** (§ 3.1, § 3.2, § 3.3, § 7.2.1): Stocks MUST have an initial value or equation; flows and auxiliaries MUST be defined by algebraic expressions and/or graphical functions. Numeric constants MUST use US English decimal format. Identifiers SHALL NOT start with a digit or `$`, SHALL NOT start or end with `_` (unless quoted with `\"`, `\n`, `\\` escapes), and treat case insensitively (Unicode Collation Algorithm) and whitespace (` `, U+00A0, `\n`, `_`) equivalently.
7. **Behaviors and includes** (§ 2.6, § 2.11, § 7.2.1): Support for `<behavior>` (four-level cascade from entity to XMILE defaults) and `<includes>` is REQUIRED. Included files MUST be processed and merged into the whole-model environment before simulation, with primary-model `<model>`, `<macro>`, `<behavior>`, and `<style>` definitions taking priority on conflict (§ 2.11.3).
8. **Optional profile conformance** (§ 7.2.2–7.2.11, § 7.3.2–7.3.8): When opting into arrays, conveyors, queues, submodels, macros, event posters, views, outputs, inputs, or annotations, implement every REQUIRED element, attribute, and runtime rule for that conformance clause.

## Workflow

1. **Pick the version and conformance target.** Confirm XMILE 1.0 and identify whether the artifact targets Conformance Clause 1 (XMILE File), Conformance Clause 2 (XMILE Simulator), or both, plus any optional conformance profiles.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version (`XMILE 1.0`), conformance target(s), and optional profiles are recorded.
2. **Apply the normative requirements.** Walk the section-cited requirements in [`references/requirements.md`](references/requirements.md) for overall structure, namespaces, equation grammar, XML encoding, views/display objects, and conformance clauses.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable requirement for base conformance and each enabled optional profile is implemented or verified.
3. **Check cross-file merging and optional declarations.** Verify `<header><options>` lists every optional feature used, `<dimensions>` matches `<uses_arrays maximum_dimensions="…">`, and any `<includes>` resolve consistently.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Options, dimensions, namespaces, and include-merge rules have no conflicts.

## Verify before done

- [ ] Root element is `<xmile version="1.0" xmlns="http://docs.oasis-open.org/xmile/ns/XMILE/v1.0">` in UTF-8 (§ 2).
- [ ] `<header>` includes `<vendor>` and `<product version="…">`, and `<options>` declares every optional feature used (§ 2.2, § 2.2.1).
- [ ] At least one `<sim_specs>` with `<start>` and `<stop>` and at least one `<model>` (root unnamed, submodels named) with `<variables>` exist (§ 2.3, § 4, § 7.2.1).
- [ ] All identifiers, expressions, graphical functions, and optional profile elements satisfy [`references/requirements.md`](references/requirements.md) and § 7 conformance clauses.
- [ ] If implementing a simulator, Euler and RK4 integration and all § 3.5 built-in functions are supported (§ 7.3.1).

## Reference index

- **`references/versions.md`**: version line table, status, and upgrade notes for XMILE 1.0. Load for step 1.
- **`references/requirements.md`**: normative requirements extracted from OASIS XMILE Version 1.0 with section numbers across structure, equations, XML encoding, views, and conformance clauses. Load for steps 2 and 3.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [XML Interchange Language for System Dynamics (XMILE) Version 1.0](https://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html): OASIS Standard, Version 1.0 (14 December 2015), checked 2026-12-10.
