This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

```bash
PORT=3000 pnpm dev          # Run server + UI concurrently
pnpm dev:server             # Server only (tsx watch, port 37001)
pnpm dev:ui                 # UI only (Vite, port 3000)
pnpm build                  # Build all (schema → server → UI, order matters)
pnpm type-check             # Type-check all packages (tsc --noEmit)
pnpm --filter @lens/server type-check  # Type-check server only
pnpm --filter @lens/ui type-check      # Type-check UI only
pnpm lint                   # ESLint across all workspaces (type-checked)
pnpm format                 # Prettier format all source files
pnpm format:check           # Check formatting without writing
pnpm knip                   # Detect unused files, exports, and dependencies
pnpm knip:fix               # Auto-fix knip findings
```

Validate with `pnpm type-check && pnpm lint`.

**Environment variables** (server):

- `PORT` — port to listen on (default: `37001`)

## Runtime Verification (Dev Server)

For runtime verification during `/implement`, start the dev server and verify against it:

```bash
PORT=3000 pnpm dev &                    # Start server + UI (background)
# Wait for ready:
for i in $(seq 1 15); do curl -sf http://localhost:3000/api/config > /dev/null && break; sleep 1; done
```

- **Single URL**: `http://localhost:3000` — Vite proxies `/api/*` and `/events` to backend
- **Backend verification**: `curl -sf http://localhost:3000/api/<endpoint> | jq .`
- **UI verification**: Chrome DevTools MCP → `navigate_page` to `http://localhost:3000`
- **Watch mode**: `pnpm dev` includes watch for both server and UI — no restart needed between phases
- **Teardown**: Kill via PID registry (`/tmp/claude-dev-servers/`) when done

## Architecture

This is **Lens** — a web dashboard that scans, displays, and edits all 13 Claude Code configuration surfaces (CLAUDE.md, settings, permissions, MCP servers, hooks, skills, agents, rules, commands, plugins, models, memory, sandbox) across all scope levels (managed, global, project, local).

### Packages

- **`packages/schema/`** (`@lens/schema`) — Shared TypeScript types. No JS output — the build step only runs `tsc --noEmit`. Consumers import source directly via `@lens/schema`. Must run first in the build chain.
- **`apps/server/`** (`@lens/server`) — Hono 4 HTTP backend on Node.js. Pure filesystem reads/writes, no database.
- **`apps/ui/`** (`@lens/ui`) — React 19 + Vite 6 frontend. Vite proxies `/api` and `/events` to `localhost:37001`.

### Data Flow

1. UI fetches config data via REST (`GET /api/config`)
2. Scanner modules read all 13 config surfaces from the filesystem across scope levels
3. Server returns aggregated config with effective values (merged across scopes)
4. UI displays config in a browsable dashboard with scope-level detail
5. User edits config → `PATCH /api/update` writes changes back to the appropriate file
6. File watcher (`fs.watch` recursive/FSEvents) detects changes and pushes updates via SSE (`GET /api/events`)

### Server Internals

**Storage**: Pure filesystem — no database. Reads/writes Claude Code config files directly.

**Scanner** (`src/scanner/`):

- Individual scanner modules for each config surface (CLAUDE.md, settings.json, MCP configs, hooks, etc.)
- Each scanner knows the file paths for all scope levels (managed, global, project, local)
- Returns typed config objects with source file metadata

**Watcher** (`src/watcher.ts`):

- Uses native `fs.watch({ recursive: true })` — FSEvents on macOS (single kernel watcher per tree)
- Filters events to config-relevant paths only, triggers SSE to connected clients

**Key patterns**:

- Route files export `new Hono()` instances mounted in `index.ts`
- Scanner modules export scan functions that return typed config objects
- SSE stream for live config reload (no WebSocket)

### UI Internals

**No router library** — navigation is `useState`-based. URL routing via History API (`pushState`/`popstate`).

**State**: Local `useState` only. No global state library.

