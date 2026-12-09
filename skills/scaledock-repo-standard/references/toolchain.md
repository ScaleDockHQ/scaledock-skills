# Toolchain

Node, pnpm, TypeScript, the workspace file, the shared tsconfig presets, Knip, and the exact root script names.

Applies to every repo kind. A tooling repo without TypeScript skips the tsconfig presets and Knip, and a repo without workspaces drops `packages` from the workspace file.

## Runtime and package manager

- **Node:** the highest major that Vercel supports. Check the Vercel runtime docs when you run, and never use a higher one.
  - `.node-version` and `.nvmrc` contain that major.
  - `engines.node` and `devEngines.runtime` are `"<major>.x"` (`devEngines` with `onFail: "download"`).
  - `@types/node` is the latest release on that major.
  - Going from `@types/node` 25 or later down to 24 drops the global `CryptoKey` type. In runtime code, derive it with `Awaited<ReturnType<typeof crypto.subtle.importKey>>` rather than importing it from `node:crypto`.
  - Node strips TypeScript types natively, so never pass `--experimental-strip-types`.
- **pnpm:** the latest release, as an exact version in `packageManager`, `engines` and `devEngines.packageManager` (`onFail: "download"`), never a range.
  - `onFail: "download"`, not `"error"`: Vercel's build image ships an older pnpm 12, and `"error"` failed the install with `ERR_PNPM_BAD_PM_VERSION` in SignalDock and another adopting app. `"download"` fetches the pinned version, and the lockfile records its integrity hash.
  - Never turn on Corepack (`ENABLE_EXPERIMENTAL_COREPACK`) on Vercel or in CI. Vercel marks it experimental, Node no longer bundles it after 24, and `devEngines` already selects pnpm. A repo that added the env var removes it in the Vercel dashboard by hand.
  - macOS Gatekeeper blocks the ad-hoc signed pnpm binary when a GUI git client (Cursor, SourceTree) runs the hooks. The report lists the fix as a manual step: add the client to Developer Tools in System Settings, Privacy and Security. `pnpm self-update` brings the block back.
- **Root `package.json`:** `"private": true`, `"type": "module"`, `"license": "MIT"`.
- **TypeScript:** the latest `typescript` release, which is the native Go compiler from 7.0 on.
  - Never install `@typescript/native-preview` (retired). Nothing in the standard needs the JS compiler API: Knip parses with oxc, Next runs the project-local `tsc`, and oxlint type-checks through tsgolint.
  - `@typescript/typescript6` is allowed only for a library that calls the JS compiler API or ships a classic-compiler fallback for consumers on TypeScript 5.9 or 6. Add it as a catalog alias (`typescript-classic: npm:@typescript/typescript6@<exact>`), depend on it only from that package, and record it in an ADR.
  - `typecheck` is `tsc --noEmit`, and `next typegen && tsc --noEmit` in a Next app, so `PageProps`, typed routes and root params exist on a clean checkout. Leave `--checkers` and `--builders` at their defaults; use `--singleThreaded` only on a memory-constrained runner, with a comment.
  - Run the compiler through pnpm (`pnpm typecheck` or `pnpm exec tsc`), never `npx tsc`, which can resolve an unrelated package named `tsc` or a global TypeScript.
  - `typescript` and `oxlint-tsgolint` move together, because tsgolint tracks the TypeScript version.

### A TypeScript minor in pre-release

Ground rule 2 adopts new majors early, but never a pre-release of a minor. While a minor is in beta or rc, the repo stays on the latest stable `typescript` and the `oxlint-tsgolint` built for it, and gets ready for the minor instead:

- Never install, run or test the pre-release, not even in a throwaway worktree. The bump waits for the stable release and a matching tsgolint build, and both land in one commit.
- Read the announcement's "Notable Behavioral Changes" and apply each fix in a form that compiles on the current version and on every version in `typecheck:matrix`.
- Add the pending upgrade checklist to AGENTS.md (see [`agent-files.md`](agent-files.md)).
- New `target` and `lib` years, new module features and new compiler APIs are separate decisions, made when the minor ships. The `target` year follows the runtime (see the TypeScript config below).

**Distributed conditional types (TypeScript 7.1).** Inside a branch of a distributive conditional type (`T extends X ? A : B`), `T` stands for one member of the union, not the original type parameter. 7.1 rejects passing a type constrained to the original `T` to a generic whose constraint names `T`:

