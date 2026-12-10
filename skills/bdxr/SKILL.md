---
name: bdxr
description: >-
  OASIS BDXR: discover endpoints and wrap business documents with SMP 2.0, SMP 1.0, BDXL 1.0, and XHE 1.0. Covers Service Metadata Publishing (SMP 2.0 current, SMP 1.0 supported), Business Document Metadata Service Location (BDXL 1.0), and Exchange Header Envelope (XHE 1.0). Use when implementing four-corner B2B/eDelivery discovery, DNS U-NAPTR lookup, SMP REST servers or clients, or XHE XML envelopes. Triggers: BDXR, SMP, BDXL, XHE, Service Metadata Publishing, U-NAPTR, Exchange Header Envelope.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# OASIS BDXR (SMP, BDXL, XHE)

The OASIS Business Document Exchange (BDXR) TC publishes the discovery and packaging specifications used in four-corner business document exchange networks: Service Metadata Publishing (SMP), Business Document Metadata Service Location (BDXL), and Exchange Header Envelope (XHE). With this skill the agent implements, validates, or reviews BDXL DNS U-NAPTR lookups, SMP REST publishers and lookup clients, and XHE XML headers or envelopes against the pinned OASIS Standards.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: BDXL DNS publisher or lookup client, SMP publisher or lookup client, or XHE producer or consumer.
- Target version: SMP 2.0 (default; SMP 1.0 is supported for networks that still require it), BDXL 1.0 (default), XHE 1.0 (default). See [`references/versions.md`](references/versions.md).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check the OASIS BDXR TC publications for a newer revision or version line, and update the pins.

## Invariants

1. **BDXL U-NAPTR discovery** (BDXL 1.0 § 2.2, § 2.4, § 4). Server-side DNS MUST support U-NAPTR (`Flags = "U"`, RFC 4848) records with normative service values (`Meta:SMP`, `Meta:CPPA`, `Register:SMP`, `Register:CPPA`, or `Meta:<standard>`); core-conformant lookup APIs MUST accept a DNS label-path and return U-NAPTR records with `order`, `pref`, `flags`, `service`, and `regexp`.
2. **SMP REST binding, HTTP methods, and status codes** (SMP 2.0 § 5.2.1, § 5.4; SMP 1.0 § 3.2.1, § 3.4.1). SMP REST implementations MUST support `GET` and `HEAD`, return `200`, `404`, and `5xx` (`500` in SMP 1.0), and MUST NOT use HTTP `3xx` redirection in SMP 2.0 (SHOULD NOT in SMP 1.0). SMP 2.0 uses `content-type: application/xml` and `./bdxr-smp-2/...` URIs; SMP 1.0 uses `content-type: text/xml` and `/{scheme}::{id}` URIs.
3. **SMP XML encoding and schema validity** (SMP 2.0 § 5.3, § 6; SMP 1.0 § 3.3, § 4). XML documents returned by HTTP `GET` MUST be well-formed XML 1.0, UTF-8 encoded, begin with `<?xml` declaring `encoding="UTF-8"`, and conform to the published XSD schemas (`ServiceGroup-2.0.xsd` and `ServiceMetadata-2.0.xsd` for SMP 2.0; `bdx-smp-201605.xsd` for SMP 1.0).
4. **SMP identifier encoding and case folding** (SMP 2.0 § 3.3, § 3.5, § 3.6.3, § 3.7.3; SMP 1.0 § 2.4.3). Each URL path segment between slashes MUST be percent-encoded individually without encoding literal slashes; SMP implementations MUST parse the URL before decoding percent-encoded characters. Unless a scheme specifies otherwise, SMP 2.0 identifiers MUST be treated as case-insensitive and folded to lower case.
5. **SMP ProcessMetadata exclusivity and single-hop redirects** (SMP 2.0 § 2.1.3, § 4.3.4, § 4.3.7; SMP 1.0 § 2.1.3, § 2.3.4.1). In SMP 2.0, `ProcessMetadata` MUST contain either a `Redirect` element or one or more `Endpoint` elements, never both. Clients MUST follow a `Redirect` to the destination SMP and SHOULD NOT follow a second redirect to avoid cycles.
6. **SMP enveloped XML signatures** (SMP 2.0 § 4.4.2, § 5.6.2.1; SMP 1.0 § 2.3.5, § 3.6.2.1). Signatures MUST be enveloped `<ds:Signature>` elements using transform `http://www.w3.org/2000/09/xmldsig#enveloped-signature` and `<ds:KeyInfo>/<ds:X509Data>/<ds:X509Certificate>` (Base64 DER). SMP 2.0 embeds signatures as the final children of `<ServiceGroup>` or `<ServiceMetadata>` with canonicalization `http://www.w3.org/2006/12/xml-c14n11`; SMP 1.0 wraps `<ServiceMetadata>` in `<SignedServiceMetadata>` with `http://www.w3.org/TR/2001/REC-xml-c14n-20010315` and REQUIRED `rsa-sha256` / `sha256`.
7. **SMP non-breaking extensions** (SMP 2.0 § 4.4.1.1, § 6; SMP 1.0 § 2.3.2.1, § 4). Publishers MUST NOT emit extensions that a client is required to understand to locate or call a service; extensions SHALL NOT contradict or cause non-conformance with the specification.
8. **XHE semantic conformance and payload rules** (XHE 1.0 § 4, § 5.1, § 5.2). All XHE semantic components outside payload or extension content SHALL NOT be empty. Standalone XHE envelopes SHALL give every payload item either payload content or a payload external reference (never both, never neither); embedded XHE headers SHALL omit both on the first payload item (which describes the bounding document) and enforce XOR on subsequent items. Each payload content SHALL be either a non-empty string of text or a single XML element, never mixed.