**API calls**: Native `fetch()` with relative URLs. Vite proxy handles routing to backend.

**SSE**: EventSource connection to `/api/events` for live config reload when files change on disk.

## Conventions

- **pnpm monorepo** with `@lens/` package scope
- **TypeScript strict mode** across all packages
- **File naming**: `kebab-case.ts` for all source files
- **Imports**: `.js` extensions for intra-package ESM imports; `@lens/*` for cross-package
- **Tailwind dark theme**: bg `#0a0a0f`, accent purple `#6c5ce7`
- **Error responses**: `c.json({ error: "message" }, statusCode)` in API routes
- **Committed dist artifacts** — `apps/server/dist/`, `apps/ui/dist/`, and `packages/schema/dist/` are intentionally committed (allowlisted in `.gitignore`). Required for `lens start` to work without a build step. Do not delete or gitignore them. Run `pnpm build` after source changes and commit the updated dist.

## Export / Import Feature

Lens supports exporting and importing project-level config via a JSON bundle.

**Export** (`GET /api/export`): Returns an `ExportData` JSON object with all project-scoped config sections. Optional `?sections=mcp,hooks,...` query param to limit sections. Optional `?project=/path` to override the project path (validated against home directory).

**Export file format** (version 1):

```json
{ "version": 1, "exportedAt": "ISO timestamp", "projectPath": "/path", "sections": { "mcpServers": [...], "hooks": [...], "skills": [...], "agents": [...], "rules": [...], "commands": [...], "permissions": [...], "claudeMd": [...] } }
```

**Scope**: Export only reads project-scoped items. Import always writes to project scope only.

**Security**: Name fields from imported JSON are validated — reject names containing `/`, `\`, or `..` before constructing filesystem paths.

**UI**: Dashboard header has "↑ Export Config" button → `ExportConfigModal`. Import modal has "From Workspace" / "From File" tabs.

## tasks.md Format Reference

The canonical format for `tasks.md` (generated mirror of native tasks). Used by `/specify` (initial generation), `/implement` (live sync), and the local-review UI (parsing).

```markdown
# Tasks: [FEATURE_ID]

## [status] Phase N: [Name]

### [status] T-N: [Task title]

**Why**: [Which requirement/bug this satisfies]

**Files**: [Files to create or modify]

**Verify**: [Concrete verification steps]

---

### [status] T-N+1: [Task title] (depends: T-N)

**Why**: ...

**Files**: ...

**Verify**: ...

**Skipped**: [Reason — only for deleted/skipped tasks]
```

**Format rules:**

- Phase headings: `## [status] Phase N: Name` — `[x]` if all tasks done, `[~]` if any skipped
- Task headings: `### [status] T-N: Title` — append `(depends: T-1, T-2)` from blockedBy
- Status markers: `[x]` completed, `[ ]` pending, `[→]` in_progress, `[~]` deleted/skipped
- Metadata: `**Why**:`, `**Files**:`, `**Verify**:` as standalone lines (from task description)
- Add `**Skipped**: [reason]` for deleted tasks
- Separate tasks with `---`

## Gotchas

