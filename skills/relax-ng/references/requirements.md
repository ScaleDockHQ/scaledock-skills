# Normative requirements

Every requirement below is derived from the pinned OASIS RELAX NG Committee Specifications (checked 2026-12-10) with its exact section reference.

## RELAX NG 1.0

Source: https://www.oasis-open.org/committees/relax-ng/spec-20011203.html

### Data model (§ 2)

- Both schemas and XML instances must be well-formed XML 1.0 documents conforming to XML Namespaces (§ 2).
- The data model is built from the unique XML Infoset where `[all declarations processed]` is true and there are no unexpanded entity reference information items (§ 2).
- An element consists of a name `(namespace URI, NCName)`, a context `(base URI, namespace map)`, an unordered set of attributes, and an ordered sequence of children (elements and non-empty strings, never two consecutive strings). An absent namespace is represented by the empty string `""` (§ 2).

### Full syntax (§ 3)

- All RELAX NG elements are qualified with namespace URI `http://relaxng.org/ns/structure/1.0` (§ 3).
- Any element may carry `ns` (any string) and `datatypeLibrary` (an absolute `anyURI` with no fragment identifier, or `""`) (§ 3).
- Foreign attributes (namespace URI neither `""` nor `http://relaxng.org/ns/structure/1.0`) are allowed on any element. Foreign child elements (namespace URI not `http://relaxng.org/ns/structure/1.0`) are allowed on any element other than `value`, `param`, and `name` (§ 3).
- Whitespace-only text children (`#x20`, `#x9`, `#xD`, `#xA`) are allowed anywhere; leading/trailing whitespace is allowed in `name`, `type`, and `combine` attributes and in `name` element content (§ 3).

### Simplification rules and constraints (§ 4)

Simplification applies rules § 4.1–§ 4.21 in order at the data model level:

- **§ 4.1 Annotations**: Remove all foreign attributes and foreign elements (after `xml:base` has contributed to the infoset base URI).
- **§ 4.2 Whitespace**: Remove whitespace-only text children from every element except `value` and `param`; trim leading/trailing whitespace from `name`, `type`, `combine` attributes and `name` element content.
- **§ 4.3 `datatypeLibrary`**: Escape disallowed characters per XLink § 5.4; inherit `datatypeLibrary` from the nearest ancestor (default `""`) onto `data` and `value`; remove `datatypeLibrary` from all other elements.
- **§ 4.4 `value/@type`**: A `value` without `type` gets `type="token"` and `datatypeLibrary=""`.
- **§ 4.5 `href`**: Escape and resolve `href` on `externalRef` and `include` against the element's base URI per RFC 2396 § 5.2. Parse `application/xml` and `text/xml` per RFC 3023 (honoring `charset`). `href` must not contain a fragment identifier unless the media type registration defines fragment identifiers (RFC 3023 does not for XML).
- **§ 4.6 `externalRef`**: Referenced element must match `pattern`; recursive simplification must not loop on the same `href`; an `ns` attribute on `externalRef` is transferred if the target has none.
- **§ 4.7 `include`**: Referenced element must be a `grammar`; recursive simplification must not loop on the same `href`. Every `start` or `define` component inside `include` must override an existing `start` or same-named `define` in the included grammar (which is removed before merging).
- **§ 4.8 `name` attribute**: Convert `@name` on `element` and `attribute` into a `<name>` child; on `attribute` without `@ns`, add `ns=""` to `<name>`.
- **§ 4.9 `ns` attribute**: Inherit `ns` from nearest ancestor (default `""`) onto `name`, `nsName`, and `value` (without URI escaping), then remove `ns` from all other elements. Because `externalRef`/`include` resolve before § 4.9, `ns` is inherited into external schemas while `datatypeLibrary` is not.
- **§ 4.10 QNames**: Strip prefix from `<name>` and replace its `ns` attribute with the in-scope namespace mapping for that prefix (which must exist).
- **§ 4.11–§ 4.15 Structural desugaring**: Unwrap `div` (§ 4.11); wrap multiple children into `group` (or `choice` in `except`), add `<text/>` to single-child `attribute`, and binarize `choice`/`group`/`interleave` (§ 4.12); rewrite `mixed` to `interleave` with `text` (§ 4.13), `optional` to `choice` with `empty` (§ 4.14), and `zeroOrMore` to `choice` of `oneOrMore` and `empty` (§ 4.15).
- **§ 4.16 Constraints** (checked even on unreachable or `notAllowed` branches):
  - `anyName/except` must not contain any `anyName` descendant; `nsName/except` must not contain any `nsName` or `anyName` descendant.
  - Under `attribute`'s name class, `<name ns="">xmlns</name>` is forbidden, and no `name` or `nsName` may have `ns="http://www.w3.org/2000/xmlns"`.
  - Every `data` or `value` must name a valid datatype in its `datatypeLibrary`, and `data` parameters must be allowed by that datatype.
