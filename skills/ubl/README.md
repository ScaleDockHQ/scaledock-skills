# ubl

An agent skill for UBL.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill ubl
```

Then ask the agent to apply UBL.

## What it covers

- Exchanging business documents such as orders and invoices in OASIS Universal Business Language XML.
- The version lines in the table below, pinned to the revisions in `metadata.json`.

## Versions

| Line    | Status    |
| ------- | --------- |
| UBL 2.5 | current   |
| UBL 2.4 | supported |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [UBL 2.5](https://docs.oasis-open.org/ubl/os-UBL-2.5/UBL-2.5.html): OASIS Standard, UBL 2.5 (12 August 2026).
- [UBL 2.4](https://docs.oasis-open.org/ubl/os-UBL-2.4/UBL-2.4.html): OASIS Standard, UBL 2.4, fetched 2026-10-06 (OASIS Standard, 2026-10-06).

## License

MIT
