# Normative requirements (CAP 1.2)

Normative rules extracted from the OASIS Common Alerting Protocol Version 1.2 OASIS Standard (01 July 2010), `https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html`, and its XML Schema `https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2.xsd`, checked 2026-12-10. Key words follow `[RFC2119]` (§ 1.5).

## 1. General structure and terminology (§ 1.3, § 1.5, § 3.2)

- **Message hierarchy** (§ 1.3): A CAP message consists of an `<alert>` root element containing zero or more `<info>` blocks; each `<info>` may contain zero or more `<resource>` and `<area>` blocks. Messages with `<msgType>` of `"Alert"` SHOULD include at least one `<info>` element.
- **Coordinate pairs** (§ 1.5): A coordinate pair is a comma-delimited pair of unprojected decimal degrees in the form `latitude,longitude`. Southern latitudes and Western longitudes are signed negative with a leading `-`.
- **Null values** (§ 3.2): Unless explicitly constrained by the Data Dictionary or XML Schema, CAP elements MAY have null values. Implementers MUST check for this condition wherever it might affect application performance.

## 2. `<alert>` element and sub-elements (§ 3.2.1)

Element order MUST follow `CAP-v1.2.xsd` (§ 3.4):

1. **`<alert>`** (REQUIRED): MUST include the `xmlns` attribute referencing `urn:oasis:names:tc:emergency:cap:1.2`. MAY contain one or more `<info>` blocks.
2. **`<identifier>`** (REQUIRED): Sender-assigned unique message identifier. MUST NOT include spaces, commas, or restricted characters (`<` and `&`).
3. **`<sender>`** (REQUIRED): Globally unique originator identifier (e.g., based on an Internet domain name). MUST NOT include spaces, commas, or restricted characters (`<` and `&`).
4. **`<sent>`** (REQUIRED): Origination date/time in DateTime Data Type format (`YYYY-MM-DDThh:mm:ssXzh:zm`). Alphabetic timezone designators such as `Z` MUST NOT be used; UTC MUST be `-00:00`.
5. **`<status>`** (REQUIRED): One of `"Actual"`, `"Exercise"` (exercise identifier SHOULD appear in `<note>`), `"System"`, `"Test"`, or `"Draft"`.
6. **`<msgType>`** (REQUIRED): One of `"Alert"`, `"Update"`, `"Cancel"`, `"Ack"`, or `"Error"` (explanation SHOULD appear in `<note>`). `"Update"`, `"Cancel"`, `"Ack"`, and `"Error"` refer to earlier message(s) in `<references>`.
7. **`<source>`** (OPTIONAL): Text identifying the particular source (operator or device).
8. **`<scope>`** (REQUIRED): One of `"Public"`, `"Restricted"` (see `<restriction>`), or `"Private"` (see `<addresses>`).
9. **`<restriction>`** (CONDITIONAL): Text describing the distribution rule; used when `<scope>` is `"Restricted"`.
10. **`<addresses>`** (CONDITIONAL): REQUIRED when `<scope>` is `"Private"`, OPTIONAL when `<scope>` is `"Public"` or `"Restricted"`. Each recipient SHALL be identified by an identifier or address. Multiple space-delimited addresses MAY be included; addresses containing whitespace MUST be enclosed in double-quotes.
11. **`<code>`** (OPTIONAL, repeatable): User-defined special-handling flag/code.
12. **`<note>`** (OPTIONAL): Text describing purpose or significance (primarily for `<status>` `"Exercise"` and `<msgType>` `"Error"`).
13. **`<references>`** (OPTIONAL): Extended message identifier(s) of earlier CAP message(s) in the form `sender,identifier,sent`. Multiple references SHALL be separated by whitespace.
14. **`<incidents>`** (OPTIONAL): Referent incident identifier(s) for collation. Multiple identifiers SHALL be separated by whitespace; incident names containing whitespace SHALL be surrounded by double-quotes.

