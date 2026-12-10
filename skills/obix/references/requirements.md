# Requirements from the pinned texts

Normative requirements extracted from the four pinned OASIS OBIX Committee Specification 01 documents (checked 2026-12-10). Apply the sections that match the implementation role (Server, Client, encoding, binding).

## OBIX Version 1.1

Source: https://docs.oasis-open.org/obix/obix/v1.1/cs01/obix-v1.1-cs01.html

### Namespace and core model

- **§ 1.4 Namespace.** When using the XML encoding, the XML namespace URI MUST be `http://docs.oasis-open.org/obix/ns/201506/schema/obix`. The normative core contract library artifact is at `http://docs.oasis-open.org/obix/ns/201506/stdlib.obix`.
- **§ 4.2.3 `is`.** The `is` attribute MUST be a Contract List (space-separated URIs). Because all objects derive from `obj`, `is` MUST NOT be equal to `obix:Nil`.
- **§ 4.2.6 `ts` and § 9.4 Metadata.** If an object is a Tag, it MUST use the Tag name in `name` and reference a Tag Space declared in the Lobby via `ts`. Tags containing values MUST use an OBIX primitive type; Marker Tags MUST be represented in the `is` attribute.
- **§ 4.2.7 Facets.** `icon` MUST be a URI to an image (SHOULD be 16x16 PNG). `min` and `max` MUST match the associated `val` type and `min` MUST NOT exceed `max`. `precision` MUST be `xs:int`. `status` MUST be one of the defined status enum strings. `of`, `in` and `out` MUST be Contract Lists; values/arguments/results MUST implement all listed contracts. If a Server refuses writes to children, it MUST return an error response.
- **§ 4.3.1 Primitive types.**
  - `abstime` (§ 4.3.1.6): MUST contain a timezone offset; when `tz` is present, the offset MUST match the `tz` timezone.
  - `date` (§ 4.3.1.8) and `time` (§ 4.3.1.9): MUST omit any timezone offset and MUST NOT use a trailing `Z`; associate a timezone via the `tz` facet only.
  - `uri` (§ 4.3.1.10): Servers MUST use RFC 3986 URI syntax.
- **§ 4.3.3 `ref` and § 4.3.4 `err`.** Every `ref` MUST specify an `href` attribute (and SHOULD specify `is`, plus `of` when referencing an `obix:list`). Every `err` SHOULD include a human-readable `display` attribute.

### Lobby and server metadata

- **§ 5.1 Lobby Object and § 17.1.1.** Every OBIX Server MUST expose an `obix:Lobby` object containing: a `ref` to `about`, an `op` for `batch`, a `ref` to `watchService`, a `list` of `tagspaces`, a `list` of supported `encodings`, and a `list` of supported `bindings`.
- **§ 5.2 About.** `obixVersion` MUST be a dot-separated list of decimal numbers.
- **§ 5.3 Batch.** Batch requests MUST be processed semantically equivalently to invoking each sub-request individually, with a corresponding result object for each request even if execution stops on error.
- **§ 5.5.1 Tag Spaces and § 17.1.2.** Tag Spaces used by a Server MUST be declared in the Lobby `tagspaces` list of `uri` objects: each `uri` `name` is the Tag Space identifier used in `ts`, `val` is its reference URI, and it MUST include either a child `str` named `version` (if available) or a child `abstime` named `retrievedAt` with the retrieval date.
- **§ 5.5.3 Encodings and § 17.1.4.** Servers MUST list supported encodings in the Lobby `encodings` list as `str` objects whose values are MIME types. Implementations MUST support encoding negotiation per the active binding and return values per § 4.2.
- **§ 5.5.4 Bindings and § 17.1.3.** Servers MUST list supported bindings in the Lobby `bindings` list and MUST return `UnsupportedErr` for unsupported binding requests.

### Naming, URIs and Contracts

- **§ 6.1 Name.** Names SHOULD use ASCII letters, digits, `_` or `$` in lowerCamelCase, MUST NOT start with a digit, and MUST be unique among direct children of a parent object. The root object SHOULD NOT specify `name`.
- **§ 6.2 Href and § 6.4 Fragment URIs.** The root object of an OBIX document returned from a Read MUST have an absolute `href`. Any URI reference starting with `#` MUST be resolved to an object within the same OBIX document without an extra network retrieval.
- **§ 6.3 URI Normalization.** Implementations MUST follow RFC 3986 normalization rules; Clients MUST NOT assume any relationship between object `name` hierarchy and URI path structure (§ 6).
- **§ 7.2–7.6 Contracts.** Contract Lists MUST be space-separated URIs. Primitive types MUST use their own element tag (`<int/>`, never `<obj is="obix:int"/>`) and MUST NOT implement multiple value types (§ 7.3). An object declaring a Contract MUST satisfy both its explicit and implicit semantics (§ 7.4.1). Servers are REQUIRED to flatten inherited Contract Lists and Clients MUST consume flattened lists (§ 7.6.1).
- **§ 7.8 Lists and Feeds.** Elements specifying their own `is` attribute MUST be Contract-compatible with the list/feed `of` contract. If a list holds references, `obix:ref` SHOULD be first in `of`.

