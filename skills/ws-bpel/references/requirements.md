# Requirements from the pinned text

These normative requirements were read from the pinned OASIS specifications on 2026-12-10. Apply every requirement that matches the role (process author, static analyzer, or processor). Section numbers match the published documents.

## WS-BPEL 2.0

Source: https://docs.oasis-open.org/wsbpel/2.0/OS/wsbpel-v2.0-OS.html

### Notational conventions and static analysis

- **§ 2 (Notational Conventions).** The upper case keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" are interpreted as described in RFC 2119.
- **§ 4 (Static Analysis of a Business Process).** Conformant implementations MUST perform the basic static analysis listed in Appendix B to detect and reject process definitions that fail any of those static analysis checks. Extra non-specified static analysis checks SHOULD be configurable so they can be disabled.

### Process structure, extensibility, imports, and lifecycle

- **§ 5.2 (The Structure of a Business Process, SA00003).** If `exitOnStandardFault` of a `<scope>` or `<process>` is `"yes"`, the process MUST exit immediately (as if `<exit>` were reached) on any WS-BPEL standard fault other than `bpel:joinFailure`, and a fault handler explicitly targeting WS-BPEL standard faults MUST NOT be used in that scope (statically enforced).
- **§ 5.2 (Query/Expression Languages, SA00004).** If any referenced `queryLanguage` or `expressionLanguage` is unsupported by the WS-BPEL processor, the processor MUST reject the submitted process definition.
- **§ 5.2 (PortType Matching, SA00005).** If the optional `portType` attribute is included on `<receive>`, `<reply>`, or `<invoke>`, its value MUST match the `portType` implied by the `partnerLink` and role.
- **§ 5.3 (Language Extensibility, SA00009).** Unsupported mandatory extensions MUST cause rejection of the process definition; unsupported optional extensions MUST be ignored. Extensions MUST NOT contradict the semantics of any element or attribute defined by WS-BPEL.
- **§ 5.4 (Document Linking, SA00010–SA00014, SA00053–SA00054).** A process MUST `<import>` all XML Schema and WSDL definitions it uses, including types, elements, port types, messages, `<vprop:property>`, and `<vprop:propertyAlias>`. `importType` MUST be `"http://www.w3.org/2001/XMLSchema"` for XML Schema 1.0 and `"http://schemas.xmlsoap.org/wsdl/"` for WSDL 1.1. If `namespace` is specified, imported definitions MUST be in that namespace; if omitted, they MUST have no target namespace. Documents imported by an imported document MUST NOT be transitively imported. Conflicting definitions of a used component MUST be rejected.
- **§ 5.5 (Lifecycle of an Executable Business Process, SA00015).** Each executable business process MUST contain at least one start activity (`<receive>` or `<pick>` with `createInstance="yes"`). If multiple start activities contain `<correlationSet>`s, all such activities MUST share at least one common `<correlationSet>`.

### Partner links, variables, expressions, and assignment

- **§ 6.2 (Partner Links, SA00016–SA00018).** A `<partnerLink>` MUST specify `myRole`, `partnerRole`, or both (statically enforced). `initializePartnerRole` MUST NOT be used on a partner link without `partnerRole`. Partner link names MUST be unique within the immediately enclosing scope.
- **§ 8.1 (Variables, SA00023–SA00025).** A `<variable>` name MUST be unique within its immediately enclosing scope and MUST be an NCName that MUST NOT contain `"."`. Exactly one of `messageType`, `type`, or `element` MUST be specified.
- **§ 8.2 (Query and Expression Languages).** WS-BPEL implementations MUST support XPath 1.0 (`urn:oasis:names:tc:wsbpel:2.0:sublang:xpath1.0`). Unhandled language faults MUST throw `bpel:subLanguageExecutionFault`.
- **§ 8.2.2 & § 8.2.4–§ 8.2.6 (XPath 1.0 Bindings, SA00028–SA00029).** `messageType` variables MUST be manifested in XPath as `<variableName>.<partName>`. When XPath 1.0 is used as an expression language, the `LocationPath` production MUST NOT be used (statically enforced). In join conditions (SA00028) and property-alias/copy query languages (SA00029), WS-BPEL extension functions MUST NOT be available.
- **§ 8.4 (Assignment, SA00033–SA00034).** A `to-spec` MUST return an lvalue or throw `bpel:selectionFailure`. When a variable is defined with an XML Schema type or element, the `part` attribute MUST NOT be used. Reading an uninitialized `partnerRole` EPR MUST throw `bpel:uninitializedPartnerRole`.
- **§ 8.4.1–§ 8.4.3 (Copy Selection, Replacement, Type Compatibility, SA00042–SA00043).** Selection results of `from-spec` and `to-spec` MUST be an Element Information Item (EII), Attribute Information Item (AII), or Text Information Item (TII), otherwise `bpel:selectionFailure` MUST be thrown. If `ignoreMissingFromData="no"` (default), both sides MUST select exactly one item. `keepSrcElementName` is only applicable when both sides are EIIs (SA00042). Source and destination MUST have compatible types (SA00043), or `bpel:mismatchedAssignmentFailure` MUST be thrown.

