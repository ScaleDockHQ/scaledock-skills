# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, or upgrading from WS-Trust 1.3 to WS-Trust 1.4. Sources: the OASIS WS-SX specification texts listed in [Sources](../SKILL.md#sources).

## Version lines

| Id                          | Line                      | Family                  | Status  | Revision                                                     | Summary                                                                    |
| --------------------------- | ------------------------- | ----------------------- | ------- | ------------------------------------------------------------ | -------------------------------------------------------------------------- |
| `ws-trust-1.4`              | WS-Trust 1.4              | `ws-trust`              | current | OASIS Standard incorporating Approved Errata 01 (2012-04-25) | Default WS-Trust target; adds `wst14` (`200802`), `ActAs`, and challenges. |
| `ws-trust-1.3`              | WS-Trust 1.3              | `ws-trust`              | legacy  | OASIS Standard (2007-03-19)                                  | Superseded by WS-Trust 1.4; uses only `200512` namespace.                  |
| `ws-secureconversation-1.4` | WS-SecureConversation 1.4 | `ws-secureconversation` | current | OASIS Standard (2009-02-02)                                  | Default Security Context Token and derived-key target (`200512`).          |
| `ws-securitypolicy-1.3`     | WS-SecurityPolicy 1.3     | `ws-securitypolicy`     | current | OASIS Standard incorporating Approved Errata 01 (2012-04-25) | Default security policy assertion target (`200702` and `200802`).          |

Statuses: **current** is the default target; **legacy** is superseded, read and upgraded from but never authored. Each family has one current line.

## Which version to use

- Default to `ws-trust-1.4`, `ws-secureconversation-1.4`, and `ws-securitypolicy-1.3`.
- Treat `ws-trust-1.3` artifacts as input to an upgrade; do not author new WS-Trust 1.3 specifications or policies unless maintaining a legacy interoperability profile.

## What changed

### WS-Trust 1.4 (over WS-Trust 1.3)

- **New version namespace** (§ 1.3): retains `http://docs.oasis-open.org/ws-sx/ws-trust/200512` (`wst`) for base elements and adds `http://docs.oasis-open.org/ws-sx/ws-trust/200802` (`wst14`). When indicating WS-Trust 1.4 explicitly (for example in `<sp:RequestSecurityTokenTemplate TrustVersion="...">` per WS-SecurityPolicy 1.3 § 5.4.2), `http://docs.oasis-open.org/ws-sx/ws-trust/200802` MUST be used.
- **Delegation via `wst14:ActAs`** (§ 9.3): adds `<wst14:ActAs>` inside `<wst:RequestSecurityToken>` so a requestor can request a token containing identity information to act as another principal (carrying a security token or `<wsse:SecurityTokenReference>`).
- **User interaction challenges** (§ 8.3): adds `<wst14:InteractiveChallenge>` and `<wst14:InteractiveChallengeResponse>` (with `TextChallenge`, `ChoiceChallenge`, `ContextData`, and PIN/OTP patterns) for multi-leg interactive authentication exchanges.
- **Approved Errata 01** (2012-04-25): incorporated directly into the complete OASIS Standard text.

### WS-SecureConversation 1.4

- Uses the `http://docs.oasis-open.org/ws-sx/ws-secureconversation/200512` (`wsc`) namespace (§ 1.3) and builds on the WS-Trust issuance, renewal, and cancel bindings (§ 3.1, § 5, § 6).

### WS-SecurityPolicy 1.3

- Uses `http://docs.oasis-open.org/ws-sx/ws-securitypolicy/200702` (`sp`) and `http://docs.oasis-open.org/ws-sx/ws-securitypolicy/200802` (`sp13`) (§ 1.2).
- Adds `sp13:ScopePolicy15` and `sp13:MustSupportInteractiveChallenge` under `<sp:Trust13>` (§ 10.1), and supports `@TrustVersion="http://docs.oasis-open.org/ws-sx/ws-trust/200802"` on `<sp:RequestSecurityTokenTemplate>` (§ 5.4.2).

## Upgrading

### `ws-trust-1.3` to `ws-trust-1.4`

1. Keep existing `http://docs.oasis-open.org/ws-sx/ws-trust/200512` (`wst`) elements intact; WS-Trust 1.4 is wire-compatible with `wst` base elements (§ 1.3).
2. Add the `xmlns:wst14="http://docs.oasis-open.org/ws-sx/ws-trust/200802"` namespace declaration where WS-Trust 1.4 extensions are used, and update any explicit WS-Trust version URI (such as `<sp:RequestSecurityTokenTemplate TrustVersion="...">` in WS-SecurityPolicy 1.3 § 5.4.2) from `.../200512` to `http://docs.oasis-open.org/ws-sx/ws-trust/200802`.
3. Replace ad-hoc impersonation extensions with `<wst14:ActAs>` (§ 9.3) and custom interactive challenge extensions with `<wst14:InteractiveChallenge>` / `<wst14:InteractiveChallengeResponse>` (§ 8.3) where applicable.
4. Update WS-SecurityPolicy `<sp:Trust13>` policies to advertise `<sp13:MustSupportInteractiveChallenge/>` if interactive challenges are required (WS-SecurityPolicy 1.3 § 10.1).
5. Verify all messages against WS-Trust 1.4 conformance rules (§ 13) without changing existing token scope or key semantics.

## Preview

No preview line is listed. The pinned OASIS Standards are the newest published lines for WS-Trust, WS-SecureConversation, and WS-SecurityPolicy.