### Operations, Networking, Watches and Security

- **§ 8 Operations.** Operations are invoked via their own `href`, not their parent's `href`. Input and output objects MUST be Contract-compatible with `in` and `out`.
- **§ 10.1 Service Requests.** All bindings MUST preserve Read, Write, Invoke and Delete semantics:
  - Read (§ 10.1.1), successful Write (§ 10.1.2) and Invoke (§ 10.1.3) responses MUST return the object's complete extent (§ 9.3).
  - Unsuccessful Write (§ 10.1.2) and unsuccessful Delete (§ 10.1.4) MUST return an `err` object; successful Delete MUST return an empty response.
  - Write values for numbers with `unit` facets MUST be in the same units the Server specifies on Read (§ 10.1.2).
- **§ 12 Watches.**
  - Watch URIs (§ 12.4, § 12.4.1.1): Servers MUST echo each watched object's `href` using the exact string sent by the Client in `WatchIn` (no case or path normalization).
  - `Watch.add` (§ 12.4.1): MUST NOT return objects not requested in input URIs; a failing URI MUST NOT prevent processing subsequent URIs; invalid URIs report `err`.
  - `Watch.remove` (§ 12.4.2): removing all URIs MUST NOT automatically free the Watch.
  - `Watch.pollChanges` (§ 12.4.3) and `Watch.pollRefresh` (§ 12.4.4): `pollChanges` returns changed objects (never invalid URIs); `pollRefresh` MUST return all watched objects.
  - Watch Depth (§ 12.5): Servers MUST notify Clients of changes to any object within the watched object's extent (§ 9.3).
  - Server Pushed Watches (§ 12.2): lease time MUST NOT auto-remove the Watch; the Watch MUST be removed when the session terminates; `pollChanges` MUST return an empty list.
- **§ 16 Security.** Servers SHOULD return `err` with `obix:PermissionErr` when access is denied (or `BadUriErr` to avoid disclosing existence, § 16.1). Servers SHOULD apply permission-based degradation: hide unreadable objects, omit contracts whose children are unreadable, set `writable="false"` on non-writable objects, and set `null="true"` on non-invokable inherited `op` elements (§ 16.2).
- **§ 17.3 Conformance & Unknown Elements.** Clients and Servers MUST interoperate with baseline implementations (falling back from optional behaviors) and MUST ignore unknown elements and attributes (§ 17.3.1).

---

## Encodings for OBIX: Common Encodings Version 1.0

Source: https://docs.oasis-open.org/obix/obix-encodings/v1.0/cs01/obix-encodings-v1.0-cs01.html

- **§ 2.3 XML Encoding.** OBIX XML documents MUST be well-formed XML, SHOULD begin with an XML declaration, MUST NOT include a Document Type Declaration (`DOCTYPE`), and SHOULD declare the default XML namespace (`http://docs.oasis-open.org/obix/ns/201410/schema` in this spec; see OBIX 1.1 § 1.4 for the 201506 URI).
- **§ 2.4 XML Decoding.** Parsers MUST reject non-well-formed XML, are not required to process DTDs, and MUST ignore any unknown element or attribute regardless of namespace.
- **§ 2.6 Namespace Prefixes in Contract Lists.** The `obix` prefix is predefined to `http://docs.oasis-open.org/obix/ns/201410/def` (e.g. `obix:bool` -> `http://docs.oasis-open.org/obix/ns/201410/def/bool`). Documents SHOULD NOT redefine the `obix` prefix.
- **§ 3 OBIX Binary.** Textual encodings SHOULD be preferred unless bandwidth/CPU constraints warrant binary. Integer encoders SHOULD select the smallest signed encoding (`s1`/`s2`/`s4`/`s8`, § 3.3.2). MIME type: `application/x-obix-binary` (see REST Bindings 1.0 § 3.3).
- **§ 4 JSON Encoding.** Objects MUST follow the § 4.1 grammar. To preserve XML namespace info, prefixes SHOULD be normalized to full URIs before JSON encoding (§ 4.2). Clients requesting JSON MUST use MIME type `application/json` (§ 4.4).
- **§ 5 EXI Encoding.** EXI MUST use `bitPacked` alignment (§ 5.1.1) and preserve namespace declarations only (§ 5.1.2). Schema-informed EXI SHALL be used with the OBIX 1.1 schema for best compression (§ 5.3). Clients MUST use MIME type `application/exi` for non-schema-informed EXI and `application/x-obix-exi` for schema-informed EXI (§ 5.4).
- **§ 6 Conformance.** Compliant implementations MUST satisfy all MUST/REQUIRED rules and MUST specify their supported encodings.

