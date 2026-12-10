# Versions and upgrades

Read this when choosing target specifications in the OBIX family, upgrading an OBIX 1.0 implementation to OBIX 1.1, or checking whether a newer version line exists. Sources: the pinned OASIS Committee Specification 01 texts listed in [Sources](../SKILL.md#sources).

## Version lines

| Id                   | Line                        | Status  | Revision                                | Posture | Family    | Summary                                                        |
| -------------------- | --------------------------- | ------- | --------------------------------------- | ------- | --------- | -------------------------------------------------------------- |
| `obix-1.1`           | OBIX 1.1                    | current | Committee Specification 01 (2015-09-14) |         | core      | Core object model, Lobby, contracts, watches, history, alarms. |
| `obix-encodings-1.0` | OBIX Common Encodings 1.0   | current | Committee Specification 01 (2015-09-14) |         | encodings | XML, OBIX Binary, JSON and EXI encodings and MIME types.       |
| `obix-rest-1.0`      | OBIX REST Bindings 1.0      | current | Committee Specification 01 (2015-09-14) |         | rest      | HTTP and CoAP REST bindings and content negotiation.           |
| `obix-websocket-1.0` | OBIX WebSocket Bindings 1.0 | current | Committee Specification 01 (2015-09-14) |         | websocket | WebSocket connect flow, `rid` messages and pushed watches.     |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `obix-1.1` for the core model and pair it with `obix-encodings-1.0` plus whichever binding specifications the deployment uses (`obix-rest-1.0` for HTTP/CoAP and/or `obix-websocket-1.0` for WebSocket).
- Always advertise supported encodings and bindings in the server's `obix:Lobby` object (OBIX 1.1 § 5.5.3, § 5.5.4, § 17.1.3, § 17.1.4).

## What changed

### OBIX 1.1 (from OBIX 1.0, § 1.9)

- Added `date` and `time` primitive types and the `tz` facet to the core object model.
- Moved encoding definitions out of the core spec into `obix-encodings-1.0` (XML, OBIX Binary, JSON and EXI).
- Moved REST binding definitions out of the core spec into `obix-rest-1.0` (HTTP and CoAP); added `obix-websocket-1.0` for WebSocket transport and server-pushed watches.
- Added the `Delete` service request (§ 10.1.4) and `History Append` operation (§ 14.5), plus alternate history formats.
- Added the `of` attribute to `ref` elements and clarified `is` and `of` usage for `ref`.
- Added Tag Spaces (`ts` attribute and Lobby `tagspaces`) for alternate taxonomies and tagging metadata (§ 4.2.6, § 5.5.1, § 9.4).
- Added concise encoding support for long Contract Lists.
- Expanded the Lobby object with `bindings`, `encodings` and `tagspaces` sections (§ 5.5).

## Upgrading

### OBIX 1.0 to OBIX 1.1

1. Update the XML namespace to the OBIX 1.1 namespace (`http://docs.oasis-open.org/obix/ns/201506/schema/obix` per OBIX 1.1 § 1.4; note that Common Encodings 1.0 § 2.3/§ 2.5 cites `http://docs.oasis-open.org/obix/ns/201410/schema`—align with the deployed schema artifact and verify interoperability).
2. Add `encodings`, `bindings` and (if using tags) `tagspaces` to the `obix:Lobby` object (§ 5.1, § 5.5).
3. Replace custom date/time encodings with native `date`, `time` and `tz` facets, ensuring `date` and `time` omit timezone offsets and trailing `Z` (§ 4.3.1.8, § 4.3.1.9).
4. Implement content negotiation for declared MIME types per `obix-rest-1.0` § 2.3 / § 3.3 and `obix-encodings-1.0`.
5. Ensure `is` attributes never contain `obix:Nil` and Servers flatten Contract Lists (§ 4.2.3, § 7.6.1, § 17.1.5).

## Preview

No preview line is listed. The four Committee Specification 01 documents published on 2015-09-14 are the latest published lines in this OASIS OBIX family.
