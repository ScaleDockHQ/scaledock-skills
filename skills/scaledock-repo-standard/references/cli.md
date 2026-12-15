# CLI

CLI kinds, stack, layout, the shared contract (exit codes, result and error documents, reasons, agent mode, confirmation, file writes, flags), performance, build, product CLI auth, scaffolding and pitfalls. Pick the kind from the inputs.

Applies when CLI kind is not `none`: `product` in product repos, `library` in library repos, `tooling` in any repo. A `tooling` CLI keeps the exit codes, stdout rule and strict parser, and skips the JSON documents and their schemas, agent mode, confirmation and completion.

| Kind      | Location                                              | Published                                                 | Talks to                             |
| --------- | ----------------------------------------------------- | --------------------------------------------------------- | ------------------------------------ |
| `product` | `apps/cli`, bin `{{app}}`                             | npm with trusted publishing, in the product `fixed` group | The API, through the contract client |
| `library` | `packages/cli`, name `@{{SCOPE}}/cli`, bin `{{lib}}`  | npm, in a Changesets `fixed` group with the library       | Local files and processes            |
| `tooling` | `scripts/*.ts`; a private `apps/cli` only with an ADR | Never                                                     | The repo                             |

## One contract for every ScaleDock CLI

better-supabase and PermDock share the contract below, and agents run both in the same repositories. This is contract 3 (better-supabase ADR 0290, PermDock decisions 0068 and 0111). A change to it lands in this standard and in both CLIs together. Exit codes, reasons, the `cli-result-v2` documents and the confirmation flags stay identical across them, so an agent learns one contract. A repo still on contract 2 (`cli-result-v1`, exit `3`, `--confirm`) moves with the table in [Moving from contract 2](#moving-from-contract-2).

## Stack (latest of each)

- **Our own resolver over a static manifest.** Not citty: it has no subcommands with their own flags, no strict unknown-flag check and no machine-readable help, so each would be built around it.
- `@clack/prompts`.
- `c12` for config files, with a `defineConfig` export from `@{{SCOPE}}/<pkg>/config`.
- `node:util` `styleText` for colour (it respects `NO_COLOR`).
- `tinyexec`, `tinyglobby`, `smol-toml`, `diff` (the `--check` diff) and `open`.
- `fastest-levenshtein`, or an inline Levenshtein, for did-you-mean. It is the one package the startup path may load.
- Agent detection copies the variable list of `@vercel/detect-agent` instead of calling it. The package is a devDependency pinned in the catalog for a parity test only.
- Valibot for config and API payloads.

## Layout

```
src/bin.ts              #!/usr/bin/env node; calls run(process.argv.slice(2)) and sets process.exitCode
src/cli/core/           the contract: run, command, manifest, help, output, errors, io, agent,
                        consent, completion, files, http, credentials
src/cli/project/        discovery: config file, package manager, framework
src/cli/commands/*.ts   one module per group; each leaf comes from defineLeaf
src/cli/shared/         pure helpers (text, compare)
schemas/                cli-result-v2.json, cli-commands-v2.json
bin/{{bin}}.js          checked-in shim: import "../dist/bin.js"
```

- **The manifest** (`core/manifest.ts`) is static data and the only list of commands. Each leaf entry has:
  - `name`, `summary`, `examples` and `docs` (its page under the docs site);
  - `effects` and `config` (whether the config file loads for it);
  - optional `findings` (reports findings with file and line), `shellOutput` (prints a script for the shell) and `hidden`;
  - `load()`, a dynamic import of the command module.
- **`--help` and `--version` load no command module.** The manifest imports none, and `tests/cli/startup-imports.test.ts` walks the static import graph of `bin.ts`, `core/run.ts` and `core/help.ts` and fails when it reaches one.
- **A leaf** declares its flags and positionals once, each with a `description`. The parser, help, `--help --json`, completion and the docs test all read them.
- **`run(argv, { cwd, io })`** takes env, streams, `readStdin` and `fetch` from `io`. It reads no process globals, so tests run it in-process and a program that calls it is not switched to agent mode by its host.

## Exit codes

| Code  | Meaning                                                                                                                                                        |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0`   | Success; for `--check`, no drift                                                                                                                               |
| `1`   | The run failed, or reports findings or drift; a database or service did not answer                                                                             |
| `2`   | The command line, config or environment needs a change, or a person has to act first: give an input, confirm or log in (`userActionRequired` tells them apart) |
| `130` | SIGINT, or a cancelled prompt                                                                                                                                  |
| `143` | SIGTERM                                                                                                                                                        |

There is no exit `3`. A missing input is fixed by changing the command, which is what `2` already means, and `userActionRequired` in the error document says that a person has to act.

Commands throw a typed `CliError` whose `reason` has one fixed exit code. Command code never calls `process.exit`. Warnings never change the code unless `--fail-on warning` is passed.

## Output

- **stdout carries the answer only.** Progress, warnings, logs, prompts and errors go to stderr.
- **`--json`** prints one of two `cli-result-v2` documents. An agent parses stdout when it is not empty (exit `0`, or exit `1` with a report), and the last stderr line otherwise.
- **The result document** goes to stdout when a run succeeds, or reports findings or drift and exits `1`:

  ```json
  {
    "$schema": "https://{{app}}.com/schemas/cli-result-v2.json",
    "status": "success",
    "data": {},
    "warnings": ["one line per problem that did not stop the run"],
    "next": [
      {
        "command": "{{bin}} doctor",
        "argv": ["{{bin}}", "doctor"],
        "when": "to check the wiring"
      }
    ]
  }
  ```

  - `status` is `success` for exit `0` and `error` for a report that exits `1`. The report stays in `data`, and no error document is written.
  - `data`, `warnings` and `next` are left out when empty.
  - Commands return `data` themselves; a command that returns only text does not get `{ "message": … }` as its data.

- **The error document** is one line on stderr when a run fails, and stdout stays empty:

  ```json
  {
    "$schema": "https://{{app}}.com/schemas/cli-result-v2.json",
    "status": "error",
    "reason": "unknown_command",
    "message": "Unknown command \"docter\". Did you mean \"doctor\"?",
    "type": "https://{{app}}.com/docs/cli/errors#unknown_command",
    "next": [],
    "data": { "suggestion": "doctor" },
    "userActionRequired": false,
    "retryable": false
  }
  ```

  - All nine fields are always present.
  - `status` is `action_required`, and `userActionRequired` is `true`, for `input_required`, `confirmation_required` and `auth_required`. Otherwise `status` is `error`.
  - `retryable` is `true` for `database_unreachable`, `network_error` and `request_failed`, where the same command can work later.
  - `type` links to the reason's heading on the CLI errors page.
  - `data` holds the details under shared names: `suggestion`, `flag`, `issues` (one line per problem), `missing`, `choices`, `digest` and `effects`.

- **`next`** lists complete command lines. Each step has `command`, the same line split into `argv` so a caller needs no shell, and `when`, the condition under which to run it.
- **`--help --json`** prints `cli-commands-v2`: `name`, `version`, the global `options`, every command with its arguments, options, examples, effects and docs page, and `result`, the URL of the `cli-result-v2` schema. An option that takes a secret has `secret: true`.
- **`--format text|github|sarif`.** `github` prints workflow annotations and `sarif` a SARIF 2.1.0 log. Both work only on commands that report findings; anywhere else they exit `2`.
- **Schemas.** Both JSON Schemas ship in `schemas/` in the package. `tests/cli/cli-schemas.test.ts` validates real output against them, and a change to either shape changes the schema in the same commit. Fields are only added within `v2`.
- **Deterministic output.** Sort with one shared code-point comparator (`byCodeUnit`, or `byKey` for objects), never `localeCompare`, so output does not change with the machine's locale.

## Reasons

A `reason` is snake_case, stable and from the fixed list in the schema. These have the same meaning and exit code in both CLIs:

| Reason                  | Exit  | When                                                                                   |
| ----------------------- | ----- | -------------------------------------------------------------------------------------- |
| `usage`                 | `2`   | The command line is wrong in a way no other reason names, such as a bare group         |
| `unknown_command`       | `2`   | No such command; names the nearest match                                               |
| `unknown_flag`          | `2`   | No such flag on this command; names the nearest match                                  |
| `invalid_value`         | `2`   | A value outside the flag's set, or a bad path or id                                    |
| `flag_renamed`          | `2`   | A removed or renamed flag; `data.suggestion` holds what to pass instead                |
| `missing_value`         | `2`   | A flag that reads a value got none, such as a `--<name>-stdin` flag with empty stdin   |
| `config_not_found`      | `2`   | `--config` points at a file that does not exist                                        |
| `config_invalid`        | `2`   | The config failed to load, or has a key or value the CLI does not accept               |
| `auth_required`         | `2`   | A `401` or `403`, or no stored login                                                   |
| `input_required`        | `2`   | A value the run needs and cannot prompt for                                            |
| `confirmation_required` | `2`   | Agent mode needs the person's go-ahead                                                 |
| `invalid_input`         | `1`   | A file the command reads exists but holds the wrong thing                              |
| `dependency_missing`    | `1`   | An optional package the command needs is not installed                                 |
| `database_unreachable`  | `1`   | The database did not answer                                                            |
| `network_error`         | `1`   | A request that got no response                                                         |
| `request_failed`        | `1`   | A response with an error status                                                        |
| `check_failed`          | `1`   | `--check` found drift                                                                  |
| `file_conflict`         | `1`   | A file the CLI will not overwrite: written by hand, or with uncommitted changes        |
| `failed`                | `1`   | The command ran and failed in a way no other reason names, such as a write that failed |
| `internal`              | `1`   | An error the CLI did not expect                                                        |
| `cancelled`             | `130` | The person cancelled a prompt or pressed Ctrl-C                                        |

better-supabase has ten more: `command_moved`, `outside_root`, `env_invalid`, `not_found`, `findings`, `integrity_failed`, `generator_failed` and three for the Supabase CLI. Use a reason that exists before adding one, and never give an existing name another meaning or exit code.

## Missing input

Prompts run only when stdin and stdout are TTYs, `CI` is unset, agent mode is off, and neither `--json` nor `--yes` is passed. Every prompt has a flag that answers it.

When the run cannot prompt and lacks a value, it exits `2` with `input_required`. `data.missing` names the flags or `<positionals>`, `data.choices` the values each one takes, the suggested one first, and `next` the command line to run again with the answer filled in and `--yes`.

A bare group prints its subcommands on stderr and exits `2`. Under `--json` it returns `usage` with the subcommands in `data.choices["<command>"]`.

## Agent mode

- **On** with `--agent yes`, `{{APP}}_AGENT=1`, or `--agent auto` (the default) when `detectAgent` finds an agent's variable in the env `run()` was given. `CURSOR_TRACE_ID` counts only when stdout is not a TTY, because a person's Cursor terminal sets it too.
- **What changes.** JSON is the default output, prompts are off, spinners are off, and a missing input, a confirmation or a login returns an `action_required` error document.
- **Help stays text** unless `--json` is given. A leaf with `shellOutput` (completion scripts) also stays text.
- **Opt out** with `--no-json` for text output, or `--agent no` for the whole mode.
- **`--agent` is a reserved global.** No command may take `--agent` as its own flag. PermDock had to rename `init --agent` to `--integration` and `skills install --agent` to `--client`.

## Effects and confirmation

Each leaf lists every effect it may have. These are PermDock's names; better-supabase describes the same idea as objects, such as `{ "kind": "database", "access": "read" }`, so the effects in `cli-commands-v2` are each CLI's own:

| Effect           | Meaning                                                 |
| ---------------- | ------------------------------------------------------- |
| `files`          | Writes files the CLI generates, through the `FilePlan`  |
| `rewrite`        | Edits files the project owns, such as source or scripts |
| `database:read`  | Connects to Postgres to read                            |
| `database:write` | Writes to Postgres                                      |
| `network`        | Calls a URL other than a database                       |
| `cloud:write`    | Publishes to the product's hosted service               |
| `install`        | Runs a package manager                                  |

- `--help` prints a leaf's effects on a `Side effects` line, and every command's docs page has a `## Side effects` table with the same list (`None` when empty).
- **Confirmation.** In agent mode, a run with `rewrite`, with `cloud:write`, or with `--force` over files the CLI did not write exits `2` with `confirmation_required`. better-supabase also asks before it writes to a database on another machine, resets a database or destroys a stack. `--dry-run` and `--check` write nothing and need no confirmation.

  ```json
  {
    "$schema": "https://{{app}}.com/schemas/cli-result-v2.json",
    "status": "action_required",
    "reason": "confirmation_required",
    "message": "init --force overwrites files {{bin}} did not write. Ask the user first, then run again with --yes --effects-digest 7f21dd17503845de.",
    "type": "https://{{app}}.com/docs/cli/errors#confirmation_required",
    "next": [
      {
        "command": "{{bin}} init --force --yes --effects-digest 7f21dd17503845de",
        "argv": [
          "{{bin}}",
          "init",
          "--force",
          "--yes",
          "--effects-digest",
          "7f21dd17503845de"
        ],
        "when": "after the user agrees"
      }
    ],
    "data": {
      "digest": "7f21dd17503845de",
      "effects": ["init --force overwrites files {{bin}} did not write"]
    },
    "userActionRequired": true,
    "retryable": false
  }
  ```

- **The agent shows the person `data.effects`**, and after they agree runs the command in `next`. `--yes` alone never confirms, because an agent adds it to everything, and neither does the digest without `--yes`.
- **The digest** is the first 16 lowercase hex characters of a SHA-256 over the effects and the command line, without `--effects-digest` and the flags that only change how the run talks (`--yes`, `--json`, `--agent`, `--color`, `--debug`). It confirms that one command line, and a digest for another one returns `confirmation_required` again. A CLI may bind more, as PermDock does with the working directory. Only the CLI that issued a digest reads it.
- **Hex matters.** A base64url value that starts with `-` parses as a flag, which happened in about 1 run in 64.
- **The `next` command shell-quotes** each argument that is not plain (`'it'\''s'`), so an agent can paste it.

## File writes

Every writing command goes through the one `FilePlan` in `core/files.ts`:

- The command lists the files it would create or update; the core does the rest.
- **`--dry-run`** prints the plan (`Would create`, `Would update`) and writes nothing.
- **`--check`** writes nothing and exits `1` (`check_failed`) when a file would change. It prints each stale file's name and a unified diff from disk to the generated text, cut to the first 40 lines, so the CI log shows the change.
- **`--force`** only overwrites files the CLI would otherwise keep. It never skips a safety check.
- **All or nothing.** Each file is staged beside its target, a failed stage removes the others before anything is replaced, and the run reports one `Created`, `Updated` or `Skipped` line per file.
- **A `rewrite`** refuses files with uncommitted changes in a git work tree (`file_conflict`, with the files in `data.files` and a `--dry-run` and a `--force` command in `next`), so `git diff` shows only the rewrite.

## Flag vocabulary

One meaning per word. A new flag reuses one of these before it adds a word.

- `--out <file>` writes one file (`-` for stdout); `--out-dir <dir>` writes a directory.
- `--format` picks the renderer; `--kind` picks the document (`catalog`, `json-schema`, `markdown`).
- `--only` and `--ignore` narrow what runs.
- `--force` only overwrites.
- `--fail-on <severity>` sets the threshold that fails a run.
- `--check` and `--dry-run` come from the `FilePlan`.
- `--db-url-stdin` reads the connection string of the database from stdin.
- **Global flags**, accepted anywhere before `--`: `--cwd`, `--config`, `--json`, `--yes` (`-y`), `--effects-digest`, `--agent`, `--debug`, `--color` and `--no-color`, and `--help`.

Flags are kebab-case. A boolean flag with a default of `true` documents its `--no-<name>` form.

## Parser

- **Strict.** An unknown command, an unknown flag or an undeclared positional exits `2` with the nearest match within a small edit distance. A flag with a fixed set rejects any other value with the list it accepts.
- **`--`** ends option parsing; the rest passes through to the leaf untouched.
- **Renames keep no alias.** The old spelling exits `2`: better-supabase answers `flag_renamed` with the replacement in `data.suggestion`, and PermDock answers `unknown_flag` or `unknown_command`. Record the rename in the changeset's old-to-new table and on the docs naming page. Renaming a flag that never shipped is free; drop its changeset row too.

## Secrets

- No flag takes a secret as its value. A secret arrives through a `--<name>-stdin` flag (`--db-url-stdin`) or the environment (`DATABASE_URL`). An empty env value counts as unset.
- `next` and the digest therefore never contain the secret.
- Every secret the run reads is registered, and stdout, stderr and errors redact it. Passwords in URLs are masked too.

## `--debug`

Prints the stack and cause of an error, and traces on stderr: agent mode on or off, the output format, the cwd, the config file found (or none) and the exit code. HTTP requests from `core/http.ts` log a redacted line each.

## Completion

- `{{bin}} completion bash|zsh|fish` prints a script that calls a hidden `__complete` command.
- Candidates come from the manifest: commands, flags and `enum` values.
- A flag or positional with a fixed set that is not an `enum` (ids from a catalogue, block or codemod names) gets a `complete` hook, lazy when it needs a heavy module. Hooks return ids, never file names.
- `completion` and `__complete` print text even in agent mode.

## Performance

- **Startup budget.** `scripts/cli-startup.ts` spawns the built bin 9 times per command and takes the median for `--version`, `--help` and the `--help` of the heaviest leaves. `scripts/cli-startup.json` records the medians and the limits:
  - `--help` takes at most 1.5 times `--version` plus 15 ms (`maxHelpRatio`, `helpSlackMs`);
  - per-command ceilings in milliseconds (PermDock: 150 for `--version`, 200 for each `--help`), enforced locally and only reported in CI, where runners share cores.
  - Put the before and after medians in the commit that moves them.
- **Root `--help`** prints the manifest's static table instead of loading every command.
- **The prompter, config loaders, typegen and parsers** load inside the command that needs them, through the lazy-import rule in [`architecture.md`](architecture.md).
- **Optional heavy peers** load only when the input needs them. For example, load the Supabase config loader only when `config.toml` contains `env(`, and parse it with `smol-toml` otherwise. The import has the fallback and comment the lazy-import rule requires, and a missing peer fails with the install line for the package manager in use.
- **Databases.** Independent queries run in parallel through a small pool. Every connection sets `connectionTimeoutMillis` and `statement_timeout`. Ctrl-C aborts in-flight work through an `AbortController` and closes the pool.
- **On-disk caches** live under `node_modules/.cache/{{bin}}`, keyed by a cheap fingerprint such as file sizes and modification times, or a hash of the config.

## Build

- tsdown, ESM, `platform: "node"`, entries `index` and `bin`, `neverBundle` for `node:*` and peer packages.
- `engines.node` matches the root.
- `publint` and `attw` run in `check:publish`. Library CLIs keep a size baseline.
- A library that ships its CLI in the main package keeps every CLI dependency out of the runtime entries, and its bundle test fails when a runtime entry reaches one.

## Product CLI auth

OAuth 2.1 against Supabase. See [`auth.md`](auth.md) for the pre-registered CLI client.

- **`login`** runs the authorization code flow with PKCE (S256) and `state` against `/auth/v1/oauth/authorize`, using the CLI public client:
  - A `node:http` loopback server on `127.0.0.1:<registered port>` handles `/callback`, with a 120-second timeout.
  - The CLI opens the browser and also prints the URL; `--no-browser` only prints it.
  - The CLI exchanges the code at the token endpoint.
- **The session** lives in `$XDG_CONFIG_HOME/{{app}}/session.json` (default `~/.config/{{app}}`, override `{{APP}}_CONFIG_DIR`) with mode `0600`.
  - It is validated with Valibot on every read and refreshed through the `refresh_token` grant before it expires.
  - `logout` deletes it. `whoami` calls the API's `me` procedure.
- **Non-interactive use** reads an access token from `{{APP}}_TOKEN` or `login --token-stdin`. Long-lived API keys are not part of the standard.
- **Agents** get `auth_required` (exit `2`, `userActionRequired: true`, `{{bin}} login` in `next`) instead of a browser flow.
- **API URL**, in order of precedence: `--api-url`, then `{{APP}}_API_URL`, then the config file, then production.
- The CLI never holds `sb_secret_`, never reads tables directly, and never logs tokens.

## Scaffolding and presets (`init` plus a web builder)

Applies when a product or library has an `init` command and a generated config, and usually a web builder (PermDock's `/create`). All three surfaces offer the same choices and stay in parity. PermDock's review found every kind of drift below.

- **One catalogue.** `src/preset/catalog.ts` owns every choice: id, title, description, `kind` and the defaults (`PRESET_DEFAULTS`).
  - The builder, the `init` flags, the codec, completion and the help text all read it.
  - Help never hard-codes a list such as `"b2b, agent, …"`. Flag descriptions and `complete` hooks are built from the catalogue ids.
- **One default.** The builder's start state, `resolvePreset` and the CLI all start from `PRESET_DEFAULTS`. PermDock's `/create` started with shadcn while the CLI started with no UI.
- **Every preset key has a CLI flag.** PermDock's `init` had no `--auth`, `--backend` or `--service`, so those choices were reachable only through `--preset <code>`.
  - A parity test checks that every key of the `Preset` type maps to an `init` flag.
  - A round-trip test runs `init` with `presetFlags(decodePreset(code))` for every catalogue case and checks it writes the same code.
  - `preset decode` prints the equivalent `init` flags line.
- **The same names on every surface.**
  - The preset JSON keys, the builder's step titles, the CLI flags and the docs table use one word per concept. PermDock had `agents` and `ui` in JSON and the builder but `--integration` in the CLI, so it merged them into one `integrations` list tagged by `kind`.
  - A choice's id matches its title and the library's own term: `audit` became `decision-log`, and `agents` became `operations`, after `defineOperations`.
  - Check every description against the real exports. One said `createPermDock` where core exports `getPermDockSync`, and one misspelt a package name.
- **Shareable codes store positions, not ids,** so renaming an id keeps old links working. Each catalogue list is append-only, and a removed choice keeps its slot as `retired`.
  - A layout change bumps the code version, for example from `p1` to `p2`.
  - Splitting a merged list back by `kind`, in catalogue order, keeps `p1` codes stable.
- **No option that generates nothing.** Every card describes only what the generator writes, and every choice changes files or dependencies.
  - PermDock's `drizzle` and `prisma` backends changed nothing, auth providers changed only a comment, and `cloud-snapshots` wrote only `cloud()`.
  - Wire the choice (`subjectFrom*`, `postgrestSources()`, `checkRow` and `toWhere`, provider dependencies, links to the adapter docs), or remove it.
- **The config is always written.**
  - `init` always generates `{{bin}}.config.ts` with every key the CLI's own config schema reads for the picked choices (PermDock: `permissions`, `policy`, `operations`, `rls`).
  - PermDock wrote it only with `rls`, so the `doctor` that `init` suggested next silently skipped the checks that need `policy` and `operations`.
  - A test runs the next command `init` prints on the generated project and expects it to pass.
- **`init` and `preset` follow the contract like every other command.**
  - An unknown id or code throws `CliError` with `invalid_value`, not text with exit `2`.
  - The JSON report goes in `data`: `{ preset, written, kept, dryRun, install, shadcn, docs }`.
  - The install, UI and `doctor` commands go in the result document's `next`, not in prose.
  - Writes go through the `FilePlan`.
  - Commands written before a contract change are the ones that drift. When the contract changes, audit every command, not only the ones being edited.
- **Generated code is type-checked.**
  - Every auth, backend and framework case is generated into a gitignored `.preset-check/` folder and type-checked.
  - Generator files stay under the 1,000-line limit by splitting per concern (`generate-auth.ts`, `generate-backend.ts`).
  - Watch for a generated file that collides with a folder of the same name (`permdock.ts` beside `permdock/`).
- **The builder UI** shows filtered views of the catalogue by `kind`, never hand-written lists. See [`ui.md`](ui.md).

## Pitfalls

- **Documents versus the result document.** Moving `--json` to the result document breaks anyone who redirected `--json` into a file. PermDock's own integration tests hit it with `permdock supabase inspect --json > manifest.json`.
  - A command whose output consumers store as a document writes it with `--out`.
  - Docs say "With `--json`, `data` is …", never "`--json` prints …".
  - Before changing a shape, grep integration tests, examples and docs for `--json` consumers.
- **Follow-up parity review.** After a CLI overhaul, review every surface that exposes the same choices: web builder, CLI, config, docs and skills. In PermDock that review found more drift than the overhaul itself.
- **Coverage.** Unreachable defensive branches make high CLI coverage expensive. The patterns that avoid them are in [`tests.md`](tests.md).

## Moving from contract 2

Every row is a breaking change, so it ships with a changeset that repeats the table. Grep scripts, workflows, skills and docs for the left column.

| Contract 2                                         | Contract 3                                                                |
| -------------------------------------------------- | ------------------------------------------------------------------------- |
| `cli-result-v1`, one envelope on stdout            | `cli-result-v2`: the result on stdout, a failure as one line on stderr    |
| `error` (`title`, `detail`, `code`, `exitCode`)    | `reason`, `message`, `type`, `data`, `userActionRequired` and `retryable` |
| `missing` and `choices` beside the error           | `data.missing` and `data.choices`                                         |
| `next` steps with `command` and `when`             | `next` steps with `command`, `argv` and `when`                            |
| Exit `3`                                           | Exit `2` with `userActionRequired: true`                                  |
| `--confirm <token>`                                | `--yes --effects-digest <digest>`                                         |
| `cli-commands-v1`                                  | `cli-commands-v2`, with `result` and `secret`                             |
| `usage_error`, `missing_input`, `consent_required` | `usage`, `input_required`, `confirmation_required`                        |
| `missing_config`, `dirty_worktree`                 | `config_not_found`, `file_conflict`                                       |

The v1 schemas are deleted in the same release; the package ships one current version of each.

## Tests and docs

- The CLI tests (in-process `run()`, help snapshots, schema validation, the bin smoke test, startup imports, the docs drift test, coverage) are in [`tests.md`](tests.md).
- The CLI pages (index, agent mode, errors, a page per command with its `## Side effects` table, naming) are in [`docs-site.md`](docs-site.md).
- The `cli` topic rule and the "CLI command or flag" row are in [`agent-files.md`](agent-files.md).
