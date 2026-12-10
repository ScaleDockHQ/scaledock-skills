---
name: common-alerting-protocol
description: >-
  Common Alerting Protocol (CAP) 1.2: author, validate, and consume XML emergency alerts and public warnings. Covers CAP 1.2 (current) with upgrades from CAP 1.1 (legacy). Use when producing, validating, parsing, signing, or migrating CAP alert messages, public warning feeds, or emergency notification payloads. Triggers: CAP, Common Alerting Protocol, CAP 1.2, CAP 1.1, OASIS emergency alert, urn:oasis:names:tc:emergency:cap:1.2.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# Common Alerting Protocol (CAP)

The Common Alerting Protocol (CAP), published by the OASIS Emergency Management Technical Committee, defines an open XML (and ASN.1) message format for exchanging all-hazard emergency alerts and public warnings across warning systems and networks. With this skill the agent authors, validates, consumes, or upgrades conforming CAP alert messages.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: CAP V1.2 Message, CAP V1.2 Message Producer, or CAP V1.2 Message Consumer (§ 4.1).
- Target version: CAP 1.2 (default). CAP 1.1 is legacy: read it and upgrade from it, never author it. See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check `https://docs.oasis-open.org/emergency/cap/` for a newer revision or version line, and update the pins.

## Invariants

1. **XML namespace and root element** (§ 3.2.1, § 3.4). The root `<alert>` element MUST declare the CAP 1.2 namespace `urn:oasis:names:tc:emergency:cap:1.2` and follow the element sequence defined in `CAP-v1.2.xsd`.
2. **Schema and Section 3 conformance** (§ 4.2). An XML 1.0 document is a conforming CAP V1.2 Message if and only if it validates against `CAP-v1.2.xsd` AND every element content and attribute value meets all mandatory requirements in Section 3.
3. **Identifier and sender constraints** (§ 3.2.1). `<identifier>` (unique per sender) and `<sender>` (globally unique originator) are REQUIRED and MUST NOT include spaces, commas, or restricted XML characters (`<` and `&`).
4. **Strict DateTime format with numeric timezone** (§ 3.2.1, § 3.2.2, § 3.3.2). `<sent>`, `<effective>`, `<onset>`, and `<expires>` SHALL use `YYYY-MM-DDThh:mm:ssXzh:zm`. Alphabetic timezone designators such as `Z` MUST NOT be used; UTC MUST be represented as `-00:00`.
5. **Required `<alert>` and `<info>` enumerations** (§ 3.2.1, § 3.2.2). `<alert>` requires `<identifier>`, `<sender>`, `<sent>`, `<status>`, `<msgType>`, and `<scope>`. When `<scope>` is `"Private"`, `<addresses>` is REQUIRED (space-delimited, double-quoted if containing whitespace). Each `<info>` requires `<category>`, `<event>`, `<urgency>`, `<severity>`, and `<certainty>`.
6. **WGS 84 geometry and altitude pairing** (§ 1.5, § 3.2.4, § 3.3.1). Coordinates use unprojected WGS 84 (`EPSG:4326`) `latitude,longitude` pairs. A `<polygon>` MUST contain at least 4 coordinate pairs and its first and last pairs MUST be identical. `<ceiling>` MUST NOT be used except in combination with `<altitude>` (both in feet above mean sea level).
7. **One-way `<derefUri>` handling** (§ 3.2.3). `<derefUri>` (base64 resource content) MUST NOT be used unless all direct clients can process it; forwarders onto two-way networks MUST strip `<derefUri>` and SHOULD expose a retrievable `<uri>`.
8. **Enveloped XML Digital Signatures only** (§ 3.3.4.1). `<alert>` MAY carry an Enveloped Signature per `[XMLSIG]`; other XML signature mechanisms MUST NOT be used, and XML Digital Encryption is not permitted inside CAP 1.2 messages. Processors unable to verify a signature MUST NOT reject the message solely on that basis.
9. **Null-value tolerance** (§ 3.2). Unless explicitly constrained by the Data Dictionary or XML Schema, CAP elements MAY have null values; implementers MUST check for this condition wherever it could affect processing.

## Workflow

1. **Pick the version.** Target CAP 1.2 unless reading an existing CAP 1.1 message for upgrade. Never author CAP 1.1.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version is recorded as CAP 1.2.
2. **Apply normative requirements for the role.** Walk [`references/requirements.md`](references/requirements.md) for `<alert>`, `<info>`, `<resource>`, `<area>`, implementation notes, and Section 4 conformance targets (Message, Producer, or Consumer).
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable element rule, datatype constraint, and security requirement is satisfied.
3. **Upgrade from CAP 1.1** (only when asked). Follow the CAP 1.1 to CAP 1.2 upgrade checklist.
   -> [`references/versions.md`](references/versions.md)
   ✓ Namespace updated to `urn:oasis:names:tc:emergency:cap:1.2`, `<mimeType>` present on all `<resource>` blocks, `<altitude>`/`<ceiling>` are decimal values, no `<EncryptedData>` remains, and the result validates against `CAP-v1.2.xsd`.

## Verify before done

- [ ] XML 1.0 document validates against `https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2.xsd` (§ 4.2).
- [ ] All `<sent>`, `<effective>`, `<onset>`, and `<expires>` values match `YYYY-MM-DDThh:mm:ss[+-]hh:mm` with `-00:00` for UTC and no `Z` (§ 3.3.2).
- [ ] `<identifier>` and `<sender>` contain no spaces, commas, `<`, or `&` (§ 3.2.1).
- [ ] Every `<polygon>` has at least 4 coordinate pairs and closes on its first pair; `<ceiling>` appears only with `<altitude>` (§ 3.2.4).
- [ ] Every `<resource>` includes required `<resourceDesc>` and `<mimeType>` (§ 3.2.3).
- [ ] If signed, only an `[XMLSIG]` Enveloped Signature child of `<alert>` is used (§ 3.3.4.1).

## Reference index

- **`references/versions.md`**: CAP 1.2 and CAP 1.1 version lines, what changed in CAP 1.2, and upgrade steps from 1.1 to 1.2. Load for steps 1 and 3.
- **`references/requirements.md`**: Normative requirements from Sections 1.5, 3, and 4 of CAP 1.2, organized by element and conformance target. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Common Alerting Protocol Version 1.2](https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html): OASIS Standard, Version 1.2 (2010-07-01), checked 2026-12-10.
- [Common Alerting Protocol Version 1.2 XML Schema](https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2.xsd): OASIS Standard, Version 1.2 (2010-07-01), checked 2026-12-10.
- [Common Alerting Protocol Version 1.1 Approved Errata](https://docs.oasis-open.org/emergency/cap/v1.1/errata/approved/CAP-v1.1-errata.html): OASIS Standard, Version 1.1 Approved Errata (2007-10-02), checked 2026-12-10.