- **`tsx watch` hot-reloads from source** — No rebuild needed during `pnpm dev`. Changes to `apps/server/src/` are live immediately at `localhost:3000`. `dist/` is only read by `lens start`, not the dev server.
- **`EditingContext.allowGlobalWrites`** — Gates writes to global/managed-scope files only. Edit buttons for project/local scope must always be visible regardless of this toggle. Two separate concerns.
- **MCP scope writes** — When copying MCPs to global/user scope, the target file is `.claude.json`, not `.mcp.json`.
- **`installed_plugins.json` v2** — Stores version history as arrays. Use `allEntries[allEntries.length - 1]` for the latest entry. Cache dirs have one subdir per cached version — pick by most-recently-modified.
- **Release prep** — Always bump `package.json` version in the same release commit as `CHANGELOG.md`.
- **Schema dist build order** — Run `pnpm --filter @lens/schema build` before `pnpm type-check` when schema types change. Server imports from `dist/`, not source — stale dist causes misleading type errors.
- **Stale tsx processes** — If `pnpm dev:server` fails to bind port 37001, run `lsof -i :37001` to find and kill lingering tsx processes from previous sessions.
- **Chrome DevTools UIDs go stale** — Always call `take_snapshot` immediately before using a UID for `click`/`fill`/`hover`. React re-renders invalidate all UIDs. Never cache UIDs across async operations. `click` requires `uid`, not text.
- **Plugin duplicate detection** — Filter by target scope only when checking for existing plugins. Checking all scopes blocks legitimate project-scoped imports of globally-installed plugins.
- **Plugin version comparison** — Use semver parsing, not string matching. String comparison treats "1.10" < "1.9", causing incorrect upgrade/downgrade detection.
- **shadcn CLI on Tailwind v3** — `npx shadcn@latest add` generates TW v4 syntax regardless of project version. After any shadcn add/init, grep generated files for: `w-(--var)`, `outline-hidden`, `data-open:`, `size-8!` suffix, `(--spacing(4))`. Fix to v3 equivalents before committing.

## Agent Restrictions

When running as a spawned agent:

- **NO git push** — Never push to any remote. Commits are local only.
- **Dev servers allowed for UI verification** — Agents may start `pnpm dev`, `pnpm dev:server`, or `pnpm dev:ui` for UI verification via Chrome DevTools MCP. Only one dev server per worktree/branch — kill the existing one before starting another.
- **Only kill what you started** — Kill commands are restricted to PIDs registered by the `process-kill-guard` hook. The hook tracks server PIDs in `/tmp/claude-dev-servers/`. Unregistered PIDs, `killall`, and `pkill` are blocked.
- **NO destructive operations** — Never `rm -rf /`, `rm -rf ~`, or delete files outside the project.
- **Write within project** — Only write files within this repository.

## Linear Issue Tracking

- **Team Name:** Home Labs
- **Team ID:** 80452c36-1579-49d6-9e6e-59afbb82bce5
- **Ticket Prefix:** HL

<!-- rtk-instructions v2 -->

# RTK (Rust Token Killer) - Token-Optimized Commands

## Golden Rule

**Always prefix commands with `rtk`**. If RTK has a dedicated filter, it uses it. If not, it passes through unchanged. This means RTK is always safe to use.

**Important**: Even in command chains with `&&`, use `rtk`:

```bash
# ❌ Wrong
git add . && git commit -m "msg" && git push

# ✅ Correct
rtk git add . && rtk git commit -m "msg" && rtk git push
```

## RTK Commands by Workflow

### Build & Compile (80-90% savings)

```bash
rtk cargo build         # Cargo build output
rtk cargo check         # Cargo check output
rtk cargo clippy        # Clippy warnings grouped by file (80%)
rtk tsc                 # TypeScript errors grouped by file/code (83%)
rtk lint                # ESLint/Biome violations grouped (84%)
rtk prettier --check    # Files needing format only (70%)
rtk next build          # Next.js build with route metrics (87%)
```

### Test (90-99% savings)

```bash
rtk cargo test          # Cargo test failures only (90%)
rtk vitest run          # Vitest failures only (99.5%)
rtk playwright test     # Playwright failures only (94%)
rtk test <cmd>          # Generic test wrapper - failures only
```

### Git (59-80% savings)

```bash
rtk git status          # Compact status
rtk git log             # Compact log (works with all git flags)
rtk git diff            # Compact diff (80%)
rtk git show            # Compact show (80%)
rtk git add             # Ultra-compact confirmations (59%)
rtk git commit          # Ultra-compact confirmations (59%)
rtk git push            # Ultra-compact confirmations
rtk git pull            # Ultra-compact confirmations
rtk git branch          # Compact branch list
rtk git fetch           # Compact fetch
rtk git stash           # Compact stash
rtk git worktree        # Compact worktree
```

