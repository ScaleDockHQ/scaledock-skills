# ws-trust

An agent skill for the OASIS WS-SX specifications: WS-Trust 1.4, WS-SecureConversation 1.4, and WS-SecurityPolicy 1.3, with upgrades from WS-Trust 1.3.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill ws-trust
```

Then ask your agent to build or review a WS-Trust STS exchange, SecurityContextToken flow, or WS-SecurityPolicy document.

## What it covers

- WS-Trust 1.4 Security Token Service (STS) framework: RST/RSTR/RSTRC, Issue, Batch, Renew, Cancel, Validate, delegation (`wst14:ActAs`), interactive challenges, and SOAP fault codes.
- WS-SecureConversation 1.4: Security Context Tokens (SCTs), SCT bindings of WS-Trust, and `DerivedKeyToken` key derivation.
- WS-SecurityPolicy 1.3: token inclusion rules, `IssuedToken`, `SecureConversationToken`, transport/symmetric/asymmetric bindings, and `Trust13` assertions.

## Versions

| Line                      | Status                |
| ------------------------- | --------------------- |
| WS-Trust 1.4              | current               |
| WS-Trust 1.3              | legacy (upgrade from) |
| WS-SecureConversation 1.4 | current               |
| WS-SecurityPolicy 1.3     | current               |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [WS-Trust 1.4](https://docs.oasis-open.org/ws-sx/ws-trust/v1.4/errata01/os/ws-trust-1.4-errata01-os-complete.html): OASIS Standard, OASIS Standard incorporating Approved Errata 01 (2012-04-25).
- [WS-Trust 1.3](https://docs.oasis-open.org/ws-sx/ws-trust/200512/ws-trust-1.3-os.html): OASIS Standard, OASIS Standard (2007-03-19).
- [WS-SecureConversation 1.4](https://docs.oasis-open.org/ws-sx/ws-secureconversation/v1.4/os/ws-secureconversation-1.4-spec-os.html): OASIS Standard, OASIS Standard (2009-02-02).
- [WS-SecurityPolicy 1.3](https://docs.oasis-open.org/ws-sx/ws-securitypolicy/v1.3/errata01/os/ws-securitypolicy-1.3-errata01-os-complete.html): OASIS Standard, OASIS Standard incorporating Approved Errata 01 (2012-04-25).

## License

MIT