```text
Type 'B' does not satisfy the constraint 'A'.
  'B' is only assignable to the non-distributed 'A', but 'A' has been distributed here.
```

- An older compiler cannot report this, so read every conditional type in published packages and app sources.
- Rewrite each risky one: drop the constraint where nothing needs it, or add a nested `extends` check that proves the constraint inside the branch.
- Add an `expectTypeOf` case for each rewritten type in its mirrored test file, and a changeset when a published declaration changes.

## `pnpm-workspace.yaml`

```yaml
packages: [apps/*, packages/*, tests/*]
catalog: {} # every dependency at its resolved latest version, written exactly
catalogMode: strict
nodeLinker: isolated
saveExact: true
savePrefix: ""
strictPeerDependencies: true
strictDepBuilds: true
engineStrict: true
minimumReleaseAge: 1440
minimumReleaseAgeExcludePrune: true # drop excludes the lockfile no longer resolves
trustPolicy: no-downgrade
trustPolicyExcludePrune: true # same for trustPolicyExclude
blockExoticSubdeps: true # transitive deps resolve only from the registry, never git or tarball URLs
allowBuilds: { lefthook: true, supabase: true, esbuild: true } # each entry reviewed and commented
nodeOptions: "${NODE_OPTIONS:- } --disable-warning=MODULE_TYPELESS_PACKAGE_JSON"
overrides:
  {
    typescript: "catalog:",
    react: "catalog:",
    react-dom: "catalog:",
    next: "catalog:",
  }
```

Every workspace dependency is `catalog:` or `workspace:*`. Every override, `minimumReleaseAgeExclude` entry, `allowBuilds` entry and patch has a comment explaining why.

A published package's `peerDependencies` ranges are open floors such as `>=19`, never `^19` or `>=0.11.0 <0.13.0`. The catalog pins the version the repo installs; the peer range only states the oldest version the package supports ([peer ranges](architecture.md#library-profile)).

- pnpm fails on a key it does not recognize when the pinned version is running, so check every key against the installed `pnpm-workspace.yaml` docs.
- `blockExoticSubdeps` is set explicitly even where pnpm defaults it on, so the policy survives a default change.
- An explicit `minimumReleaseAge` makes `minimumReleaseAgeStrict` true, so a too-young version stops with an approval prompt instead of being excluded silently. Never approve it to get around the policy.
- Before adding or bumping a dependency, run `pnpm view <pkg> time` and pick the newest version older than `minimumReleaseAge`.
- When several agents share one working tree, only one of them runs `pnpm install` or changes `pnpm-lock.yaml`. The others wait for it, then pull its lockfile.
- **Own-org packages too young for `minimumReleaseAge`.** When a repo needs a release of a sibling ScaleDock package (better-supabase, permdock) that is younger than the window, add one `minimumReleaseAgeExclude` entry for that exact version (`better-supabase@0.12.0`, never the bare name), with a comment naming the reason and a removal date at the end of the window. Remove the entry on that date. Never link a sibling checkout (`link:../better-supabase`) in a commit, and never add a CI read token to fetch an unpublished build.
  - A temporary `link:` for local testing needs `pnpm_config_strict_peer_dependencies=false` and `pnpm_config_verify_deps_before_run=false` in the shell, and is reverted before the commit.
- **Release-age excludes for a tool's platform binaries.** Adopting a tool such as turbo before the window ends needs an exact-version exclude for the main package, its ESLint plugin and each `@turbo/<platform>` package. `minimumReleaseAgeExcludePrune` removes them once they age out.
- **`trustPolicyIgnoreAfter: 43200`** (30 days) trusts a release once it ages out, so each `trustPolicyExclude` entry carries a "trusted after <UTC date>" comment. A pre-release's pinned transitive dependencies need their own exact-version excludes, listed as a table in one ADR.
- **`catalogPrune: true`** drops catalog entries that nothing uses.
- **`auditConfig.ignoreGhsas`** entries each carry the advisory ID, why it cannot be patched, and the condition that removes the entry.
- **Drop unused optional peers.** Check `pnpm why` for large auto-installed optional peers and remove them with a commented `"-"` override (`nuxt: "-"`, `"@swc/cli": "-"`). PermDock's `node_modules/.pnpm` went from 6.6 GB to 3.7 GB after `pnpm prune`; record the size as a baseline.
- **`peerDependencyRules.allowedVersions`** entries each carry a comment with the reason, like every other exception.
- **`enableGlobalVirtualStore: false`.** It breaks Turbopack and Next.js file tracing (an adopter tried and reverted it).
- **Library profile: no global `typescript` override.** An override would force the TypeScript matrix workspaces onto one version; use the named catalogs instead.
- **Scoped overrides.** When one consumer needs a different version of a shared dependency, override it for that parent only (`"parent>dep": "1.2.3"`), never globally, so the other consumers keep theirs.
- **`trustPolicy: no-downgrade`** can silently drop an optional platform binary, and the build then fails only on the platform that needs it (Linux on Vercel). Add one commented `trustPolicyExclude` entry for that exact version.
- **`pnpm add` in a catalog repo** can write `workspace:*` into the catalog or prune catalog entries. Read the `pnpm-workspace.yaml` diff after every add.