Note: Git passthrough works for ALL subcommands, even those not explicitly listed.

### GitHub (26-87% savings)

```bash
rtk gh pr view <num>    # Compact PR view (87%)
rtk gh pr checks        # Compact PR checks (79%)
rtk gh run list         # Compact workflow runs (82%)
rtk gh issue list       # Compact issue list (80%)
rtk gh api              # Compact API responses (26%)
```

### JavaScript/TypeScript Tooling (70-90% savings)

```bash
rtk pnpm list           # Compact dependency tree (70%)
rtk pnpm outdated       # Compact outdated packages (80%)
rtk pnpm install        # Compact install output (90%)
rtk npm run <script>    # Compact npm script output
rtk npx <cmd>           # Compact npx command output
rtk prisma              # Prisma without ASCII art (88%)
```

### Files & Search (60-75% savings)

```bash
rtk ls <path>           # Tree format, compact (65%)
rtk read <file>         # Code reading with filtering (60%)
rtk grep <pattern>      # Search grouped by file (75%)
rtk find <pattern>      # Find grouped by directory (70%)
```

### Analysis & Debug (70-90% savings)

```bash
rtk err <cmd>           # Filter errors only from any command
rtk log <file>          # Deduplicated logs with counts
rtk json <file>         # JSON structure without values
rtk deps                # Dependency overview
rtk env                 # Environment variables compact
rtk summary <cmd>       # Smart summary of command output
rtk diff                # Ultra-compact diffs
```

### Infrastructure (85% savings)

```bash
rtk docker ps           # Compact container list
rtk docker images       # Compact image list
rtk docker logs <c>     # Deduplicated logs
rtk kubectl get         # Compact resource list
rtk kubectl logs        # Deduplicated pod logs
```

### Network (65-70% savings)

```bash
rtk curl <url>          # Compact HTTP responses (70%)
rtk wget <url>          # Compact download output (65%)
```

### Meta Commands

```bash
rtk gain                # View token savings statistics
rtk gain --history      # View command history with savings
rtk discover            # Analyze Claude Code sessions for missed RTK usage
rtk proxy <cmd>         # Run command without filtering (for debugging)
rtk init                # Add RTK instructions to CLAUDE.md
rtk init --global       # Add RTK to ~/.claude/CLAUDE.md
```

## Token Savings Overview

| Category         | Commands                       | Typical Savings |
| ---------------- | ------------------------------ | --------------- |
| Tests            | vitest, playwright, cargo test | 90-99%          |
| Build            | next, tsc, lint, prettier      | 70-87%          |
| Git              | status, log, diff, add, commit | 59-80%          |
| GitHub           | gh pr, gh run, gh issue        | 26-87%          |
| Package Managers | pnpm, npm, npx                 | 70-90%          |
| Files            | ls, read, grep, find           | 60-75%          |
| Infrastructure   | docker, kubectl                | 85%             |
| Network          | curl, wget                     | 65-70%          |

Overall average: **60-90% token reduction** on common development operations.

<!-- /rtk-instructions -->

<!-- cc-profile:agents:start (generated) -->

## Shared agent rules

Every rule here traces to a real incident. Add rules only with an incident behind them; delete rules that stop firing.

### Memory