## Workflow

1. **Pick the target specs and versions.** Select the BDXR family members needed (BDXL 1.0, SMP 2.0 or SMP 1.0, XHE 1.0). Default to SMP 2.0 unless a named network or consumer requires SMP 1.0.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target spec(s) and version line(s) are recorded.
2. **Apply the pinned normative requirements.** Walk the requirements for the selected spec(s) and role in [`references/requirements.md`](references/requirements.md) and implement each applicable rule.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Every applicable requirement is implemented or explicitly marked out of scope for the role, with its section citation.
3. **Upgrade SMP 1.0 to SMP 2.0** (only when asked). Follow the SMP 1.0 to SMP 2.0 upgrade checklist in [`references/versions.md`](references/versions.md).
   -> [`references/versions.md`](references/versions.md)
   ✓ Updated URIs, HTTP `content-type`, XML namespaces, `SMPVersionID`, signatures, and BDXL/SMP binding reference validate against SMP 2.0.

## Verify before done

- [ ] Artifact cites the target version line(s) and revision(s) from [Sources](#sources).
- [ ] Every applicable requirement in [`references/requirements.md`](references/requirements.md) holds for the chosen role.
- [ ] XML instances declare UTF-8, use the exact OASIS namespaces for the target version, and validate against the published XSDs.
- [ ] URL path segments are percent-encoded per segment without encoding literal slashes, and XMLDSIG rules match the target SMP version.

## Reference index

- **`references/versions.md`**: version lines across SMP, BDXL, and XHE, how to choose between SMP 2.0 and SMP 1.0, what changed in SMP 2.0, and upgrade steps. Load for steps 1 and 3.
- **`references/requirements.md`**: normative requirements with section citations from SMP 2.0, SMP 1.0, BDXL 1.0, and XHE 1.0. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>`, for example `ubl` for OASIS Universal Business Language payloads carried in XHE or discovered via SMP.

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Service Metadata Publishing (SMP) Version 2.0](https://docs.oasis-open.org/bdxr/bdx-smp/v2.0/os/bdx-smp-v2.0-os.html): OASIS Standard, OASIS Standard (14 February 2021), checked 2026-12-10.
- [Service Metadata Publishing (SMP) Version 1.0](https://docs.oasis-open.org/bdxr/bdx-smp/v1.0/os/bdx-smp-v1.0-os.html): OASIS Standard, OASIS Standard (01 August 2017), checked 2026-12-10.
- [Business Document Metadata Service Location Version 1.0](https://docs.oasis-open.org/bdxr/BDX-Location/v1.0/os/BDX-Location-v1.0-os.html): OASIS Standard, OASIS Standard (01 August 2017), checked 2026-12-10.
- [Exchange Header Envelope (XHE) Version 1.0](https://docs.oasis-open.org/bdxr/xhe/v1.0/os/xhe-v1.0-os-oasis.html): OASIS Standard, OASIS Standard (25 April 2021), checked 2026-12-10.