## 3. `<info>` element and sub-elements (§ 3.2.2)

Multiple `<info>` blocks are permitted within `<alert>`. If targeting of multiple `<info>` blocks in the same language overlaps, later blocks may expand but may not override corresponding values in earlier ones. Each set of `<info>` blocks with the same `<language>` SHALL be treated as a separate sequence.

1. **`<language>`** (OPTIONAL): Natural language tag per `[RFC 3066]`. If omitted or null, an implicit default of `"en-US"` SHALL be assumed.
2. **`<category>`** (REQUIRED, repeatable): One or more of `"Geo"`, `"Met"`, `"Safety"`, `"Security"`, `"Rescue"`, `"Fire"`, `"Health"`, `"Env"`, `"Transport"`, `"Infra"`, `"CBRNE"`, `"Other"`.
3. **`<event>`** (REQUIRED): Text denoting the type of the subject event.
4. **`<responseType>`** (OPTIONAL, repeatable): One or more of `"Shelter"`, `"Evacuate"`, `"Prepare"`, `"Execute"`, `"Avoid"`, `"Monitor"`, `"Assess"` (SHOULD NOT be used in public warning applications), `"AllClear"`, `"None"`.
5. **`<urgency>`** (REQUIRED): One of `"Immediate"`, `"Expected"`, `"Future"`, `"Past"`, `"Unknown"`.
6. **`<severity>`** (REQUIRED): One of `"Extreme"`, `"Severe"`, `"Moderate"`, `"Minor"`, `"Unknown"`.
7. **`<certainty>`** (REQUIRED): One of `"Observed"`, `"Likely"`, `"Possible"`, `"Unlikely"`, `"Unknown"`. For backward compatibility with CAP 1.0, deprecated `"Very Likely"` SHOULD be treated as equivalent to `"Likely"`.
8. **`<audience>`** (OPTIONAL): Text describing the intended audience.
9. **`<eventCode>`** (OPTIONAL, repeatable): System-specific `<valueName>` + `<value>` pair. Acronym `<valueName>` values SHOULD be all uppercase without periods (e.g., `SAME`, `FIPS`, `ZIP`).
10. **`<effective>`** (OPTIONAL): Effective date/time in DateTime Data Type format (no `Z`; UTC is `-00:00`). If omitted, effective time SHALL be assumed equal to `<sent>`.
11. **`<onset>`** (OPTIONAL): Expected start date/time of the event in DateTime Data Type format (no `Z`; UTC is `-00:00`).
12. **`<expires>`** (OPTIONAL): Expiry date/time in DateTime Data Type format (no `Z`; UTC is `-00:00`). If omitted, each recipient sets its own expiry policy.
13. **`<senderName>`** (OPTIONAL): Human-readable agency or authority name.
14. **`<headline>`** (OPTIONAL): Brief human-readable headline; SHOULD be direct and actionable (160 characters MAY be a useful target limit).
15. **`<description>`** (OPTIONAL): Extended human-readable event description.
16. **`<instruction>`** (OPTIONAL): Recommended action text; use multiple `<info>` blocks if different recipients need different instructions.
17. **`<web>`** (OPTIONAL): Full, absolute URI (`xs:anyURI`) for additional information.
18. **`<contact>`** (OPTIONAL): Contact text for follow-up and confirmation.
19. **`<parameter>`** (OPTIONAL, repeatable): System-specific `<valueName>` + `<value>` pair; acronym `<valueName>` values SHOULD be all uppercase without periods.

## 4. `<resource>` element and sub-elements (§ 3.2.3)

Multiple `<resource>` blocks MAY occur within `<info>`.

