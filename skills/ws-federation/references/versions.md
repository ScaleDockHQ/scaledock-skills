# Versions and upgrades

Read this when choosing a target version, reading a document written for an older line, upgrading, or deciding whether to use a preview. Sources: the specification text listed in [Sources](../SKILL.md#sources).

## Version lines

| Id                  | Line              | Status  | Revision                     | Posture | Publisher                    |
| ------------------- | ----------------- | ------- | ---------------------------- | ------- | ---------------------------- |
| `ws-federation-1.2` | WS-Federation 1.2 | current | OASIS Standard (22 May 2009) |         | OASIS Standard (22 May 2009) |

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored; **preview** is a draft of the next line, used only as its posture allows.

## Which version to use

- Default to `ws-federation-1.2` (WS-Federation 1.2, OASIS Standard, 22 May 2009).
- Use the XML namespaces declared in § 1.4 (`http://docs.oasis-open.org/wsfed/federation/200706`, `http://docs.oasis-open.org/wsfed/authorization/200706`, `http://docs.oasis-open.org/wsfed/privacy/200706`) and the default metadata path `spec-version` token `"2007-06"` (§ 3.2.2).

## What changed

### WS-Federation 1.2

- Publisher status on 2026-12-10: OASIS Standard (22 May 2009).
- Pinned text: https://docs.oasis-open.org/wsfed/federation/v1.2/os/ws-federation-1.2-spec-os.html
- Revision token: OASIS Standard (22 May 2009)

## Upgrading

There is no earlier OASIS Standard line tracked by this skill. Earlier pre-OASIS vendor drafts (such as WS-Federation 1.0/1.1 using `http://schemas.xmlsoap.org/ws/2006/12/federation`) are superseded by the OASIS Standard 1.2 namespaces in § 1.4.

## Preview

No preview line is listed. The pinned OASIS Standard 1.2 text is the newest version published by the OASIS WSFED TC.
