# scaledock-repo-standard

An agent skill that creates a new repo, or brings existing repos up to the ScaleDock standard: the latest Node that Vercel supports, latest pnpm and TypeScript, Next.js or Expo (iOS, Android and web), Supabase with better-supabase, PermDock, oRPC, MCP, a CLI, Fumadocs and Vercel.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill scaledock-repo-standard
```

Then ask your agent to "set up a new repo with the ScaleDock standard", "add an Expo mobile app to this repo", "upgrade this repo to the ScaleDock standard", or "align these repos". It asks for the inputs it needs (mode, repo kind, product, surfaces, framework, offline, CLI kind, database, permissions, tenancy, npm scope) before it starts.

## Modes and repo kinds

- **`new`** scaffolds a repo from the standard.
- **`upgrade`** audits this repo into a gap table, then applies the changes as small commits on one branch.
- **`align`** audits several repos and lists their gaps side by side.

The repo kind decides which parts of the standard apply. A `product` repo gets every selected surface. A `library` repo gets the toolchain, packages, docs site and publishing. A `tooling` repo gets only the toolchain, hooks, CI and repo files. What a kind excludes counts as "n/a" in the gap table, so it needs no ADR.

## Surfaces

`app`, `api`, `mcp`, `docs`, `marketing`, `mobile` and `cli`. The `app` runs on Next.js by default, or as one universal Expo app for iOS, Android and web. The `mobile` surface adds a native-only Expo app beside a Next.js `app`. With Expo, `Offline: yes` adds PowerSync for offline data on native.

## Rules

- **Audit first.** Upgrade and align modes fill a gap table from a fixed checklist before changing anything. Deliberate deviations live in ADRs and are kept, never changed silently.
- **Always the latest.** The skill names no versions. Every runtime, package, SDK, action and spec is looked up at run time, and new majors in pre-release are adopted early and tracked in `docs/agents/pnpm-catalog.md`.
- **Read installed docs first.** Flag and option names are checked against the installed versions before configuring, starting with the Next.js dev server's `/_next/mcp` and bundled docs.
- **Strict and typed.** The stable native TypeScript compiler, Ultracite on Oxlint and Oxfmt with every type-aware rule at error, Valibot for every schema, and `Temporal` as the one date library.
- **Stable compiler, ready for the next one.** A TypeScript minor in pre-release is never installed. The repo fixes the minor's known breaks ahead of time in a form that compiles today, and tracks the bump in an AGENTS.md checklist.
- **Lint only gets stricter.** Toolchain bumps land as their own reformat commit. Disabled rules come back group by group with re-measured counts, and the few that stay off have a written reason.
- **Cheap local gates.** Hooks lint staged files on commit and the affected packages on push; tests and the full `verify` run in CI. Vercel builds are skipped by one project-wide ignore script, and each CI job saves caches only when it should.
- **Lean task hashes.** Turbo task inputs leave out docs and tests where they cannot change the result, `CI` and `NODE_ENV` pass through instead of splitting every hash, and linked worktrees share one local cache.
- **Measured performance.** Every run records bundle, type and CLI-startup baselines before and after, experimental flags are opt-ins backed by a measurement, and agent routes are cached.
- **Cheap authenticated pages.** An app with a database records what each signed-in page costs: Data API requests, permission version reads, Postgres time and session verifications. Each request verifies the session once and reads the permission version at most once, islands share one loader per list, and the static shell does no auth reads.
- **One web product.** The app, docs and marketing sites share one architecture (`nextjs-app-architecture`) and one design reference, so they look and behave alike.
- **One name per concept.** Every adapter and doc uses the same names for the same things, and a drift test fails on old ones.
- **One CLI contract.** Every ScaleDock CLI prints the same JSON documents (the result on stdout, an error on stderr), exit codes and reasons, switches to agent mode for coding agents, and asks for confirmation with a digest of the effects before it rewrites files or publishes.
- **No container engine locally.** Each worktree or agent runs its own Supabase project on the native runtime, with declarative schemas on pg-delta, and tests use that stack instead of Testcontainers. Only PowerSync's local service runs in Docker.
- **Unit and integration first.** Tests focus on the unit and integration layers. e2e and UI tests are slow and add little, so they are an opt-in for a few critical journeys.
- **Tool-managed agent files.** The blocks that Next.js and Turborepo write into AGENTS.md are committed as written and never edited by hand.
- **Done means `pnpm verify` passes.** The run ends with a report of what changed, the deviations kept, the pre-release pins, and the manual steps left.
- **One branch and one PR per run.** Small conventional commits, one PR, never merged without being asked, and never merged before the required checks pass.

## References

`SKILL.md` is always loaded. The agent loads a reference only when its workflow step reaches it, and only for the repo kind and surfaces the inputs select.

**Run:**

- [`references/audit.md`](references/audit.md): placeholders, which references apply to each repo kind, the `skills` sub-profile of `tooling`, the gap table and its checklist.
- [`assets/report.md`](assets/report.md): the final report and the manual steps.
- [`assets/adr-template.md`](assets/adr-template.md): the ADR shape for deviations.

**Foundation:**

- [`references/skills.md`](references/skills.md): agent skills to install, commit and manage through `skills-lock.json`, in every repo kind.
- [`references/toolchain.md`](references/toolchain.md): Node, pnpm, TypeScript, workspace, Knip, root scripts.
- [`references/architecture.md`](references/architecture.md): folder tree, boundaries, one library per concern (including Temporal for dates), env, code rules, naming and layout across adapters, and the library profile (structural `Instant`, Standard Schema only, open peer floors, the TypeScript matrix).
- [`references/performance.md`](references/performance.md): baselines and budgets, the authenticated page cost and the rules for one session verification, one permission version read and one read per list per request, caching for agent routes, the client bundle, library runtime cost, generated code.
- [`references/lint-format.md`](references/lint-format.md): Ultracite presets on Oxlint and Oxfmt, anti-slop, house rules, toolchain bumps.
- [`references/lint-tightening.md`](references/lint-tightening.md): turning disabled rules back on, the group order, the keep-off list the per-rule counts, and the measured rules each repo turned on.
- [`references/vercel.md`](references/vercel.md): Vercel first (Flags, Workflow, Run SDK, Sandbox and Drives, Connect), Services and bindings, Turborepo, Remote Cache.
- [`references/local-dev-env.md`](references/local-dev-env.md): Portless, the native dev loop, env and secrets.

**Surfaces:**

- [`references/nextjs.md`](references/nextjs.md): shared Next config, what ScaleDock adds to `nextjs-app-architecture` (required on app, docs and marketing), the agent loop, and Next.js pitfalls.
- [`references/web-design.md`](references/web-design.md): the layout, sidebar shell, shared chrome, URL state, graphics and content patterns that app, docs and marketing share.
- [`references/i18n.md`](references/i18n.md): next-intl with root params, and i18next on Expo.
- [`references/ui.md`](references/ui.md): shadcn (with `cn` and AI Elements), ReUI Pro, `DESIGN.md`, responsive rules.
- [`references/app-shell.md`](references/app-shell.md): auth pages, shell, page templates, standard screens.
- [`references/expo.md`](references/expo.md): Expo shapes, app config, EAS, native UI, Uniwind, push, universal web, Expo Router 58 quirks, Metro and Gradle traps, and Hermes gaps.
- [`references/offline-sync.md`](references/offline-sync.md): PowerSync on native, attachments, stale trigger columns and device loopback URLs.
- [`references/data-permissions.md`](references/data-permissions.md): multi-tenancy, Supabase (a local project per worktree or agent on the native runtime, declarative schemas on `pg-delta`, config in code, `@supabase/server` 1.x, Realtime and Storage rules), Stripe data through Data Pipeline, better-supabase, audit log, PermDock.
- [`references/data-conventions.md`](references/data-conventions.md): UTC timestamps and Temporal types, integer money, UUID and integer IDs, naming, standard codes, pagination, deletion.
- [`references/auth.md`](references/auth.md): Supabase Auth as the OAuth 2.1 server for every surface, and the OAuth Consent block.
- [`references/api.md`](references/api.md): Hono, oRPC, Scalar.
- [`references/mcp.md`](references/mcp.md): MCP server, tools from the contract, docs MCP.
- [`references/cli.md`](references/cli.md): product, library and tooling CLIs on the contract better-supabase and PermDock share (contract 3: manifest, `cli-result-v2` result and error documents, exit codes, reasons, agent mode and confirmation, file writes, flag vocabulary), scaffolding with `init` and a web builder, and the startup budget.
- [`references/docs-site.md`](references/docs-site.md): Fumadocs for people and agents.
- [`references/ai.md`](references/ai.md): AI SDK 7 through AI Gateway, tool approvals and context, `WorkflowAgent`, the Run SDK, telemetry.

**Delivery:**

- [`references/git-workflow.md`](references/git-workflow.md): branches, the agent workflow, the direct-to-develop variant, commitlint, lefthook, Changesets, releases.
- [`references/ci.md`](references/ci.md): GitHub Actions on major tags with zizmor `ref-pin`, lockfiles, `$/` same-repo actions, zizmor and actionlint, speed (job shape, build first, affected-gated heavy suites, strict task entrypoints, parallel and background steps, sharding, timeouts, runners), caching (pnpm store, Remote Cache checks, the Turbopack build cache off in CI, `cache-mode`), security defaults, the workflows, EAS builds and Dependabot.
- [`references/tests.md`](references/tests.md): Vitest, jest-expo, pgTAP, optional Playwright, test rules.
- [`references/agent-files.md`](references/agent-files.md): AGENTS.md, rules, the "also update" table, writing rules, rejected audit findings, sibling-library prompts and vendor rule frontmatter.
- [`references/repo-files.md`](references/repo-files.md): README, standard files, `.github`, VS Code.

## Companion skills

The skill installs these and defers to them for their areas:

- [`nextjs-app-architecture`](https://github.com/aurorascharff/nextjs-app-architecture-skill): the required architecture for every Next.js surface (app, docs and marketing).
- [`expo/skills`](https://github.com/expo/skills): Expo Router, Expo UI, the dev client and SDK upgrades.
- [better-supabase](https://github.com/ScaleDockHQ/better-supabase): typed Supabase access.
- [PermDock](https://github.com/ScaleDockHQ/PermDock): roles and permissions.
- The spec and bundle skills in this repo, per surface: `scaledock-http-api`, `scaledock-mcp-server`, `scaledock-agent-permissions` and `scaledock-enterprise-identity`, and the spec skills they install (`http-semantics`, `openapi`, `json-schema`, `problem-details`, `mcp`, `mcp-authorization`, `oauth`, `jwt`, `saml`, `webauthn`, and others), plus the web (`wcag`, `wai-aria`, `content-security-policy`, `http-cookies`), repo (`agent-skills`, `agents-md`, `openssf-baseline`, `security-txt`, `slsa`, `cyclonedx`, `eu-cra`), data (`ecmascript-temporal`, `messageformat`, `json-schema`), docs (`llms-txt`) and email (`dmarc`, `dkim`, `spf`, `list-unsubscribe`) spec skills. They own the protocol rules for their areas.

## License

MIT
