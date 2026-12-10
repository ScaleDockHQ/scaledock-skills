---
name: ws-bpel
description: >-
  WS-BPEL 2.0: author and validate business process models over Web Services, with BPEL4People 1.1 human tasks. Covers WS-BPEL 2.0 (executable and abstract processes) and BPEL4People 1.1. Use when writing, reviewing, or validating WS-BPEL 2.0 processes, partner links, correlation sets, scopes, compensation or fault handlers, or BPEL4People extensions. Triggers: WS-BPEL, BPEL 2.0, BPEL4People, business process execution language.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# WS-BPEL

Web Services Business Process Execution Language (WS-BPEL) Version 2.0, published by OASIS, defines an XML language for specifying executable and abstract business processes that export and import functionality exclusively through Web Service (WSDL 1.1) interfaces. BPEL4People 1.1 extends WS-BPEL 2.0 to model human interactions and people activities backed by WS-HumanTask.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: process author, static analyzer, or WS-BPEL / BPEL4People processor implementer.
- Target version: WS-BPEL 2.0 (default) and BPEL4People 1.1 (when human interactions are modeled). See [`references/versions.md`](references/versions.md).
- Process kind: executable (`http://docs.oasis-open.org/wsbpel/2.0/process/executable`) or abstract (`http://docs.oasis-open.org/wsbpel/2.0/process/abstract` with `abstractProcessProfile`).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS directory indexes for a newer revision or version line, and update the pins.

## Invariants

1. **Static analysis is mandatory** (WS-BPEL 2.0 § 4). Conformant implementations MUST perform the basic static analysis checks in Appendix B and reject any process definition that fails them.
2. **Explicit imports without transitivity** (WS-BPEL 2.0 § 5.4, SA00010–SA00014). A process MUST explicitly `<import>` every XML Schema 1.0 (`importType="http://www.w3.org/2001/XMLSchema"`) and WSDL 1.1 (`importType="http://schemas.xmlsoap.org/wsdl/"`) definition it uses; transitive imports MUST NOT be relied upon, and conflicting imported definitions MUST be rejected.
3. **Executable start activity** (WS-BPEL 2.0 § 5.5, SA00015; § 10.4; § 11.5, SA00062). Each executable process MUST contain at least one start activity (`<receive>` or `<pick>` with `createInstance="yes"`). A `<pick createInstance="yes">` MUST contain only `<onMessage>` events. Multiple start activities with correlation sets MUST share at least one common `<correlationSet>`.
4. **Partner links and roles** (WS-BPEL 2.0 § 6.2, SA00016–SA00018). Every `<partnerLink>` MUST specify `myRole`, `partnerRole`, or both, with a unique name within its immediately enclosing scope. `initializePartnerRole` MUST NOT appear on a `<partnerLink>` without `partnerRole`.
5. **Variables and typing** (WS-BPEL 2.0 § 8.1, SA00023–SA00025). Variable names MUST be unique within their immediately enclosing scope and MUST NOT contain `"."`. Each `<variable>` MUST specify exactly one of `messageType`, `type`, or `element`.
6. **Correlation sets use simple types** (WS-BPEL 2.0 § 9.2, SA00045). Properties in a `<correlationSet>` MUST be XML Schema simple types. Initiated correlation sets MUST maintain consistent property values across all messages in the scope.
7. **Inbound/outbound message pairing and disambiguation** (WS-BPEL 2.0 § 10.4, § 10.4.1, SA00060–SA00061; § 12.2). A process instance MUST NOT simultaneously enable conflicting `<receive>` activities for the same `partnerLink`, `portType`, `operation`, and `correlationSet`s. Concurrent inbound-message/`<reply>` pairs on the same `partnerLink` and `operation` MUST be disambiguated with `messageExchange`, and completing scopes MUST check for orphaned inbound message activities (`bpel:missingReply`).
8. **Acyclic links and scope boundaries** (WS-BPEL 2.0 § 11.6.1, SA00070–SA00072). `<link>` declarations in a `<flow>` MUST NOT create control cycles, MUST NOT cross repeatable constructs or `<compensationHandler>` boundaries, and links crossing `<catch>`, `<catchAll>`, or `<terminationHandler>` boundaries MUST be outbound only.
9. **Fault, compensation, event, and isolated scopes** (WS-BPEL 2.0 § 5.2 SA00003; § 12.5 SA00080–SA00081; § 12.5.2 SA00082; § 12.7 SA00083; § 12.8 SA00091). `<faultHandlers>` MUST contain at least one `<catch>` or `<catchAll>`; `<eventHandlers>` MUST contain at least one `<onEvent>` or `<onAlarm>`; isolated scopes MUST NOT contain nested isolated scopes; peer-scope compensation dependencies MUST be acyclic; and `exitOnStandardFault="yes"` forbids fault handlers explicitly targeting WS-BPEL standard faults in that scope.
10. **Extensions and abstract processes** (WS-BPEL 2.0 § 5.3 SA00009; § 13.1; § 14; BPEL4People 1.1 § 2.2, § 2.3.1). Unsupported extensions with `mustUnderstand="yes"` MUST cause rejection, while unsupported optional extensions MUST be ignored. Abstract processes MUST declare `abstractProcessProfile` and validate against the common base. BPEL4People definitions MUST declare the BPEL4People and WS-HumanTask namespaces via `<extension>` and MUST NOT contradict WS-BPEL or BPEL4People semantics.

