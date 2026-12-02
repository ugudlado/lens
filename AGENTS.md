# Working on Lens (for agents)

Lens is a web dashboard, shipped as a Claude Code plugin, that scans, shows and edits all 13 Claude Code configuration surfaces (CLAUDE.md, settings, permissions, MCP servers, hooks, skills, agents, rules, commands, plugins, models, memory, sandbox) across managed, global, project and local scope. A pnpm monorepo: `packages/schema` (shared types), `apps/server` (Hono 4 on Node, pure filesystem, SSE live reload) and `apps/ui` (React 19, Vite 6, Tailwind). [README.md](README.md) covers install and features.

## Commands

| What | Command |
| --- | --- |
| Lint | `pnpm lint` (format: `pnpm format:check`) |
| Types | `pnpm type-check` |
| Tests | `pnpm test` (vitest, server only; none for the UI) |
| Dead code | `pnpm knip` |
| Build | `pnpm build` (schema, then server, then UI; order matters) |
| Dev | `PORT=3000 pnpm dev` (UI on :3000, server on :37001) |

## Read before you change

- **What it is for and its constraints:** [PRODUCT.md](PRODUCT.md).
- **How it's built:** [docs/architecture.md](docs/architecture.md).
- **Decisions, upkeep log and known gaps:** [docs/setup-notes.md](docs/setup-notes.md).
- **Runtime verification, gotchas, agent restrictions:** [docs/development.md](docs/development.md).
- **Export/import feature and its security rules:** [docs/export-import.md](docs/export-import.md).
- **`tasks.md` format used by spec tooling:** [docs/tasks-format.md](docs/tasks-format.md).

## Rules

- There is no CI. The pre-commit hook runs lint-staged and `pnpm type-check`. Before you push or merge, run `pnpm type-check`, `pnpm lint`, `pnpm format:check`, `pnpm knip` and `pnpm test` yourself.
- `apps/server/dist/`, `apps/ui/dist/` and `packages/schema/dist/` are committed on purpose (plugin install has no build step) and the session-start hook runs the server from `~/code/lens` when its `dist` exists. After source changes run `pnpm build` and commit the updated dist; don't delete or gitignore it.
- After changing schema types, run `pnpm --filter @lens/schema build` before `pnpm type-check`; the server imports the built schema.
- A release bumps `package.json` (and `.claude-plugin/plugin.json`) in the same commit as `CHANGELOG.md`.
- Global (`~/.claude/`) and managed config are read-only unless the user turns on global writes; keep project and local edit buttons always visible.
- Names from imported JSON must be rejected if they contain `/`, `\` or `..` before building paths.
- Linear tickets use team Home Labs (team ID `80452c36-1579-49d6-9e6e-59afbb82bce5`), prefix `HL`.
- Don't push; the dev server is allowed for UI checks, one per worktree (details in [docs/development.md](docs/development.md)).

<!-- shared-rules:start v=246e2137 (synced from Hawkeye skills/project-setup/agent-files/shared-rules.md; edit it there) -->
## Shared rules (every project)

Every repo carries the same copy of this section, so each one works on its own without user-global instructions. Don't edit it here: change the source in Hawkeye (`skills/project-setup/agent-files/shared-rules.md`) and sync it to the repos with `pnpm agent-files`.

### Memory

- Shared memory is **Basic Memory** (MCP server `basic-memory`, project `memory`), used by Claude Code, Codex, pi and Hermes on every machine, so work can move between agents.
- Before starting, search it for this repo (`bm_search`, then `bm_read` or `bm_context`). Recent sessions from other agents are there.
- Save durable facts, decisions and preferences with `bm_write` into `<repo>/notes/` (the git repo's name; a worktree counts as its repo), or `global/notes/` when they aren't tied to one repo. Read first and update an existing note instead of adding a near-duplicate. Session notes are captured automatically; don't write them by hand.
- Decisions and known gaps about this repo's own setup also go in `docs/setup-notes.md`.

### Project docs

Every repo has the same docs, and `AGENTS.md` links them under **Read before you change**:

- `PRODUCT.md`: what the product is, who it's for, what it must and must never do. Product truth; read it before changing behaviour.
- `docs/architecture.md`: how it's built: layers and where code goes, data flow, storage, integrations, and the decisions behind them.
- `docs/setup-notes.md`: decisions about tooling, the upkeep log, known gaps.
- `README.md`: how a person runs it.

When a change alters what one of these says, update it in the same PR. Keep `AGENTS.md` to what an agent needs every session and link the rest.

### How work is done

- A change that ends in a PR follows the `develop` skill. The development skills (`explorer`, `designer`, `design-reviewer`, `developer`, `code-reviewer`, `qa-tester`, `learner`) live in `ugudlado/agent-skills` (`~/code/agent-skills`); improve them there, not in a copy.
- New projects, setup gaps, security reviews and upkeep (PR triage, green checks, branch cleanup) follow Hawkeye's `skills/project-setup` skill.
- Keep the main checkout on `main` with no uncommitted changes. Do branch work in a worktree inside the repo's own `.tmp/` folder (`git worktree add .tmp/<slug> -b <branch>`; `.tmp/` is git-ignored). Repo scratch files go in `.tmp/` too.
- Commit, push, open or merge a PR only when asked. Run the repo's checks (the Commands above) before calling a PR ready; when the repo has no CI, paste the local results in the PR.
- After a merge, delete the branch locally and on `origin`. When cleaning up, compare a branch's content with `main`: `git branch --merged` misses squash merges.
- The repo is self-sufficient: the rules, plugins and MCP servers it needs are declared in it (`AGENTS.md`, `.claude/settings.json`, `.mcp.json`), not in user-global config. `AGENTS.md` is the one instruction file every agent reads; there is no `CLAUDE.md`.
- Skills are installed per repo with `npx skills` and pinned in `skills-lock.json` (committed); `.agents/skills/` and the `.claude/skills/<name>` links are git-ignored. After cloning, and in each new `.tmp/<slug>` worktree (both folders are git-ignored), restore them with `npx -y skills@1.10.0 install -a claude-code codex -y`. Never install skills globally (`-g`).

### Working rules

- When a constraint is ambiguous (units, types, API shape), state your assumption before building.
- Before a destructive or scope-expanding change (deleting files or branches, changing tracked config), say why and check there isn't a smaller fix.
- Check versions, libraries and external APIs in their docs or on the web, not from memory. Before planning tests, check the test tooling is actually installed.
- Secrets are never printed, logged or committed. Keep `.env*` ignored and an `.env.example` instead.
- Flag a security issue outside the task's scope; don't fix it silently.
- If you don't know, say so and say how you'd find out.
- In a sandbox, `gh` and `git push` can fail with a TLS error (`x509: OSStatus -26276`), and tests that bind a local port fail when port binding is blocked. Re-run those outside the sandbox before calling it a bug.

### Communication

- Short by default, conclusions first. No filler. Don't play down technical risk.
- Disagree when you have a reason, and say how sure you are. When something is unclear, ask one focused question.

### Models

- **Opus drives**: it orchestrates, plans, scopes, integrates and makes the decisions.
- **Fable reviews**: plans before implementation, and code and PRs before merge.
- **Smaller models execute**: Sonnet by default, Haiku for mechanical edits, Opus for judgment-heavy execution (cross-cutting refactors, tricky merges, subtle debugging). The driver checks their result (runs the checks, reads the diff) before committing.
<!-- shared-rules:end -->