### Correlation and basic activities

- **§ 9.2 (Declaring and Using Correlation Sets, SA00045).** Properties used in a `<correlationSet>` MUST be XML Schema simple types (statically enforced). Once initiated, property values MUST remain identical across all operations carrying the correlation set within its scope; violations throw `bpel:correlationViolation`.
- **§ 10.3 (Invoke, SA00048).** Invoking a `partnerLink` with an uninitialized `partnerRole` EPR MUST throw `bpel:uninitializedPartnerRole`. `inputVariable` and `outputVariable` MUST match the WSDL operation's message types (or a matching single-element-part shortcut). WSDL faults returned by request-response invocations MUST be identified by the QName formed from the portType target namespace and fault name.
- **§ 10.4 (Receive and Reply, SA00058).** The initial start activity MUST complete before any other start activities execute. `variable` MUST match the operation's input (`<receive>`) or output (`<reply>`) message type (or single-element-part shortcut). A process instance MUST NOT simultaneously enable two or more `<receive>` activities for the same `partnerLink`, `portType`, `operation`, and `correlationSet`s (`bpel:conflictingReceive`).
- **§ 10.4.1 (Message Exchanges, SA00060–SA00061).** Where execution can produce simultaneous inbound-message/`<reply>` pairs on the same `partnerLink` and `operation`, the process MUST disambiguate them using `messageExchange` resolving to an enclosing scope. A `<reply>` with no matching open inbound message activity MUST throw `bpel:missingRequest`.
- **§ 10.6 (Throw).** A fault thrown by `<throw>` MUST be identified with a QName.

### Structured activities

- **§ 11.5 (Pick, SA00062–SA00063).** Each `<pick>` MUST include at least one `<onMessage>`. When `createInstance="yes"`, all events in `<pick>` MUST be `<onMessage>` events (no `<onAlarm>`).
- **§ 11.6.1–§ 11.6.3 (Flow and Links, SA00064–SA00072).** `<link>` names MUST be unique within their enclosing `<flow>`. A link MUST NOT cross the boundary of a repeatable construct (`<while>`, `<repeatUntil>`, `<forEach>`, `<eventHandlers>`) or `<compensationHandler>` (SA00070); links crossing `<catch>`, `<catchAll>`, or `<terminationHandler>` MUST be outbound only (SA00071). Links MUST NOT create control cycles (SA00072). A target activity MUST NOT start until all incoming link statuses are determined and its join condition is evaluated; a false join condition throws `bpel:joinFailure` unless `suppressJoinFailure="yes"` (Dead-Path Elimination).
- **§ 11.7 (ForEach, SA00074–SA00076).** `<startCounterValue>` and `<finalCounterValue>` MUST evaluate to `xsd:unsignedInt` (otherwise `bpel:invalidExpressionValue`). The child activity of `<forEach>` MUST be a `<scope>`, and that scope MUST NOT explicitly declare a variable with the same name as `counterName` (SA00076). If the completion condition exceeds `N+1` branches, `bpel:invalidBranchCondition` MUST be thrown.

### Scopes and handlers

- **§ 12.2 (Message Exchange Handling).** When a scope's primary activity and event handlers (or fault/compensation handler) complete without unhandled faults, the processor MUST check for orphaned open inbound message activities declared in that scope and throw `bpel:missingReply` if any remain.
- **§ 12.4.3–§ 12.4.4 (Compensation Handlers, SA00077–SA00079, SA00092).** A scope's compensation handler is installed only upon successful completion. `<compensate>` and `<compensateScope>` MUST only be used within `<catch>`, `<catchAll>`, `<compensationHandler>`, and `<terminationHandler>`. `<compensateScope target="...">` MUST reference an immediately enclosed scope or `<invoke>` with a fault/compensation handler. Loop iterations compensated by name MUST run in reverse order.
- **§ 12.5 (Fault Handlers, SA00080–SA00081, SA00093).** `<faultHandlers>` MUST contain at least one `<catch>` or `<catchAll>` (SA00080). `faultVariable` MUST be paired with exactly one of `faultMessageType` or `faultElement`, and vice versa (SA00081). Identical `<catch>` constructs in the same `<faultHandlers>` are forbidden (SA00093).
- **§ 12.5.2 (Default Compensation Order, SA00082).** If scope B has a control dependency on scope A and both are compensated by default compensation, B's compensation handler MUST complete before A's starts. Cyclic peer-scope dependencies MUST be rejected by static analysis.
- **§ 12.6 (Termination Handlers).** Fault handling disables event handlers and terminates active enclosed activities (`<wait>`, `<receive>`, `<reply>`, `<invoke>` are interrupted; responses to terminated `<invoke>` MUST be ignored; `<exit>` MUST NOT be terminated). A fault inside a termination handler MUST NOT propagate to the enclosing scope.
- **§ 12.7 (Event Handlers, SA00083–SA00090).** `<eventHandlers>` MUST contain at least one `<onEvent>` or `<onAlarm>` (SA00083). The child activity of `<onEvent>` and `<onAlarm>` MUST be a `<scope>`. `<onEvent>` MUST use `variable` (with either `messageType` or `element`, SA00090) or `<fromParts>` (not both, SA00085), and implicitly declared variables MUST NOT be redeclared in the associated scope (SA00086). `<onAlarm>` MUST contain at least one of `<for>`, `<until>`, or `<repeatEvery>` (`<for>` and `<until>` are mutually exclusive).
- **§ 12.8 (Isolated Scopes, SA00091).** Isolated scopes MUST NOT contain other isolated scopes.