## Workflow

1. **Pick the version and process kind.** Select WS-BPEL 2.0 (executable or abstract with a named profile), and add BPEL4People 1.1 if human tasks are required.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version(s), XML namespaces, and process kind are recorded.
2. **Apply the pinned normative requirements.** Walk the requirements in [`references/requirements.md`](references/requirements.md) for imports, partner links, variables, expressions/assignments, correlation, activities, scopes/handlers, abstract processes, and BPEL4People extensions.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable requirement and static analysis check (SA00003–SA00093) is satisfied or noted as out of scope for the role.
3. **Validate static analysis and runtime fault semantics.** Check all static analysis rules, standard fault conditions (Appendix A), and—if using BPEL4People 1.1—generic human role initialization, `responseOperation` rules, and termination behavior.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ No static analysis violations remain and fault/compensation paths are complete.

## Verify before done

- [ ] Target namespaces match WS-BPEL 2.0 (`http://docs.oasis-open.org/wsbpel/2.0/process/executable` or `.../abstract`) and, when used, BPEL4People 1.1 (`http://docs.oasis-open.org/ns/bpel4people/bpel4people/200803`).
- [ ] All WSDL 1.1 and XSD 1.0 definitions are explicitly imported with the required `importType` URIs.
- [ ] Every applicable requirement in [`references/requirements.md`](references/requirements.md) holds.
- [ ] Executable processes have at least one start activity, acyclic flow links, valid variable/partnerLink declarations, and properly typed fault/event/compensation handlers.

## Reference index

- **`references/versions.md`**: version lines (`ws-bpel-2.0`, `bpel4people-1.1`), declared XML namespaces, status, and upgrade notes. Load for step 1.
- **`references/requirements.md`**: normative requirements and static analysis constraints extracted from WS-BPEL 2.0 and BPEL4People 1.1 with section numbers. Load for steps 2 and 3.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Web Services Business Process Execution Language (WS-BPEL) Version 2.0](https://docs.oasis-open.org/wsbpel/2.0/OS/wsbpel-v2.0-OS.html): OASIS Standard, Version 2.0, OASIS Standard (11 April 2007), checked 2026-12-10.
- [OASIS WS-BPEL Extension for People (BPEL4People) Specification Version 1.1](https://docs.oasis-open.org/bpel4people/bpel4people-1.1.html): Committee Specification, Version 1.1, Committee Specification 01 (17 August 2010), checked 2026-12-10.
