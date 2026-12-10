---
name: ws-trust
description: >-
  WS-Trust 1.4, WS-SecureConversation 1.4, WS-SecurityPolicy 1.3: request, issue, renew, cancel and validate SOAP security tokens and policies, with upgrades from WS-Trust 1.3. Use when building or reviewing an STS, RST/RSTR exchanges, SecurityContextToken sessions, DerivedKeyToken keys, or WS-SecurityPolicy assertions. Triggers: WS-Trust, STS, RST, RSTR, RSTRC, WS-SecureConversation, SecurityContextToken, DerivedKeyToken, WS-SecurityPolicy, ActAs.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# WS-Trust (OASIS WS-SX)

OASIS WS-SX defines the SOAP security token service (STS) protocol, multi-message security contexts, and declarative security policies across WS-Trust 1.4, WS-SecureConversation 1.4, and WS-SecurityPolicy 1.3. Use this skill to design, implement, review, or upgrade STS request/response flows, Security Context Tokens (SCTs), derived keys, and security policy assertions.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: {{ROLE}} (requestor/client, Security Token Service (STS), relying party/service, or policy author).
- Target version: WS-Trust 1.4 (default), WS-SecureConversation 1.4 (default), WS-SecurityPolicy 1.3 (default). WS-Trust 1.3 is legacy: read it and upgrade from it, never author it. See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS WS-SX directory index for a newer revision or version line, and update the pins.

## Invariants

1. **WS-Trust namespaces and version signaling** (WS-Trust 1.4 § 1.3, § 13). Implementations MUST use `http://docs.oasis-open.org/ws-sx/ws-trust/200512` (`wst`) and `http://docs.oasis-open.org/ws-sx/ws-trust/200802` (`wst14`); when signaling WS-Trust 1.4 specifically, `http://docs.oasis-open.org/ws-sx/ws-trust/200802` MUST be used. A SOAP node MUST NOT use these namespaces unless compliant.
2. **RST mandatory fields and Context echoing** (WS-Trust 1.4 § 3.1, § 3.2). `<wst:RequestType>` is REQUIRED in every `<wst:RequestSecurityToken>`. If `@Context` is specified on an RST, all subsequent RSTR elements relating to that request MUST carry the same `@Context` attribute.
3. **Final responses MUST use RSTRC and return token or proof** (WS-Trust 1.4 § 3.2, § 4.3, § 4.4). `<wst:RequestSecurityTokenResponseCollection>` (RSTRC) MUST be used to return a security token or response on the final leg, and at least one of `<wst:RequestedSecurityToken>` or `<wst:RequestedProofToken>` is REQUIRED unless an error occurred or an exchange is ongoing.
4. **Batch requests are atomic and single-leg** (WS-Trust 1.4 § 4.2.1). Every RST in an `<wst:RequestSecurityTokenCollection>` MUST use a batch `RequestType` URI (`BatchIssue`, `BatchValidate`, `BatchRenew`, `BatchCancel`), all signatures MUST reference the entire RSTC, no multi-leg negotiation is allowed, and any error MUST produce a SOAP fault for the entire batch with no partial operation.
5. **SCT uniqueness, key instances, and preservation** (WS-SecureConversation 1.4 § 2). `<wsc:Identifier>` is REQUIRED and MUST be an absolute URI unique to both sender and recipient. Initial issuance need not carry `<wsc:Instance>`, but all subsequent renewals with different keys MUST carry a unique `<wsc:Instance>`. Elements inside `<wsc:SecurityContextToken>` MUST be preserved wherever the token is used.
6. **DerivedKeyToken Generation and Offset are mutually exclusive** (WS-SecureConversation 1.4 § 7.1). `<wsc:Generation>` MUST NOT be used if `<wsc:Offset>` is specified, and `<wsc:Offset>` MUST NOT be used if `<wsc:Generation>` is specified.
7. **WS-SecurityPolicy IssuedToken template propagation** (WS-SecurityPolicy 1.3 § 5.4.2). `<sp:RequestSecurityTokenTemplate>` is REQUIRED inside `<sp:IssuedToken>` and its child elements MUST be copied into `<wst:SecondaryParameters>` of the RST sent to the issuer.
8. **WS-SecurityPolicy SecureConversationToken lifecycle security** (WS-SecurityPolicy 1.3 § 5.4.7). If `<sp:Issuer>` is absent on `<sp:SecureConversationToken>`, the protocol MUST run at the service endpoint address. When a bootstrap policy is used, Amend and Cancel MUST be secured with the existing SCT under the outer policy (Amend adding endorsing supporting tokens with `.../IncludeToken/AlwaysToRecipient`), and Renew MUST use the same bootstrap policy alternative as issuance with the existing SCT as an endorsing supporting token (`AlwaysToRecipient`).

