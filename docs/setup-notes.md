# Setup notes

Decisions about Lens's tooling and checks, the upkeep log, and gaps that are known but not yet fixed. Newest first.

## 2026-12-02: agent docs

- `AGENTS.md` (repo facts plus the synced shared rules, the only agent instruction file), `PRODUCT.md` and `docs/architecture.md` follow Hawkeye's agent-files standard; `.tmp/` is git-ignored for worktrees.
- `docs/ARCHITECTURE.md` was renamed to `docs/architecture.md` and extended. The long reference parts of the old `AGENTS.md` moved to `docs/development.md`, `docs/export-import.md` and `docs/tasks-format.md`.
- Dropped from `AGENTS.md`: the generated RTK block (token-saving command prefixes), the agentmemory and cc-profile blocks. RTK still works as a tool if installed; `.rtk/filters.toml` is unchanged.
- `AGENTS.md` is in `.prettierignore` so lint-staged's Prettier does not rewrite the synced shared-rules block.
- Skills are pinned in `skills-lock.json`.

## Known gaps (not filled on purpose)

- No CI: lint, types and tests run only locally and in the pre-commit hook.
- No tests for the UI (`apps/ui`) and none for the schema package; only server scanners have tests.
- `openspec/config.yaml` still names `~/code/feature_worktrees` for feature worktrees; the shared rules now use `.tmp/<slug>`.
- `PHASE_REVIEW_SYNTHESIS.md` and `REVIEW_SUMMARY.md` at the repo root are old review notes for the export feature (March 2026) and could move into `openspec/changes/archive`.
- `PRODUCT.md` is inferred from the README; the owner hasn't confirmed it.