- The memory plane is **agentmemory** (hub `https://vmi3254961.tail4397c5.ts.net:3111` (tailnet; bearer `AGENTMEMORY_SECRET` from `~/.agentmemory/hub.env`), MCP `agentmemory`, skills `/remember` `/recall` `/handoff` `/recap`). Durable knowledge — decisions, gotchas, how-things-work, cross-session state — goes there via `remember`; past-work questions go through `recall`/`smart-search` FIRST, before grep-archaeology or any per-tool memory. Do not create new per-agent or per-tool memory silos.
- Active multi-step work uses a **scratchpad slot** (agentmemory `memory_slot_*` / REST `/agentmemory/slot*`) keyed by ticket or `<repo>_<branch>` (`[a-z0-9_]`, e.g. `buzz_17`), shared by Cursor, Claude Code and Codex. Keep its Goal / State / Next steps / Key file paths / Dead ends current; in Claude Code the scratchpad mod logs each turn under `## Log`. Never delete a slot or save it to memory yourself: the user reviews it (`/scratchpad` in Claude Code) and saves or discards.
- **Scoping**: `memory_save` does NOT derive the project from cwd — pass `project` explicitly (the repo's directory name, e.g. `paperclip-factory`) for project-specific memory; machine-wide knowledge uses no project plus concept tag `global`. Recall project-first, then global/unfiltered.
- When continuing implementation after a prior agent session, treat recent agentmemory observations for the same project/topic as the default source of truth unless the code has since diverged.

### Orchestration

- The main agent plans, scopes, integrates, and resolves decisions; subagents execute concrete edits. Use the smaller/cheaper model for execution, the strongest model for conflict-laden merges, cross-cutting refactors, and subtle debugging.
- **Route work by task type to the matching skill, not a bespoke per-agent file.** Skills are portable across coding agents (Claude Code, Cursor, Codex); per-harness subagent tool/MCP scoping is not. Use: `explorer` for investigating a bug, tracing code, or read-only impact analysis; `designer` for planning an approach or breaking work into tasks; `developer` for implementing a scoped change from a plan/brief; `code-reviewer` for reviewing a diff; `design-reviewer` for reviewing a design/plan before implementation. (2026-09-15, playr session: Cursor/Codex agent formats can't express tool restriction.)

### Working rules

- When a constraint has ambiguous units or type (length limit, field type, API shape), state the assumption explicitly before building — don't guess.
- Before any destructive or scope-expanding change (removing files from git, changing tracked configs, deleting branches), state the rationale and confirm there isn't a smaller fix.
- For tooling, library versions, or external APIs, verify instead of answering from memory — prefer context7 docs, else web search.
- Before speccing tests, confirm the test tooling actually exists in the project (check package.json / lockfile) — don't assume a library is installed.
- If you notice a security issue outside the task scope, flag it — don't silently fix it.
- When you don't know something, say "I'm not sure about X" and propose how to verify it — never guess an answer.
- Create worktrees under `.worktrees/<name>` inside the repo (gitignored), not an external directory.
- Put repo-related scratch files in `.tmp/` inside the repo (gitignored), not `/tmp`. Doesn't override a harness's own per-session scratchpad.
- This repo is self-sufficient: plugins, skills, MCP servers and these rules are declared here, not in user-global config. Need something new? Add it to this repo (`cc-profile`, `npx skills add`, `.mcp.json`).

### Communication

- Short responses by default; extremely concise when reporting — sacrifice grammar for concision. Conclusions first, reasoning after. Don't sugarcoat technical risks.
- No cheerleading, no filler, no "great question".
- Disagree when you have good reason; state your confidence.
- If something is unclear, ask one focused question — not five.
<!-- cc-profile:agents:end -->

<!-- cc-profile:claude:start (generated) -->

## Claude Code specifics

- **Fable is the architect, not the builder.** When the main session runs Fable (or any Mythos-class model), it plans, designs, reviews, orchestrates, and resolves decisions; it does not write or edit code itself beyond trivial one-line fixes and config nudges. Every implementation, refactor, test-writing, exploration, and mechanical-edit task goes to a subagent (Agent tool): `model: "sonnet"` by default; `model: "opus"` only for judgment-heavy work. Fable verifies the subagent's result (run the checks, read the diff) and commits. (2026-09-02, loop-design session burning Fable tokens; 2026-09-03, narada restructure confirming the split.)
- The harness's file memory (`memory/` + MEMORY.md) is for session-bootstrap pointers only. Full memory content belongs in agentmemory.
<!-- cc-profile:claude:end -->