---

## Bindings for OBIX: REST Bindings Version 1.0

Source: https://docs.oasis-open.org/obix/obix-rest/v1.0/cs01/obix-rest-v1.0-cs01.html

- **§ 2.2 HTTP Requests.**
  - Method mapping: Read -> `GET` (any object with `href`), Write -> `PUT` (any object with `href` and `writable="true"`), Invoke -> `POST` (any `op` object), Delete -> `DELETE` (any object with `href` and `writable="true"`).
  - The HTTP request URI MUST map to the target object's URI.
  - When an OBIX server processes a request, it MUST return HTTP status `200 OK`—even when the request failed at the OBIX layer and the response body is an `err` object.
- **§ 2.3 HTTP Content Negotiation.** OBIX resources MUST be encoded with MIME types defined by Common Encodings 1.0. Clients SHOULD send `Accept` on `GET` and MAY send `Content-Type` on `PUT`/`POST`. Servers SHOULD return `406 Not Acceptable` if the `Accept` or `Content-Type` MIME type is unsupported.
- **§ 2.4–2.5 HTTP Security and Localization.** Implementations SHOULD use standard HTTP authentication (RFC 2617) and HTTPS/TLS (RFC 2818, RFC 5246). If locale is not determined by authentication, Servers SHOULD use `Accept-Language`.
- **§ 3.2–3.5 CoAP Binding.** Same method mapping (`GET` = Read, `PUT` = Write, `POST` = Invoke, `DELETE` = Delete). Clients use CoAP Content-Format and Accept options mapped to MIME types; Servers SHOULD return `406` on unsupported types (§ 3.3). CoAP servers SHOULD support DTLS for security (§ 3.5) and MAY/SHOULD support CoAP Observe as a non-polling alternative to watches (§ 3.4, non-normative).
- **§ 4 Conformance.** Conforming REST Servers (§ 4.1) and Clients (§ 4.2) MUST implement all MUST/REQUIRED rules for their binding and MUST perform content negotiation per § 2.3 / § 3.3.

---

## Bindings for OBIX: WebSocket Bindings Version 1.0

Source: https://docs.oasis-open.org/obix/obix-websocket/v1.0/cs01/obix-websocket-v1.0-cs01.html

- **§ 2.1 Lobby.** Servers SHOULD announce the WebSocket binding in the Lobby `bindings` list.
- **§ 2.2.1 Connect Request.** Connect using `ws://` or `wss://` (with optional `?encoding=<name>`, e.g. `?encoding=json`; XML recommended as default). Upon successful connection, the Server MUST send the Lobby object as the response.
- **§ 2.2.2 Request, Response and Update Messages.**
  - Message wrapper contracts: `obix:Read`, `obix:Write`, `obix:Invoke`, `obix:Response`, `obix:Update`.
  - `obix:Read`, `obix:Write`, `obix:Invoke` and `obix:Response` MUST include a `rid` facet of type `xs:int` to correlate asynchronous responses with requests.
  - `obix:Request`, `obix:Response` and `obix:Update` objects MUST contain an `obj` or `list`.
- **§ 2.2.3 Watches.** Clients subscribe via `obix:WatchService.make` and `Watch.add`. While the WebSocket connection is open, the Server MAY push unsolicited changes using `obix:Update` messages per OBIX 1.1 § 12.2.
- **§ 2.3–2.4 Security and Localization.** Implementations SHOULD use TLS 1.2 (RFC 5246, `wss://`) and SHOULD localize `display`/`displayName` based on the authenticated user's locale.
- **§ 3.1 Server Conformance.** A conforming WebSocket Server MUST conform to OBIX 1.1 Server requirements, accept WebSocket connections, return the Lobby object on connect, support `obix:WatchService.make`, support `obix:Read`, `obix:Write`, `obix:Invoke`, `obix:Response` and `obix:Update`, and echo `rid` in `obix:Response`.
- **§ 3.2 Client Conformance.** A conforming WebSocket Client MUST conform to OBIX 1.1 Client requirements, support the § 2.2 request flow, and MUST generate request IDs (`rid`) for every `obix:Read`, `obix:Write` and `obix:Invoke` message.