## Workflow

1. **Pick the version.** Target WS-Trust 1.4, WS-SecureConversation 1.4, and WS-SecurityPolicy 1.3. Never author legacy WS-Trust 1.3.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version lines and namespaces are recorded for each spec family in scope.
2. **Apply normative requirements for the role.** Walk the applicable WS-Trust, WS-SecureConversation, and WS-SecurityPolicy sections in [`references/requirements.md`](references/requirements.md) for issuance, renewal, cancel, validation, delegation (`wst14:ActAs`), SCTs, derived keys, and policy assertions.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable MUST/REQUIRED rule is satisfied, and SOAP faults use the spec fault codes.
3. **Upgrade from WS-Trust 1.3** (only when asked). Follow the WS-Trust 1.3 to 1.4 upgrade steps in [`references/versions.md`](references/versions.md).
   -> [`references/versions.md`](references/versions.md)
   ✓ Upgraded messages and policy assertions use WS-Trust 1.4 (`200802`) where applicable without breaking existing `200512` elements.

## Verify before done

- [ ] Namespaces match the pinned specs (`wst` `200512`, `wst14` `200802`, `wsc` `200512`, `sp` `200702`, `sp13` `200802`).
- [ ] Every RST carries `<wst:RequestType>`, echoes `@Context` on RSTRs, and returns final tokens inside `<wst:RequestSecurityTokenResponseCollection>`.
- [ ] Any `<wsc:SecurityContextToken>` uses an absolute unique `<wsc:Identifier>` and unique `<wsc:Instance>` on key-changing renewals, and any `<wsc:DerivedKeyToken>` does not combine `<wsc:Generation>` and `<wsc:Offset>`.
- [ ] Every `<sp:IssuedToken>` copies `<sp:RequestSecurityTokenTemplate>` into `<wst:SecondaryParameters>`, and `<sp:TransportBinding>` applies to `[Endpoint Policy Subject]`.
- [ ] Error responses map to standard `wst:*` or `wsc:*` SOAP fault codes (with `env:Sender` in SOAP 1.2).

## Reference index

- **`references/versions.md`**: version lines across WS-Trust, WS-SecureConversation, and WS-SecurityPolicy, what changed in WS-Trust 1.4, and how to upgrade from WS-Trust 1.3. Load for steps 1 and 3.
- **`references/requirements.md`**: normative requirements with section citations from WS-Trust 1.4, WS-SecureConversation 1.4, and WS-SecurityPolicy 1.3. Load for step 2.

## Related skills

Install related spec skills by name, for example `npx skills add ScaleDockHQ/scaledock-skills --skill xacml`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [WS-Trust 1.4](https://docs.oasis-open.org/ws-sx/ws-trust/v1.4/errata01/os/ws-trust-1.4-errata01-os-complete.html): OASIS Standard, OASIS Standard incorporating Approved Errata 01 (2012-04-25), checked 2026-12-10.
- [WS-Trust 1.3](https://docs.oasis-open.org/ws-sx/ws-trust/200512/ws-trust-1.3-os.html): OASIS Standard, OASIS Standard (2007-03-19), checked 2026-12-10.
- [WS-SecureConversation 1.4](https://docs.oasis-open.org/ws-sx/ws-secureconversation/v1.4/os/ws-secureconversation-1.4-spec-os.html): OASIS Standard, OASIS Standard (2009-02-02), checked 2026-12-10.
- [WS-SecurityPolicy 1.3](https://docs.oasis-open.org/ws-sx/ws-securitypolicy/v1.3/errata01/os/ws-securitypolicy-1.3-errata01-os-complete.html): OASIS Standard, OASIS Standard incorporating Approved Errata 01 (2012-04-25), checked 2026-12-10.
