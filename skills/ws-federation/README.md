# ws-federation

An agent skill for OASIS Web Services Federation Language (WS-Federation) Version 1.2: federated SSO, metadata, active WS-Trust extensions, passive web requestor profiles, and common claims authorization.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill ws-federation
```

Then ask the agent to implement or review WS-Federation 1.2 metadata, passive web sign-in/sign-out, or active WS-Trust federation flows.

## What it covers

- Federation Metadata documents, role descriptors, default metadata path (`2007-06`), and enveloped XML signatures
- Active (SOAP/WS-Trust) federation extensions: sign-out, attribute and pseudonym services, reference tokens, freshness, authorization claims, and privacy/confidential tokens
- Passive (Web browser HTTP) requestor profile: `wsignin1.0`, `wsignout1.0`, `wsignoutcleanup1.0`, `wtrealm`, `wresult`, `wctx`, `wreqptr`/`wresultptr`, and RSTR/SAML minimum requirements
- SOAP Fault codes, action URIs, security considerations, and conformance rules

## Versions

| Line              | Status  |
| ----------------- | ------- |
| WS-Federation 1.2 | current |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Web Services Federation Language (WS-Federation) Version 1.2](https://docs.oasis-open.org/wsfed/federation/v1.2/os/ws-federation-1.2-spec-os.html): OASIS Standard, OASIS Standard (22 May 2009).

## License

MIT