With Expo (see [`expo.md`](expo.md)):

- `overrides` adds `react-native: "catalog:"`, so `apps/*` and `packages/ui` resolve one copy. Two copies break the Uniwind `className` types.
- `react-native` is the version the installed Expo SDK bundles, even when that is an rc. It is a pre-release pin for as long as it is one.
- `minimumReleaseAgeExclude` lists `expo`, `expo-*`, `@expo/*`, `jest-expo` and `babel-preset-expo` only in the days after an SDK release, with a comment and a removal date, because Expo publishes the whole SDK at once.

## TypeScript config

`packages/typescript-config/base.json`:

- **Output:**
  - `target` and `lib`: the newest ECMAScript year that both the installed TypeScript and the Node runtime support.
  - `module: Preserve`. `esModuleInterop` is always on and can no longer be set.
  - `moduleResolution: bundler`, `moduleDetection: force`, `noEmit`.
  - `types: []`, so each package lists its own `types` (`["node"]` for anything that touches Node globals).
  - Never `baseUrl`; it is removed. Write the full prefix into each `paths` entry.
- **Defaults to keep explicit.** TypeScript 7 already defaults to `strict`, `types: []`, `noUncheckedSideEffectImports`, `libReplacement: false` and `rootDir: "./"`, and `stableTypeOrdering` is always on. List the strictness options anyway, so the preset reads the same to people and agents and a default change cannot loosen it.
- **Strictness**, all listed, and checked against the installed compiler's options on every TypeScript bump: `strict`, `noUnusedLocals`, `noUnusedParameters`, `noImplicitReturns`, `allowUnreachableCode: false`, `allowUnusedLabels: false`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `noPropertyAccessFromIndexSignature`, `useUnknownInCatchVariables`, `noUncheckedSideEffectImports`.
- **Modules and syntax:** `verbatimModuleSyntax`, `allowImportingTsExtensions`, `isolatedModules`, `erasableSyntaxOnly`, `resolveJsonModule`, `forceConsistentCasingInFileNames`, `skipLibCheck`.

Also:

- `library.json` adds `isolatedDeclarations`. Published packages build with tsdown.
- `react-library.json` extends `library.json` and adds `jsx: "react-jsx"` and the `DOM` and `DOM.Iterable` libs, for `packages/ui` and other React packages.
- `next.json` extends `base.json` and adds `jsx: "react-jsx"` (Next 16.4 rewrites `preserve` on every run), the `DOM` libs, `allowJs` with `checkJs` and the `next` TypeScript plugin, for every Next app.
- `Temporal` types come from `temporal-polyfill` until the `lib` of the installed TypeScript declares them (see [`architecture.md`](architecture.md)).
- `expo.json` (with Expo) extends `expo/tsconfig.base` and adds this repo's strictness options, for Expo apps. `packages/ui` uses it instead of `react-library.json` when it targets React Native.
- The root `tsconfig.json` covers tooling files through `typecheck:tooling`.

## Knip

`knip.mts` lists workspaces explicitly and sets `treatConfigHintsAsErrors: true`, `tags: ["-internal"]`, `ignoreExportsUsedInFile` for types, and `ignoreBinaries: ["vercel"]`.

Internal packages that are imported only through their entry set `includeEntryExports: true`, so unused exports in entry files are reported. Files loaded by path or child process (bench runners, config fixtures) go under `entry`, and the `//#knip` Turbo task depends on the examples' `typegen`. Each exclusion carries a comment.

When Knip flags an export that a refactor left unused, remove the export. Never add it to an ignore list.

Knip does not see oxlint `jsPlugins` loaded by name in `oxlint.config.ts`; list those packages under `ignoreDependencies` with a comment. Plugins that Ultracite loads are not affected.