- **§ 4.17 `combine` attribute**: Within a `grammar`, at most one `define` of a given name (and at most one `start`) may omit `combine`, and `choice` and `interleave` must not be mixed for the same name (or `start`).
- **§ 4.18 `grammar` flattening**: Every `ref` must match a `define` in its in-scope `grammar`, and every `parentRef` must match a `define` in the enclosing grammar of its in-scope `grammar`. Every `grammar` must have a `start` child.
- **§ 4.19 `define` and `ref`**: Remove unreachable `define`s; lift every `element` into its own `define`; expand every `ref` whose target is not an `element` — this expansion must not loop (recursion must pass through an `element` pattern).
- **§ 4.20–§ 4.21**: Normalize `notAllowed` (§ 4.20) and `empty` (§ 4.21) to reach the simple syntax (§ 5).

### Semantics and built-in datatypes (§ 6)

- The built-in datatype library (`datatypeLibrary=""`) defines exactly two datatypes, `string` and `token`, neither accepting parameters (§ 6.2.9). Both allow any string; `string` compares equality identically, while `token` compares after `normalizeWhiteSpace` (trimming leading/trailing whitespace and collapsing internal whitespace runs to a single space).
- `list` splits a string into whitespace-delimited non-empty tokens and matches the resulting sequence of strings against its child pattern (§ 6.2.10).
- An element `e` is valid with respect to a schema if, with an empty attribute set, it matches the grammar's `start` pattern (§ 6.3).

### Restrictions on the simple syntax (§ 7)

After simplification to § 5 simple syntax, a correct schema must satisfy:

- **§ 7.1 Contextual restrictions** (prohibited paths):
  - § 7.1.1 `attribute`: `attribute//ref`, `attribute//attribute`.
  - § 7.1.2 `oneOrMore`: `oneOrMore//group//attribute`, `oneOrMore//interleave//attribute`.
  - § 7.1.3 `list`: `list//list`, `list//ref`, `list//attribute`, `list//text`, `list//interleave`.
  - § 7.1.4 `data/except`: `data/except//attribute`, `data/except//ref`, `data/except//text`, `data/except//list`, `data/except//group`, `data/except//interleave`, `data/except//oneOrMore`, `data/except//empty` (so `data/except` may contain only `data`, `value`, and `choice`).
  - § 7.1.5 `start`: `start//attribute`, `start//data`, `start//value`, `start//text`, `start//list`, `start//group`, `start//interleave`, `start//oneOrMore`, `start//empty`.
- **§ 7.2 String sequences (content-types)**: Every pattern used as element content must have a content-type (`empty`, `complex`, or `simple`). `empty` is groupable with anything, `complex` is groupable with `complex`, and `simple` (`data`, `value`, `list`) is not groupable with `complex` (`ref`, `text`) or `simple` inside `group`, `interleave`, or `oneOrMore` (outside `list`).
- **§ 7.3 Attributes**: In `group(p1, p2)` or `interleave(p1, p2)`, no name may match an `attribute` name class in both `p1` and `p2`. Any `attribute` containing `anyName` or `nsName` must have a `oneOrMore` ancestor.
- **§ 7.4 Interleave**: In `interleave(p1, p2)`, no name may match an `element` referenced by `ref` in both `p1` and `p2`, and `text` must not occur in both `p1` and `p2`.

### Conformance (§ 8)

- A conforming validator must determine for any XML document whether it is a correct RELAX NG schema, and for any XML document and correct schema whether the document is valid (§ 8).
- Only the built-in datatype library (§ 6.2.9) is required; validators should document supported external datatype libraries and URI retrieval capabilities (§ 8).

---

## RELAX NG Compact Syntax 1.0

