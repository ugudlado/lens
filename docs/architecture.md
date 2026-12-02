# Lens: architecture

## Overview

Lens is a Claude Code plugin (`.claude-plugin/plugin.json`, `commands/open.md`, `hooks/`) wrapping a pnpm monorepo with three packages:

```
├── packages/schema/    @lens/schema — shared TypeScript types
├── apps/server/        @lens/server — Hono 4 backend, scanner, file watcher
└── apps/ui/            @lens/ui — React 19 + Vite 6 dashboard
```

## Backend

Hono 4 on Node.js. Pure filesystem reads/writes — no database. SSE for live reload.

**Scanner** (`apps/server/src/scanner/`):

- Individual scanner modules for each of the 13 config surfaces
- Each scanner knows file paths for all scope levels (managed, global, project, local)
- Returns typed config objects with source file metadata

**Watcher** (`apps/server/src/watcher.ts`):

- Uses native `fs.watch({ recursive: true })` — FSEvents on macOS (single kernel watcher per tree)
- Filters events to config-relevant paths only, triggers SSE to connected clients

**Key patterns:**

- Route files export `new Hono()` instances mounted in `index.ts`
- Scanner modules export scan functions returning typed config objects
- SSE stream for live config reload (no WebSocket)

## Frontend

React 19 SPA with Tailwind CSS (dark theme: background `#0a0a0f`, accent purple `#6c5ce7`). No router library — `useState`-based navigation with History API (`pushState`/`popstate`).

**State:** Local `useState` only — no global state library.

**API calls:** Native `fetch()` with relative URLs. Vite proxies `/api` and `/events` to `localhost:37001`.

**SSE:** EventSource connection to `/api/events` for live config reload when files change on disk.

## API

| Endpoint      | Method | Description                         |
| ------------- | ------ | ----------------------------------- |
| `/api/config` | GET    | Scan and return all config surfaces |
| `/api/update` | PATCH  | Write config changes back to files  |
| `/api/events` | GET    | SSE stream for live config reload   |

## Config Surfaces

Lens reads and writes 13 Claude Code configuration surfaces:

| Surface       | Description                       |
| ------------- | --------------------------------- |
| CLAUDE.md     | Project instructions and guidance |
| settings.json | Configuration preferences         |
| Permissions   | Tool and resource access control  |
| MCP Servers   | Tool server integrations          |
| Hooks         | Event-driven automations          |
| Skills        | Reusable agent capabilities       |
| Agents        | Configured sub-agents             |
| Rules         | Path-scoped behavior rules        |
| Commands      | Custom slash commands             |
| Memory        | Persistent context storage        |
| Plugins       | Marketplace extensions            |
| Models        | Model configuration               |
| Sandbox       | Sandbox configuration             |

## Scope Levels

Each surface is read across all scope levels, merged to compute effective values:

1. **Managed** — System-level (read-only)
2. **Global** — `~/.claude/` (read-only by default, toggle to enable writes)
3. **Project** — `.claude/` in project root
4. **Local** — `.claude/` local overrides (gitignored)

## Build

```
pnpm build   # schema → server → UI (order matters)
```

Dist artifacts (`apps/server/dist/`, `apps/ui/dist/`, `packages/schema/dist/`) are committed to git for zero-build-step plugin installation.

## Layers and where code goes

- `packages/schema` holds the shared types. It builds with `tsc` to a committed `dist/` (`dist/index.js` and `index.d.ts`) that the server and UI import as `@lens/schema`; neither imports the other.
- TypeScript strict mode across all packages.
- Server: a new config surface gets a scanner in `apps/server/src/scanner/` (with a test in `__tests__/`) wired into `scanner/index.ts`; HTTP endpoints go in `apps/server/src/routes/` as `new Hono()` instances mounted in `index.ts`; health and suggestion rules live in `src/suggestions/`.
- UI: components in `apps/ui/src`, state is local `useState`, API calls are plain `fetch` with relative URLs.
- Plugin glue stays at the repo root: `commands/` (the `/lens:open` slash command), `hooks/` (the `SessionStart` hook that starts the server in the background and cleans old cached versions), `.mcp.json`.
- Conventions: `kebab-case.ts` file names, `.js` extensions on intra-package ESM imports, error responses as `c.json({ error: "message" }, status)`.

## Data

No database. Lens reads and writes Claude Code's own files (`~/.claude/`, project `.claude/`, `.mcp.json`, `.claude.json`, plugin caches) and keeps its workspace list in `~/.config/lens/workspaces.json`. Writes to global and managed scope are gated behind a UI toggle (`EditingContext.allowGlobalWrites`).

## Integrations

- Claude Code itself: plugin install via the `ugudlado/claude-marketplace` marketplace (`claude plugin install lens@ugudlado`), the installed-plugins cache at `~/.claude/plugins/cache/ugudlado/lens`, and `installed_plugins.json`.
- The session-start hook runs the server from the live repo (`~/code/lens`) when `apps/server/dist/index.js` exists there, otherwise from the newest cached plugin version.
- Local only: the server listens on port 37001 (`PORT`); the UI dev server runs on 3000 and proxies `/api` and `/events`.

## Decisions

- Dist artifacts are committed so a plugin install needs no build step; rebuild with `pnpm build` and commit them after source changes.
- SSE rather than WebSocket for live reload; native `fs.watch` (FSEvents on macOS) rather than a watcher library.
- No router library and no global state library; navigation is `useState` plus the History API.
- Export and import cover project scope only; imported names are validated before touching the filesystem ([export-import.md](export-import.md)).
- Specs and plans for features live under `openspec/changes/`; the `tasks.md` format is in [tasks-format.md](tasks-format.md).
