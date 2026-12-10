---
name: edxl
description: >-
  EDXL: OASIS emergency messaging (DE, SitRep, HAVE, TEP). Covers EDXL-DE 2.0, EDXL-SitRep 1.0, EDXL-HAVE 2.0, and EDXL-TEP 1.1. Use when routing emergency payloads, reporting incident situations, publishing hospital availability, or tracking emergency patients (use common-alerting-protocol for CAP). Triggers: EDXL, EDXL-DE, EDXL-SitRep, EDXL-HAVE, EDXL-TEP, OASIS emergency.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# EDXL

The OASIS Emergency Data Exchange Language (EDXL) suite standardizes XML messaging across emergency response and management organizations: EDXL-DE 2.0 routes payloads in a distribution envelope, EDXL-SitRep 1.0 reports incident situations, EDXL-HAVE 2.0 exchanges hospital and health-facility availability, and EDXL-TEP 1.1 tracks emergency patients across the care continuum. Public alerting via the Common Alerting Protocol (CAP) is covered separately by `common-alerting-protocol`.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: message producer, message consumer, or distribution router.
- Target family and version: EDXL-DE 2.0 (default for routing envelopes), EDXL-SitRep 1.0 (default for situation reports), EDXL-HAVE 2.0 (default for hospital availability), or EDXL-TEP 1.1 (default for patient tracking). See [`references/versions.md`](references/versions.md).
- Revision: the pinned Committee Specification 02 revisions in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS Emergency Management TC index for a newer revision or version line, and update the pins.

## Invariants

1. **EDXL-DE 2.0 schema and namespace conformance** (EDXL-DE § 4). A conforming message is an XML 1.0 element in namespace `urn:oasis:names:tc:emergency:EDXL:DE:2.0` that validates against `EDXL-DE-v2.0.xsd` and satisfies every mandatory constraint in Section 3.
2. **EDXL-DE 2.0 content container exclusivity and confidentiality rollup** (EDXL-DE § 1.3.4, § 3.2.1, § 3.2.3–3.2.5). Each `<contentObject>` MUST contain exactly one of `<contentXML>` (with explicitly namespaced XML) or `<otherContent>` (containing `<contentData>`, `<uri>`, or both). If any `<contentObject>` carries `<confidentiality>`, `<combinedConfidentiality>` MUST be present at the envelope level.
3. **No empty required elements and explicit numeric UTC offsets** (EDXL-DE § 1.5; EDXL-SitRep § 3.2.1.3; EDXL-TEP § 1.4, § 3.4.1.3). `REQUIRED` means empty elements or null values are NOT allowed. In SitRep and TEP timestamps, alphabetic time zone designators such as `Z` MUST NOT be used; UTC MUST be written as `-00:00` or `+00:00`.
4. **XML Schema takes precedence over prose and diagrams** (EDXL-HAVE § 3; EDXL-TEP § 3, § 4). Where any discrepancy exists between the normative XML Schema and a model, diagram, table, or data dictionary entry, the normative XML Schema MUST/SHALL take precedence.
5. **EDXL-SitRep 1.0 report types and factual accuracy** (EDXL-SitRep § 3.4, § 4.2.1, § 4.6, § 5.3.1). Conforming messages use namespace `urn:oasis:names:tc:emergency:EDXL:SitRep:1.0:msg`, instantiate one of the five concrete report types (never the abstract `IReport` directly), carry `<forTimePeriod>` with both `<fromDateTime>` and `<toDateTime>`, and report fatality or responder status information as actual, never estimated.
6. **EDXL-HAVE 2.0 facility identification, coordinates, and bed semantics** (EDXL-HAVE § 4.1.1–4.1.3, § 5.2). Conforming messages use namespace `urn:oasis:names:tc:emergency:edxl:have:2.0`, carry an RFC 3066 `defaultLanguage`, give each facility a sender-unique identifier and `<wgs84Location>` with SRS `http://www.opengis.net/def/crs/EPSG/0/4326`, and use negative available-bed counts only when operating beyond normal capacity.
7. **EDXL-TEP 1.1 root element, namespace, and conditional transport rules** (EDXL-TEP § 3.4.1.2, § 4.2, § 4.6, § 5). Conforming messages begin with `<TEPMessage>` in namespace `urn:oasis:names:tc:emergency:edxl:tep:1.1`, validate against `edxl-tep-v1.1.xsd`, preserve `<SenderID>` in the routing layer, and require `unitNumber` whenever `providerKind` is `EMS`.