Never run `next build` and `typecheck` of the same app at once, by hand or as two agents: both write `.next/types`, and the loser reports missing route types.

## Root script names (exact)

- **Dev:** `dev`, `dev:<app>`, `dev:portless`, `dev:oauth`, `dev:hosted`, `dev:cleanup`, `email:dev`.
- **Quality:**
  - `build`, `format`, `format:check`, `lint`, `lint:root`, `typecheck`, `typecheck:tooling`, `knip`, `boundaries`, `audit:high`, `docs:drift`, `openapi:check`, `i18n:check`, `doctor`, `check:publish` (libraries only), and `analyze` (`next analyze`, with Next apps; not part of `verify`).
  - `check` is `format:check`, `lint` and `typecheck`: the fast gate. `gate` (alias `check:affected`) is the same checks on the affected workspaces, and the pre-push hook runs it.
  - `test` never collects coverage locally; `test:coverage` does, and CI sets `coverage.enabled` from `process.env.CI`.
  - `ci:wait` wraps `gh pr checks --watch` and prints the failed jobs. `check:agent-docs`, `check:adrs` and `check:empty-translations` (with i18n) are repo checks. A new `check:*` goes in `package.json`, `verify` and the `verify.yml` list, with a parity test.
  - A library's TypeScript matrix script is `typecheck:matrix`, or `typecheck:compat` when it runs only in CI and `verify`; pick one name per repo.
  - Every script runs on Windows, macOS and Linux: `cross-env` for env prefixes, and ports and hosts resolved in Node scripts, not `${PORT:-3000}`.
  - `docs:drift` checks: every `pnpm <script>` and `--filter` named in docs exists; a retired-names table (old script, flag, package, column and problem-code names); mentioned paths and `meta.json` pages exist; duplicate rules; pins in the pins file and `versions.md` match the catalog; the AGENTS.md domain index covers every package; every SQL `raise` carries a hint code.
  - Ratchets: allowlists (`naming.json`, app-architecture and pgTAP allowlists) and doctor baselines only shrink. The check fails when a listed item stops violating or a new violation appears; `--update` rewrites the list after a fix and never adds an entry, and an accepted code needs a reason.
  - `verify` covers `check`, `knip`, `test`, `boundaries`, `audit:high`, `openapi:check`, `i18n:check`, `docs:drift` and `doctor`, plus `check:prose`, `gen:check`, `typecheck:matrix`, `typecheck:perf` and `size` where the repo has them. It runs every gate CI runs, so a green `verify` means a green CI.
  - In a Turbo workspace, `verify` is never a serial `&&` chain. Every check is a Turbo task with `inputs`, so `verify` is one cached, parallel `turbo run <tasks>` plus the few steps that only run at the root (`format:check`, `lint:root`, `boundaries`).
  - No check runs twice. A check that `verify` runs as its own task is never also called from inside `test` or another task.
  - A repo without workspaces or Turbo (a small tooling repo) keeps `verify` as one script that calls its few checks.
  - `doctor` runs every installed doctor: `better-supabase doctor`, `permdock doctor`, and `expo-doctor` with Expo.
- **Tests:** `test`, `test:integration`, `test:components` with Expo, and `test:e2e` when the repo has e2e tests.
- **Expo:** `ios`, `android` (`expo run:*`), `native:prepare` (`expo prebuild --clean --no-install`, never part of the daily loop).
- **Offline:** `sync:start`, `sync:stop`, `sync:reset`, `sync:logs`.
- **Releases:** `changeset`, `version-packages`, `release`.
- **Env:** `env:pull`, `env:pull:production`, `env:local`.
- **Database:** `supabase:start` (`supabase start --runtime native`, with no fallback to `--runtime auto`), `supabase:stop`, `supabase:reset`, `supabase:diff` (`supabase db schema declarative sync --no-apply`), `supabase:pull` (`supabase config pull`), `supabase:types`, `supabase:test`, `supabase:signing-key`, `db:gen`.
- **Generated web data:** one script per generated catalog file (`catalog`, `recipes`, or the repo's names), each with a `--check` mode that `gen:check` runs. Screenshots of an example app run through `screenshots:<name>` (see [`web-design.md`](web-design.md)); they are never part of `verify`.
- **Worktrees:** `worktree:setup`, `supabase:prune`, `supabase:destroy`, and `supabase:start:full` when `supabase:start` excludes Studio.
- **Other:** `openapi:generate`, `prepare`.
