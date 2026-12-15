# Docs (Fumadocs, for people and agents)

The docs app setup, the formats it serves, agent features, the API reference, required pages, SEO, content rules and drift checks.

Applies to product repos with the `docs` surface and to every library repo. Docs always run on Next.js, including when `app` is on Expo. The docs app follows the `nextjs-app-architecture` skill like every other surface (see [`nextjs.md`](nextjs.md)), and shares its chrome, copy buttons, sidebars, URL state and `DESIGN.md` layout with the other surfaces through [`web-design.md`](web-design.md).

- **Setup:** Fumadocs on Next.js with Base UI, served at `/docs` through Services. `fumadocs-ui` is installed as `npm:@fumadocs/base-ui`, at the same version as `fumadocs-core`.
- **Formats:**
  - `/llms.txt` and `/llms-full.txt`.
  - Per-page `.md` or `.mdx` routes.
  - `Accept: text/markdown` negotiation through `beforeFiles` rewrites with a `has` header condition, to a route handler that sets `Vary: Accept` on its own response, as in [`nextjs.md`](nextjs.md). A `proxy.ts` is the fallback only, and it always has a `matcher`.
- **Every page** has a copy-as-Markdown button, view options and a last-updated date. A page that offers an AI prompt puts the same prompt in its `.md` mirror.
- **Agent features:**
  - The docs MCP (see [`mcp.md`](mcp.md)).
  - Ask AI at `/docs/api/chat`: the AI SDK through the Gateway, with a search tool.
    - The client side is lazy. The chat panel and the AI SDK transport load through `next/dynamic` when the panel opens, and the import is prefetched on pointer enter over the trigger.
    - Never create the transport at module scope in a component that every page imports; it puts the AI SDK on every docs page.
  - A changelog page, rendered from the root `CHANGELOG.md` through `@fumadocs/local-md`.
- **API reference:**
  - `fumadocs-openapi` renders the committed spec. Scalar handles "try it".
  - Library repos add `fumadocs-typescript`.
  - Add `fumadocs-twoslash` only when pages contain twoslash code blocks, and then configure it with `typesCache: createFileSystemTypesCache()`. Unused twoslash still constrains the docs app's TypeScript version.
- **Required pages:**
  - Every public API.
  - Every CLI command, with a `## Side effects` table that lists the manifest's `effects` (`None` when empty). A command's JSON is described as "With `--json`, `data` is …", never "`--json` prints …".
  - A CLI index page with every global flag, the exit codes, the `cli-result-v2` result and error documents and the effects vocabulary.
  - A CLI agent-mode page: detection, what changes, the `action_required` error document, and confirmation with `--yes --effects-digest <digest>`.
  - A CLI errors page with one heading per `reason`, because the error document's `type` links to it.
  - A naming page that keeps the history of renamed flags and moved commands.
  - "Connecting tools": MCP install links and OAuth consent, OpenAPI with Scalar auth, and CLI `login`.
- **SEO:** OG images, `sitemap.ts` and `robots.ts`.
- **Content rules:**
  - Frontmatter `title` and `description`; no `# h1`.
  - Page order comes from `meta.json`.
  - Links use `/docs/<path>`.
  - Fenced code has a language and a `title`.
  - No bare `{`, `}` or `<` in prose.
  - Unbuilt features get a "Coming soon" callout.
- **Drift:** `docs:drift` checks commands, doctor codes, entries and `meta.json` against the code, plus the naming rules in [`architecture.md`](architecture.md). The CLI flags and side effects are checked from the manifest (see [`tests.md`](tests.md)).
  - `doctor` or `docs:drift` reports a gap when `fumadocs-twoslash` is installed and no page contains a twoslash block.
  - It also reports a gap for a `proxy.ts` without a `matcher`.
