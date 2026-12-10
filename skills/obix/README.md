# obix

An agent skill for the OASIS OBIX (Open Building Information Exchange) 1.1 specification family: core object model, contracts, Lobby, watches, histories, alarms, common encodings, REST bindings and WebSocket bindings.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill obix
```

Then ask your agent to implement or review an OBIX 1.1 server, client, contract, encoding or binding.

## What it covers

- OBIX 1.1 core object model, facets, primitive types, Lobby metadata, Tag Spaces, Contracts, Watches, Points, History, Alarms and Security degradation.
- OBIX Common Encodings 1.0: XML, OBIX Binary, JSON and EXI encodings and MIME types.
- OBIX REST Bindings 1.0: HTTP and CoAP method mappings, content negotiation and error handling.
- OBIX WebSocket Bindings 1.0: connect flow, `rid`-correlated request/response contracts and pushed Watches.

## Versions

| Line                        | Status  |
| --------------------------- | ------- |
| OBIX 1.1                    | current |
| OBIX Common Encodings 1.0   | current |
| OBIX REST Bindings 1.0      | current |
| OBIX WebSocket Bindings 1.0 | current |

`references/versions.md` explains how the four specifications fit together and summarizes changes from OBIX 1.0.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [OBIX Version 1.1](https://docs.oasis-open.org/obix/obix/v1.1/cs01/obix-v1.1-cs01.html): Committee Specification 01, 1.1 CS01 (2015-09-14).
- [Encodings for OBIX: Common Encodings Version 1.0](https://docs.oasis-open.org/obix/obix-encodings/v1.0/cs01/obix-encodings-v1.0-cs01.html): Committee Specification 01, 1.0 CS01 (2015-09-14).
- [Bindings for OBIX: REST Bindings Version 1.0](https://docs.oasis-open.org/obix/obix-rest/v1.0/cs01/obix-rest-v1.0-cs01.html): Committee Specification 01, 1.0 CS01 (2015-09-14).
- [Bindings for OBIX: WebSocket Bindings Version 1.0](https://docs.oasis-open.org/obix/obix-websocket/v1.0/cs01/obix-websocket-v1.0-cs01.html): Committee Specification 01, 1.0 CS01 (2015-09-14).

## License

MIT