1. **`<resourceDesc>`** (REQUIRED): Human-readable description of the type and content of the resource file.
2. **`<mimeType>`** (REQUIRED): MIME content type and sub-type per `[RFC 2046]`.
3. **`<size>`** (OPTIONAL): Approximate size in bytes (`xs:integer`). For `<uri>`-based resources, `<size>` SHOULD be included if available.
4. **`<uri>`** (OPTIONAL): Full absolute URI to retrieve the resource, or a relative URI naming the content of a `<derefUri>` element in the same `<resource>` block.
5. **`<derefUri>`** (CONDITIONAL): Base64-encoded resource content for one-way data links.
   - Clients intended for one-way data links MUST support `<derefUri>`.
   - Senders MUST NOT use `<derefUri>` unless certain all direct clients can process it.
   - Forwarders onto a two-way network MUST strip `<derefUri>` and SHOULD extract the file and provide a retrievable `<uri>`.
6. **`<digest>`** (OPTIONAL): SHA-1 hash of the resource file per `[FIPS 180-2]`.

## 5. `<area>` element and sub-elements (§ 3.2.4)

Multiple `<area>` blocks are permitted; the target area for an `<info>` block is the union of all included `<area>` blocks. Within an `<area>`, multiple `<polygon>`, `<circle>`, or `<geocode>` elements also represent their union.

1. **`<areaDesc>`** (REQUIRED): Text description of the affected area.
2. **`<polygon>`** (OPTIONAL, repeatable): Whitespace-delimited list of `[WGS 84]` coordinate pairs. A minimum of 4 coordinate pairs MUST be present and the first and last coordinate pairs MUST be the same.
3. **`<circle>`** (OPTIONAL, repeatable): `[WGS 84]` central coordinate pair followed by a space and radius in kilometers.
4. **`<geocode>`** (OPTIONAL, repeatable): `<valueName>` + `<value>` pair (acronym `<valueName>` SHOULD be all uppercase without periods). For interoperability, SHOULD be used alongside equivalent `<polygon>` or `<circle>` geometry whenever possible.
5. **`<altitude>`** (OPTIONAL): Specific or minimum altitude (`xs:decimal`) in feet above mean sea level per `[WGS 84]`.
6. **`<ceiling>`** (CONDITIONAL): Maximum altitude (`xs:decimal`) in feet above mean sea level per `[WGS 84]`. MUST NOT be used except in combination with `<altitude>`.

## 6. Implementation notes (§ 3.3)

- **WGS 84** (§ 3.3.1): Geographic locations use `[WGS 84]` (equivalent to `EPSG:4326`, 2D). CAP assigns no coordinate-transformation responsibility.
- **DateTime Data Type** (§ 3.3.2): `<sent>`, `<effective>`, `<onset>`, and `<expires>` SHALL use `YYYY-MM-DDThh:mm:ssXzh:zm` where `X` is `+` or `-` (with `-` and `00:00` for UTC, e.g., `2002-05-30T14:30:10-00:00`).
- **Character entity references** (§ 3.3.3): HTML/character entity references (such as `&nbsp;`) are discouraged.
- **Digital signatures** (§ 3.3.4.1): `<alert>` MAY contain an Enveloped Signature per `[XMLSIG]` (`<Signature>` in the `[XMLSIG]` namespace as a child of `<alert>`). Other XML signature mechanisms MUST NOT be used. Processors MUST NOT reject a CAP message merely because they cannot verify its signature; they MUST continue processing and SHOULD inform the user of the validation failure.

## 7. Conformance (§ 4)

An implementation conforms if it satisfies all MUST and REQUIRED provisions of CAP 1.2 and of the specifically cited portions of its normative references (§ 4).

- **CAP V1.2 Message** (§ 4.2): An XML 1.0 document that (a) validates against `http://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2.xsd` and (b) satisfies all mandatory element-content and attribute requirements in Section 3.
- **CAP V1.2 Message Producer** (§ 4.3): A software entity constructed so that every XML document it produces where a CAP V1.2 Message is expected is a conforming CAP V1.2 Message.
- **CAP V1.2 Message Consumer** (§ 4.4): A software entity constructed to successfully validate and ingest any conforming CAP V1.2 Message.