### Abstract processes and extension declarations

- **§ 13.1 & § 13.2 (WS-BPEL Abstract Processes).** All Abstract Processes MUST conform to the Common Base grammar, MUST declare `abstractProcessProfile`, and MUST have a non-empty set of permitted Executable Completions under that profile. The reserved token `##opaque` represents opaque attributes, and omission shortcuts are only allowed where the omitted location is deterministically detectable.
- **§ 14 (Extension Declarations).** If a processor does not support an extension with `mustUnderstand="yes"`, it MUST reject the process definition. If an extension URI is declared both mandatory and optional, mandatory semantics MUST take precedence. An extension syntax token MUST NOT affect semantics outside the syntax subtree of its parent element.

## BPEL4People 1.1

Source: https://docs.oasis-open.org/bpel4people/bpel4people-1.1.html

- **§ 1.1 (Terminology).** RFC 2119 keywords ("MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", "OPTIONAL") govern normative requirements.
- **§ 2.2 & § 2.3.1 (Language Extensibility and Structure).** Standard WS-BPEL `<extension>` elements MUST declare mandatory and optional BPEL4People extensions. A BPEL4People Definition MUST use BPEL4People (`http://docs.oasis-open.org/ns/bpel4people/bpel4people/200803`) and WS-HumanTask namespaces, and both MUST be understood. Extension attributes and elements MUST NOT contradict BPEL4People semantics. Names of inline logical people groups, tasks, and notifications MUST be unique within their enclosing declarations. When `@b4p:shareComments="true"` propagates comments to later tasks, all comment metadata MUST be propagated.
- **§ 3.1.1 & § 3.1.2 (Generic Human Roles and Initialization).** Only process-related human roles (`processInitiator`, `processStakeholders`, `businessAdministrators`) MUST be used in `<b4p:peopleAssignments>`. A BPEL4People Processor MUST initialize process-related generic human roles after the initial start activity completes and before processing subsequent activities or outgoing links; initialization failure MUST throw `b4p:initializationFailure`.
- **§ 3.2.1 & § 3.2.2 (Assigning People).** A logical people group MUST create one instance per unique argument set when first referenced. Computed assignment from a process variable MUST use a variable of type `htt:tOrganizationalEntity`.
- **§ 4.3.1 (Local Human Tasks).** Enclosed elements of inline tasks MUST use the current value of referenced process variables; subsequent changes to process variables MUST NOT directly alter execution of the enclosed task.
- **§ 4.5.1 & § 4.5.3 (Remote Human Tasks and Callbacks).** On `<b4p:remoteTask>`, `responseOperation` MUST be set when `operation` is a WSDL one-way operation and MUST NOT be set when `operation` is a WSDL request-response operation. For asynchronous one-way calls, the BPEL4People Processor MUST pass the callback endpoint reference to the WS-HumanTask Processor. A `<b4p:peopleActivity>` is blocking until a response or fault is received; a non-recoverable task error MUST throw `b4p:nonRecoverableError`.
- **§ 4.8 (People Activity Behavior and State Transitions).** If the enclosing scope terminates while a people activity is running, the people activity is terminated prematurely, the associated task is exited, and any subsequent response for the terminated people activity MUST be ignored.
- **§ 6.1 & § 8 (Coordinating Standalone Tasks and Conformance).** The people activity MUST support the standalone-task coordination protocol messages (§ 6.1). Conformance targets (BPEL4People Definition, BPEL4People Processor, WS-HumanTask Definition, WS-HumanTask Processor) MUST comply with all normative statements in both BPEL4People 1.1 and WS-HumanTask 1.1.
