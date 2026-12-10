---
name: election-markup-language
description: >-
  OASIS EML 7.0: exchange structured election and voting XML messages. Covers EML 7.0 and EML 6.0 (legacy). Use when producing, validating, or upgrading Election Markup Language messages, ballots, voter lists, nominations, or counts. Triggers: EML, Election Markup Language, OASIS EVS, EML 505, EML 510, EML 440.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# Election Markup Language (EML)

Election Markup Language (EML) is published by the OASIS Election and Voter Services Technical Committee to standardize XML interchange across election and voter services processes (nominations, voter registration, ballot delivery, voting, counting, results, and auditing). With this skill the agent produces, validates, and upgrades EML XML messages and localization rules against the pinned OASIS specification text.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: producer, consumer, validator, or localizer of EML messages (specify which EML message numbers, e.g., 110, 230, 330, 410, 440, 505, 510, 520).
- Target version: EML 7.0 (default). EML 6.0 is legacy: read it and upgrade from it, never author it. See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS Election and Voter Services TC index for a newer revision or version line, and update the pins.

## Invariants

1. **Conformance to claimed interfaces** (§ 6). "To conform to this specification, a system MUST implement all parts of this specification that are relevant to the interfaces for which conformance is claimed." Declare the schema set and schema version numbers accepted and generated.
2. **Document element and matching `Id`** (§ 4.1, § 4.3, § 4.12.3). All messages use the `EML` element from EML core as their document element; the `Id` attribute on `EML` must carry the message number and match the message type (error codes `3000-004` and `3000-005`).
3. **Namespaces and external schemas** (§ 4.6). EML 7.0 core and message schemas use `urn:oasis:names:tc:evs:schema:eml` (`eml`), W3C XML Signature uses `http://www.w3.org/2000/09/xmldsig#` (`ds`), and xNAL v4.0 uses `urn:oasis:names:tc:ciq:xnl:4` (`xNL`) and `urn:oasis:names:tc:ciq:xal:4` (`xAL`).
4. **Two-stage validation and localization** (§ 4.5, § 4.8, § 6). Exchanged data SHOULD be validated using both the W3C XSD schemas (with the application-specific EML externals schema) and OASIS CAM templates or Schematron schemas. Any document valid to a localization must also be a valid EML document.
5. **Audit processing-unit roles** (§ 4.12.3). If there are processing units in `AuditInformation`, one must have the role of `sender` (`3000-001`) and one must have the role of `receiver` (`3000-002`).
6. **Message splitting rules** (§ 4.10, § 4.12.3). Only EML `150` (`ElectionDistricts`), `330` (`VoterDetails`), `340` (`Polling`), `410` (`Ballot`), `460` (`CastVote`), `470` (`VTokens`), `480` (`LoggedSeal`), and `505` (`LocalityBoundaries`) may be split (`3000-003`, `3000-006`). Each split part must be a complete, valid EML document sharing the same `TransactionId` and indicating the sequenced element name.
7. **Error reporting series** (§ 4.11, § 4.12). Error responses use EML `130` with codes in five series: `1000` (well-formedness/schema), `2000` (seal), `3000` (EML rule), `4000` (localization rule), and `5000` (system-specific), formatted `<series>-<3-digit-code>`.
8. **Message-specific additional rules** (§ 5.4). Enforce schema-level rules such as: EML `110` must not declare allowed channels at both election event and contest levels (`3110-001`); EML `130` requires `Errors` when not accepted (`3130-001`); EML `220`/`620` require a rejection reason in `Remark` (`3220-001`, `3620-001`); EML `310` `Proxy` must not carry `VToken` or `VTokenQualified` (`3310-001`); EML `330` includes polling district and polling place on either voter or election, not both (`3330-002`, `3330-003`).

## Workflow

1. **Pick the version.** Use EML 7.0 (current). Read EML 6.0 (legacy) only as input to an upgrade; never author EML 6.0.
   -> [`references/versions.md`](references/versions.md)
   ✓ The target version is recorded as `eml-7.0` (or `eml-6.0` is recorded only as an upgrade source).
2. **Apply the pinned requirements.** Identify the EML message schemas for the role, apply the namespaces, root `EML` attributes, splitting rules, error codes, and additional rules from [`references/requirements.md`](references/requirements.md).
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Each applicable requirement is implemented or explicitly recorded as out of scope for the interface capability matrix, with its section citation.
3. **Upgrade** (only when asked). Follow the `eml-6.0` to `eml-7.0` upgrade steps in [`references/versions.md`](references/versions.md).
   -> [`references/versions.md`](references/versions.md)
   ✓ The upgraded artifact uses `SchemaVersion="7.0"`, xNAL v4.0 namespaces, updated W3C dSig schema, and EML 7.0 conformance rules.

## Verify before done

- [ ] The artifact targets EML 7.0 (`SchemaVersion="7.0"`) and cites `EML v7.0 CS01 (2011-10-27)` from [Sources](#sources).
- [ ] All XML messages use the `EML` root element in `urn:oasis:names:tc:evs:schema:eml` with `Id` matching the message type.
- [ ] Every applicable requirement and additional rule in [`references/requirements.md`](references/requirements.md) holds, and both XSD and CAM/Schematron validation are specified.
- [ ] Business process flows and message exchanges are documented as recommended in § 6.

## Reference index

- **`references/versions.md`**: version lines (`eml-7.0`, `eml-6.0`), which version to use, what changed in EML 7.0, and how to upgrade from EML 6.0. Load for steps 1 and 3.
- **`references/requirements.md`**: normative requirements, error codes, splitting table, and additional rules from the pinned EML 7.0 and EML 6.0 specifications. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Election Markup Language (EML) Specification Version 7.0](https://docs.oasis-open.org/election/eml/v7.0/cs01/eml-v7.0-cs01.html): Committee Specification 01, EML v7.0 CS01 (2011-10-27), checked 2026-12-10.
- [Election Markup Language (EML) Specification Version 6.0](https://docs.oasis-open.org/election/eml/v6.0/cs01/EML-Specification-v6.0-cs01.html): Committee Specification 01, EML v6.0 CS01 (2010-08-19), checked 2026-12-10.