## Workflow

1. **Pick the EDXL family and version.** Choose EDXL-DE 2.0 for routing envelopes, EDXL-SitRep 1.0 for incident situation reports, EDXL-HAVE 2.0 for hospital availability, or EDXL-TEP 1.1 for patient tracking (or combine EDXL-DE 2.0 as the outer envelope carrying one or more of the others).
   -> [`references/versions.md`](references/versions.md)
   ✓ The target family, version line, and target namespace are recorded.
2. **Apply the normative requirements for the chosen family.** Walk the pinned requirements for the role (producer, consumer, or router) and enforce every applicable MUST/SHALL/REQUIRED rule, cardinality, and value-list constraint.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable requirement is implemented or explicitly marked out of scope for the role with its section number.
3. **Validate against the normative XML Schema and cross-field rules.** Confirm namespace declarations, non-empty required elements, numeric UTC offsets (`+00:00` or `-00:00`), and conditional dependencies (such as `<combinedConfidentiality>` in DE or `unitNumber` in TEP).
   -> [`references/requirements.md`](references/requirements.md)
   ✓ The XML instance validates against the OASIS schema and satisfies all section-level constraints.

## Verify before done

- [ ] Target namespace and root element match the pinned Committee Specification 02 text in [Sources](#sources).
- [ ] Every `REQUIRED` element is present with a non-empty value and valid cardinality.
- [ ] Every applicable requirement in [`references/requirements.md`](references/requirements.md) holds, including numeric UTC offsets (`+00:00`/`-00:00`) where mandated.
- [ ] When wrapping SitRep, HAVE, or TEP inside EDXL-DE 2.0, `<contentXML>` is explicitly namespaced and `<combinedConfidentiality>` is set if any `<contentObject>` carries `<confidentiality>`.

## Reference index

- **`references/versions.md`**: every EDXL family and version line (`edxl-de-2.0`, `edxl-sitrep-1.0`, `edxl-have-2.0`, `edxl-tep-1.1`), namespaces, and when to use each. Load for step 1.
- **`references/requirements.md`**: normative requirements and conformance clauses extracted from the four pinned OASIS specifications with section numbers. Load for steps 2 and 3.

## Related skills

- Public emergency alerting via OASIS Common Alerting Protocol (CAP) is covered separately: install `npx skills add ScaleDockHQ/scaledock-skills --skill common-alerting-protocol`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Emergency Data Exchange Language (EDXL) Distribution Element Version 2.0](https://docs.oasis-open.org/emergency/edxl-de/v2.0/cs02/edxl-de-v2.0-cs02.html): Committee Specification 02, 2.0 CS02 (2013-09-19), checked 2026-12-10.
- [Emergency Data Exchange Language Situation Reporting (EDXL-SitRep) Version 1.0](https://docs.oasis-open.org/emergency/edxl-sitrep/v1.0/cs02/edxl-sitrep-v1.0-cs02.html): Committee Specification 02, 1.0 CS02 (2016-10-06), checked 2026-12-10.
- [Emergency Data Exchange Language (EDXL) Hospital AVailability Exchange (HAVE) Version 2.0](https://docs.oasis-open.org/emergency/edxl-have/v2.0/cs02/edxl-have-v2.0-cs02.html): Committee Specification 02, 2.0 CS02 (2019-03-18), checked 2026-12-10.
- [Emergency Data Exchange Language (EDXL) Tracking of Emergency Patients (TEP) Version 1.1](https://docs.oasis-open.org/emergency/edxl-tep/v1.1/cs02/edxl-tep-v1.1-cs02.html): Committee Specification 02, 1.1 CS02 (2018-09-21), checked 2026-12-10.