Source: https://www.oasis-open.org/committees/relax-ng/compact-20021121.html

### Syntax and operators (§ 2)

- Start symbol is `topLevel ::= decl* (pattern | grammarContent*)` (§ 2).
- Keywords (`attribute`, `default`, `datatypes`, `div`, `element`, `empty`, `external`, `grammar`, `include`, `inherit`, `list`, `mixed`, `namespace`, `notAllowed`, `parent`, `start`, `string`, `text`, `token`) must be quoted with `\` when used as identifiers, though not when used as element/attribute names or datatype parameter names (§ 2).
- There is no operator precedence among `|`, `&`, `,`, and `-` in patterns, or between `|` and `-` in name classes; parentheses are mandatory when mixing them (§ 2).
- `include` and `external` take a URI reference to a compact-syntax grammar (§ 2).
- String literals concatenate `literalSegment`s with `~`; newlines are only permitted inside triple-quoted (`"""..."""` or `'''...'''`) segments (§ 2).

### Declarations (§ 4)

- `xsd` is predeclared as `datatypes xsd = "http://www.w3.org/2001/XMLSchema-datatypes"`; `xml` is predeclared as `namespace xml = "http://www.w3.org/XML/1998/namespace"` (§ 4).
- `default namespace` applies to unprefixed element names (never attributes); if omitted, `default namespace = inherit` is assumed (§ 4).
- `inherit` in a namespace declaration or `inherit = prefix` on `include`/`external` controls `ns` inheritance (§ 4).

### Annotations (§ 5)

- Initial annotations `[ attr="val" elem[...] ]` precede a pattern, `param`, `nameClass`, `grammarContent`, or `includeContent` (§ 5.1).
- `##` comments emit `a:documentation` elements in `http://relaxng.org/ns/compatibility/annotations/1.0`; adjacent `##` lines without blank lines merge into one element, and `##` comments must precede `[...]` annotations (§ 5.2).
- Following annotations use `>> annotationElement` (§ 5.3); grammar annotations appear directly inside `grammarContent`/`includeContent` (quoting keyword names with `\`) (§ 5.4).

### Formal constraints (App. A.1)

A textual object is a correct Compact Syntax schema iff it matches the App. A.1 grammar, satisfies all formal constraints, and translates to a correct RELAX NG 1.0 schema:

- **valid prefix**: `namespacePrefix` must not be `xmlns`.
- **xml prefix / xml namespace URI**: `xml` must map only to `http://www.w3.org/XML/1998/namespace`, and no other prefix may map to it.
- **xsd prefix**: `datatypes xsd` must map only to `http://www.w3.org/2001/XMLSchema-datatypes`.
- **datatypes URI**: `datatypes` URI must be a legal `datatypeLibrary` value per RELAX NG 1.0 § 3.
- **duplicate declaration**: No duplicate `namespace` prefix, `default namespace`, or `datatypes` prefix declarations.
- **single element**: A top-level pattern must not translate to more than one element.
- **unqualified name**: A foreign attribute name must not have an empty namespace URI.
- **RELAX NG namespace URI**: Foreign elements and foreign attributes must not use `http://relaxng.org/ns/structure/1.0`.
- **xmlns namespace URI**: Annotation attributes must not use `http://www.w3.org/2000/xmlns`.
- **duplicate attributes**: No two attributes in the same annotation block may share namespace URI and local name.
- **annotation inherit**: A prefixed annotation name must not resolve to `inherit`.
- **any URI**: `external` and `include` literals must satisfy RELAX NG 1.0 § 3 `anyURI`.

### Lexical stages (App. A.2)

Tokenization runs in five consecutive stages:

1. **Character encoding (App. A.2.1)**: Use external metadata (e.g. MIME `charset`) if present; else detect UTF-16LE (`#xFF #xFE`) or UTF-16BE (`#xFE #xFF`); else UTF-8.
2. **BOM stripping (App. A.2.2)**: Remove leading `#xFEFF` if present.
3. **Newline normalization (App. A.2.3)**: Normalize `#xA`, `#xD` not followed by `#xA`, and `#xD #xA` to a newline marker.
4. **Escape interpretation (App. A.2.4)**: Replace `\x{N}` (one or more `x`s, hex `N`) with Unicode code point `N`; `N` must match XML 1.0 `Char`; unclosed/invalid `\x{` is an error; replacement is non-recursive and produces characters (not newline markers) for `\x{A}`/`\x{D}`.
5. **Tokenization (App. A.2.5)**: Longest-match tokenization into BNF terminals.

### Conformance (§ 6)

- **Validator (§ 6.1)**: Determines schema correctness per App. A and instance validity against the XML translation (subject to RELAX NG 1.0 § 8).
- **Structure preserving translator (§ 6.2)**: Outputs XML strictly equivalent to App. A (identical after RELAX NG 1.0 § 4.2, 4.3, 4.4, 4.8, 4.9, 4.10, ignoring base URI).
- **Non-structure preserving translator (§ 6.3)**: Outputs XML loosely equivalent to App. A (identical after full RELAX NG 1.0 § 4 simplification up to definition reordering/renaming, ignoring context).

---

## RELAX NG DTD Compatibility 1.0

Source: https://www.oasis-open.org/committees/relax-ng/compatibility-20011203.html

### Namespaces and conformance (§ 1, § 2)

- Annotation namespace: `http://relaxng.org/ns/compatibility/annotations/1.0` (conventional prefix `a`) (§ 1).
- Datatype library URI: `http://relaxng.org/ns/compatibility/datatypes/1.0` (§ 4).
- Three independent features are defined: **attribute default values** (compatibility, infoset modification), **ID/IDREF/IDREFS** (compatibility, soundness, infoset modification), and **documentation** (compatibility only) (§ 2).
- **Level 1** checks compatibility and (for IDs) soundness; **Level 2** additionally supplies infoset modification information (§ 2).
- Compatibility never affects RELAX NG correctness, and soundness is completely independent of RELAX NG validity (§ 2).

### Attribute default values (§ 3)

Specified via `a:defaultValue` on a RELAX NG `attribute` element (preserved during simplification for compatibility checking). A correct schema is compatible iff, after simplification, for every `attribute` with `a:defaultValue`:

- Its first child is `<name>`, and the containing `element`'s first child is `<name>`.
- The `a:defaultValue` value matches the `attribute`'s pattern.
- The `attribute`'s pattern contains no `data` or `value` with a context-dependent datatype.
- It has at least one `choice` ancestor, and every `choice` ancestor has an `empty` child.
- Every competing `define` (whose element name class overlaps) also defines an `attribute` with the same name and identical `a:defaultValue`.

Infoset modification adds the missing attribute with `[normalized value]` equal to `a:defaultValue` when the element matches the simplified element name and lacks that attribute (§ 3).

### ID, IDREF, and IDREFS (§ 4)

- Datatypes `ID`, `IDREF`, and `IDREFS` in `http://relaxng.org/ns/compatibility/datatypes/1.0` have ID-types `ID`, `IDREF`, `IDREFS` respectively. Validation semantics: `ID`/`IDREF` allow a single `NCName` with optional surrounding whitespace; `IDREFS` allows one or more whitespace-separated `NCName`s; equality matches built-in `token` (§ 4).
- Compatibility: after simplification, every `data` or `value` with a non-null ID-type must have an `attribute` parent whose first child is `<name>`, inside an `element` whose first child is `<name>`, and every competing `attribute` element must specify a datatype with the same ID-type (§ 4).
- Soundness: for every instance attribute with non-null ID-type, splitting on whitespace yields length 1 (`ID`/`IDREF`) or `>= 1` (`IDREFS`), all `ID` tokens are unique across the instance, and every `IDREF`/`IDREFS` token matches an `ID` token in the instance (§ 4).
- Infoset modification: sets `[attribute type]` to `ID`, `IDREF`, or `IDREFS` and normalizes `[normalized value]` with `normalizeWhiteSpace` (§ 4).

### Documentation (§ 5)

- `a:documentation` provides human-readable documentation; if it has no preceding RELAX NG sibling element it applies to its parent, otherwise to its nearest preceding RELAX NG sibling (§ 5).
- Compatibility: every `a:documentation` must have no child elements, no attributes in `""`, `http://relaxng.org/ns/structure/1.0`, or `http://relaxng.org/ns/compatibility/annotations/1.0`, and any preceding RELAX NG sibling must be an element that disallows child elements (`value`, `param`, or `name`) (§ 5).
- No soundness relationship and no infoset modification (§ 5).
