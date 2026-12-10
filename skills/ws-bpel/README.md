# ws-bpel

An agent skill for the OASIS Web Services Business Process Execution Language (WS-BPEL) Version 2.0 specification and the BPEL4People 1.1 extension.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill ws-bpel
```

Then ask the agent to author, review, or validate a WS-BPEL 2.0 process or BPEL4People 1.1 extension.

## What it covers

- Authoring, reviewing, and statically validating WS-BPEL 2.0 executable and abstract business processes (imports, partner links, variables, XPath 1.0 expressions and copy assignments, correlation sets, basic and structured activities, scopes, fault/compensation/termination/event handlers, and extensions).
- Modeling human interactions in WS-BPEL 2.0 with BPEL4People 1.1 (generic human roles, logical people groups, local and remote people activities, and task coordination).
- The version lines in the table below, pinned to the revisions in `metadata.json`.

## Versions

| Line            | Status  |
| --------------- | ------- |
| WS-BPEL 2.0     | current |
| BPEL4People 1.1 | current |

`references/versions.md` says which line to use and lists the declared XML namespaces for each.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Web Services Business Process Execution Language (WS-BPEL) Version 2.0](https://docs.oasis-open.org/wsbpel/2.0/OS/wsbpel-v2.0-OS.html): OASIS Standard, Version 2.0, OASIS Standard (11 April 2007).
- [OASIS WS-BPEL Extension for People (BPEL4People) Specification Version 1.1](https://docs.oasis-open.org/bpel4people/bpel4people-1.1.html): Committee Specification, Version 1.1, Committee Specification 01 (17 August 2010).

## License

MIT
