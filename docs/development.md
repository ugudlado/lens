# Lens: development notes

Moved out of `AGENTS.md`. Commands live in `AGENTS.md`; this is the longer reference.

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
