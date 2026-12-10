---
name: obix
description: >-
  OBIX 1.1: model and exchange building automation data over HTTP, CoAP and WebSocket. Covers OBIX 1.1, OBIX Common Encodings 1.0 (XML, Binary, JSON, EXI), OBIX REST Bindings 1.0 and OBIX WebSocket Bindings 1.0. Use when implementing an OBIX server, client, contract, watch, history, alarm or building-control integration. Triggers: OBIX, oBIX, Open Building Information Exchange, obix:Lobby, obix:WatchService.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# OBIX

Open Building Information Exchange (OBIX) is a family of OASIS specifications defining a concise object model, contracts, watches, histories, alarms, encodings and protocol bindings for mechanical and electrical building control systems. With this skill the agent designs, implements or reviews conforming OBIX servers, clients, contracts and payloads.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: OBIX Server, OBIX Client, or both.
- Target version: OBIX 1.1 (default), with companion specs OBIX Common Encodings 1.0, OBIX REST Bindings 1.0 and OBIX WebSocket Bindings 1.0. See [`references/versions.md`](references/versions.md).
- Bindings and encodings: HTTP, CoAP and/or WebSocket; XML, OBIX Binary, JSON and/or EXI.
- Revision: the pinned Committee Specification 01 revisions in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS OBIX TC index for a newer revision or version line, and update the pins.

## Invariants

1. **Mandatory Lobby and metadata discovery** (OBIX 1.1 § 5.1, § 5.5, § 17.1). Every OBIX Server MUST expose an `obix:Lobby` object advertising `about`, `batch`, `watchService`, `tagspaces`, supported `encodings` (MIME types) and supported `bindings`.
2. **Core types and Contract Lists** (OBIX 1.1 § 4.2.3, § 7.2, § 7.3, § 7.6.1, § 17.1.5, § 17.2.4). Primitive value types MUST use their own element type (e.g. `<int/>`, never `<obj is="obix:int"/>`). Contract Lists in `is` are space-separated URIs, Servers MUST flatten inherited contracts, and neither Servers nor Clients may put `obix:Nil` in `is`.
3. **Naming, URIs and extents** (OBIX 1.1 § 6.1, § 6.2, § 6.4, § 10.1). Direct children of an object MUST have unique names; a name MUST NOT start with a digit. The root object of a document returned from a Read MUST have an absolute `href`, and Read/Write/Invoke responses MUST return the object's complete extent. Fragment URIs (`#...`) reference objects within the same document.
4. **Date, time and timezone formats** (OBIX 1.1 § 4.3.1.6, § 4.3.1.8, § 4.3.1.9, § 4.2.7.9). `abstime` values MUST include a timezone offset matching `tz` when present; `date` and `time` values MUST omit timezone offsets and MUST NOT end with `Z` (use the `tz` facet instead).
5. **Forward compatibility on unknown elements** (OBIX 1.1 § 17.3.1; Encodings 1.0 § 2.4). OBIX parsers, Clients and Servers MUST ignore unknown elements and attributes rather than failing, while rejecting non-well-formed XML documents and omitting DTDs (`DOCTYPE`).
6. **REST method mapping and HTTP 200 errors** (REST Bindings 1.0 § 2.2, § 2.3, § 3.2, § 3.3, § 4). Read maps to `GET`, Write to `PUT`, Invoke to `POST`, Delete to `DELETE` over HTTP and CoAP. When an OBIX HTTP server processes a request, it MUST return HTTP `200 OK` even when the payload is an `err` object; unsupported MIME types in `Accept` or `Content-Type` SHOULD return `406 Not Acceptable`.
7. **Encoding MIME types and EXI rules** (Encodings 1.0 § 2.3, § 4.4, § 5.1, § 5.4; REST Bindings 1.0 § 2.3). Declare and negotiate encodings by MIME type (`text/xml`, `application/x-obix-binary`, `application/json`, `application/exi`, `application/x-obix-exi`). EXI encoding MUST use `bitPacked` alignment and preserve namespace declarations only.
8. **WebSocket framing, request IDs and Watches** (WebSocket Bindings 1.0 § 2.2.1–2.2.3, § 3.1, § 3.2). On connect, a WebSocket Server MUST return the Lobby object. `obix:Read`, `obix:Write`, `obix:Invoke` and `obix:Response` MUST carry an `xs:int` `rid` facet to correlate requests and responses, and Servers MUST support `obix:WatchService.make` and push unsolicited changes with `obix:Update`.

