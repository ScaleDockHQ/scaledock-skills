# Versions and upgrades

Read this when choosing a target version across the OASIS BDXR family, reading a document written for SMP 1.0, or upgrading from SMP 1.0 to SMP 2.0. Sources: the OASIS Standard specification texts listed in [Sources](../SKILL.md#sources), checked 2026-12-10.

## Version lines

| Id         | Line     | Family | Status    | Revision                          | Summary                                                                    |
| ---------- | -------- | ------ | --------- | --------------------------------- | -------------------------------------------------------------------------- |
| `smp-2.0`  | SMP 2.0  | `smp`  | current   | OASIS Standard (14 February 2021) | Default Service Metadata Publishing line; CCTS modular schemas, XAdES opt. |
| `smp-1.0`  | SMP 1.0  | `smp`  | supported | OASIS Standard (01 August 2017)   | Widely deployed earlier SMP line; target only when a consumer requires it. |
| `bdxl-1.0` | BDXL 1.0 | `bdxl` | current   | OASIS Standard (01 August 2017)   | DNS U-NAPTR discovery of metadata and registration service root URLs.      |
| `xhe-1.0`  | XHE 1.0  | `xhe`  | current   | OASIS Standard (25 April 2021)    | Exchange Header Envelope for standalone envelopes and embedded headers.    |

Statuses: **current** is the default target for its family; **supported** is released and still a valid target when a named network or consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line.

## Which version to use

- **SMP**: Default to `smp-2.0` (SMP 2.0). Drop to `smp-1.0` (SMP 1.0) only when interoperating with a named network or consumer (such as an existing SMP 1.0 eDelivery/Peppol deployment) that requires SMP 1.0.
- **BDXL**: Always use `bdxl-1.0` (BDXL 1.0).
- **XHE**: Always use `xhe-1.0` (XHE 1.0).

## What changed

### SMP 2.0 (compared to SMP 1.0)

- **REST URI prefix (§ 5.4)**: Resources move from `/{identifier scheme}::{id}` and `/{identifier scheme}::{id}/services/{docType}` (SMP 1.0 § 3.4.1) to `./bdxr-smp-2/[{identifier scheme}::]{participant id}` and `./bdxr-smp-2/[{identifier scheme}::]{participant id}/services/{service ID}`.
- **HTTP Content-Type and 3xx handling (§ 5.2.1)**: `content-type` changes from `text/xml` (SMP 1.0 § 3.2.1) to `application/xml`; HTTP `3xx` redirection changes from SHOULD NOT to MUST NOT; server errors generalize from `500` to `5xx`.
- **REST binding identifier (§ 5.5)**: Changes from `http://docs.oasis-open.org/bdxr/ns/SMP/2016/05` (SMP 1.0 § 3.5) to `oasis-bdxr-smp-2`.
- **Modular CCTS schemas and XML namespaces (§ 4.2, § 6)**: Replaces the single `http://docs.oasis-open.org/bdxr/ns/SMP/2016/05` namespace (`bdx-smp-201605.xsd`) with modular CCTS namespaces under `http://docs.oasis-open.org/bdxr/ns/SMP/2/{ServiceGroup,ServiceMetadata,AggregateComponents,BasicComponents,ExtensionComponents,QualifiedDataTypes,UnqualifiedDataTypes}` (`ServiceGroup-2.0.xsd`, `ServiceMetadata-2.0.xsd`) and adds `<smb:SMPVersionID>2.0</smb:SMPVersionID>` (§ 4.3.1, § 4.3.2).
- **Direct enveloped signatures and canonicalization (§ 4.4.2, § 5.6.2.1, § 5.6.2.4)**: Removes the `<SignedServiceMetadata>` wrapper (SMP 1.0 § 2.3.5); signatures are embedded directly as final children of `<ServiceGroup>` or `<ServiceMetadata>`, canonicalization changes from `http://www.w3.org/TR/2001/REC-xml-c14n-20010315` to `http://www.w3.org/2006/12/xml-c14n11`, `SignatureMethod` / `DigestMethod` relax from MUST to SHOULD (`rsa-sha256` / `sha256`), and optional XAdES extensions are supported.
- **ProcessMetadata and redirects (§ 4.3.4, § 4.3.7)**: Redirects move into `ProcessMetadata` (mutually exclusive with one or more `Endpoint` elements) using `PublisherURI`, rather than a top-level `<ServiceInformation>` vs `<Redirect>` choice inside `<ServiceMetadata>`.
- **Case sensitivity (§ 3.5, § 4.3.5)**: Explicitly requires case-insensitive handling and lower-case folding unless an identifier scheme defines otherwise.

### BDXL 1.0

- OASIS Standard (01 August 2017). Pinned text: https://docs.oasis-open.org/bdxr/BDX-Location/v1.0/os/BDX-Location-v1.0-os.html.

### XHE 1.0

- OASIS Standard (25 April 2021). Pinned text: https://docs.oasis-open.org/bdxr/xhe/v1.0/os/xhe-v1.0-os-oasis.html.

## Upgrading

### SMP 1.0 (`smp-1.0`) to SMP 2.0 (`smp-2.0`)

1. **Update REST endpoints (§ 5.4, § 5.5)**: Serve resources under `./bdxr-smp-2/[{identifier scheme}::]{participant id}` and `./bdxr-smp-2/[{identifier scheme}::]{participant id}/services/{service ID}`, and update BDXL/service references to `oasis-bdxr-smp-2`.
2. **Update HTTP headers and status handling (§ 5.2.1)**: Change `Content-Type` from `text/xml` to `application/xml`, ensure no HTTP `3xx` redirects are emitted, and support `GET` and `HEAD` returning `200`, `404`, or `5xx`.
3. **Migrate XML schemas and namespaces (§ 4.3, § 6)**: Replace `http://docs.oasis-open.org/bdxr/ns/SMP/2016/05` with the `http://docs.oasis-open.org/bdxr/ns/SMP/2/*` namespaces, set `<smb:SMPVersionID>2.0</smb:SMPVersionID>`, and validate against `ServiceGroup-2.0.xsd` and `ServiceMetadata-2.0.xsd`.
4. **Restructure metadata and redirects (§ 4.3.4, § 4.3.6, § 4.3.7)**: Express endpoints and redirects inside `ProcessMetadata` (ensuring `ProcessMetadata` contains either `Redirect` or one or more `Endpoint` elements, never both) and enforce `ActivationDate < ExpirationDate`.
5. **Update XML digital signatures (§ 4.4.2, § 5.6.2.1)**: Remove `<SignedServiceMetadata>` wrapping, embed `<ds:Signature>` as the final child(ren) of `<ServiceGroup>` or `<ServiceMetadata>`, and switch canonicalization to `http://www.w3.org/2006/12/xml-c14n11`.
6. **Verify identifier handling (§ 3.3, § 3.5)**: Parse URLs before percent-decoding each path segment, and fold case-insensitive identifiers to lower case.

## Preview

No preview line is listed. The pinned OASIS Standards are the newest published lines this skill tracks.