## Workflow

1. **Pick the version and companion specs.** Target OBIX 1.1 with the applicable encodings (XML, Binary, JSON, EXI) and bindings (HTTP, CoAP, WebSocket).
   -> [`references/versions.md`](references/versions.md)
   ✓ The target core, encoding and binding versions are recorded.
2. **Design the Lobby, object model and contracts.** Model points, histories, alarms, operations and custom contracts using OBIX 1.1 rules, flattened Contract Lists, Tag Spaces and permission-based degradation.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every object, facet, URI, contract and error follows OBIX 1.1 normative rules.
3. **Wire encodings and protocol bindings.** Implement content negotiation and MIME types from Common Encodings 1.0, plus HTTP/CoAP method mappings from REST Bindings 1.0 and/or `rid`-correlated messaging and pushed Watches from WebSocket Bindings 1.0.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ All binding-specific request, response, error and watch rules are satisfied.
4. **Upgrade from OBIX 1.0** (only when asked). Apply the OBIX 1.0 to 1.1 changes listed in the versions guide.
   -> [`references/versions.md`](references/versions.md)
   ✓ Upgraded payloads and Lobby metadata conform to OBIX 1.1.

## Verify before done

- [ ] Server Lobby declares `about`, `batch`, `watchService`, `tagspaces`, `encodings` and `bindings` (OBIX 1.1 § 5.1, § 5.5, § 17.1).
- [ ] Contract Lists are space-separated, flattened by Servers, and never contain `obix:Nil` in `is` (OBIX 1.1 § 7.2, § 7.6.1, § 17.1.5, § 17.2.4).
- [ ] XML documents are well-formed with no DTD and use the OBIX XML namespace; unknown elements/attributes are ignored (OBIX 1.1 § 1.4, § 17.3.1; Encodings 1.0 § 2.3, § 2.4).
- [ ] HTTP/CoAP bindings negotiate MIME types and HTTP returns `200 OK` for processed OBIX requests including `err` payloads (REST Bindings 1.0 § 2.2, § 2.3, § 3.3, § 4).
- [ ] WebSocket servers return Lobby on connect, support `obix:WatchService.make`, echo `rid` in `obix:Response`, and push updates via `obix:Update` (WebSocket Bindings 1.0 § 2.2, § 3.1, § 3.2).

## Reference index

- **`references/versions.md`**: version lines across core, encodings and bindings, differences from OBIX 1.0, and upgrade steps. Load for steps 1 and 4.
- **`references/requirements.md`**: normative requirements with section numbers extracted from all four pinned OASIS specifications. Load for steps 2 and 3.

## Related skills

Install related spec skills by name, for example `npx skills add ScaleDockHQ/scaledock-skills --skill coap` or `npx skills add ScaleDockHQ/scaledock-skills --skill websocket`.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [OBIX Version 1.1](https://docs.oasis-open.org/obix/obix/v1.1/cs01/obix-v1.1-cs01.html): Committee Specification 01, 1.1 CS01 (2015-09-14), checked 2026-12-10.
- [Encodings for OBIX: Common Encodings Version 1.0](https://docs.oasis-open.org/obix/obix-encodings/v1.0/cs01/obix-encodings-v1.0-cs01.html): Committee Specification 01, 1.0 CS01 (2015-09-14), checked 2026-12-10.
- [Bindings for OBIX: REST Bindings Version 1.0](https://docs.oasis-open.org/obix/obix-rest/v1.0/cs01/obix-rest-v1.0-cs01.html): Committee Specification 01, 1.0 CS01 (2015-09-14), checked 2026-12-10.
- [Bindings for OBIX: WebSocket Bindings Version 1.0](https://docs.oasis-open.org/obix/obix-websocket/v1.0/cs01/obix-websocket-v1.0-cs01.html): Committee Specification 01, 1.0 CS01 (2015-09-14), checked 2026-12-10.
