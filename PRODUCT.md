# Lens: product

What Lens is, who it's for and the rules it must keep. Facts come from the README and the plugin manifest; the rest is marked "(inferred)". The owner has not confirmed this file.

## What it does

Lens is a local web dashboard, installed as a Claude Code plugin (`/lens:open`), that shows every Claude Code configuration surface in one place: CLAUDE.md, settings, permissions, MCP servers, hooks, skills, agents, rules, commands, plugins, models, memory and sandbox. Each entry shows its scope (managed, global, project, local), the Effective view merges scopes into what Claude actually sees, and entries can be added, edited, enabled or disabled, deleted, and copied or moved between scopes. It also exports and imports project config as JSON, searches everything with Cmd+K across workspaces, and reloads live when files change on disk.

## Users

- **Claude Code users with several repos** who want to inspect and tidy their config on a laptop browser (inferred: the owner and other people installing it from the `ugudlado/claude-marketplace` marketplace).

## Must

- Read from and write back to the real Claude Code files in the right scope; no database.
- Show the source file and scope of every entry, and the effective merged value.
- Keep global and managed config read-only unless the user turns on global writes.
- Import only into project scope and reject unsafe names before building paths.
- Work after a plugin install with no build step (dist is committed).
- Update the UI live through SSE when files change.

## Must not

- Write to managed or global files without the explicit toggle.
- Send config anywhere off the machine (inferred: it is a local server on port 37001).
- Break the zero-build install by dropping the committed dist.

## Not now

- Authentication or remote access (inferred: single-user and local).
- A database, a router library or global client state; the UI is deliberately simple.
- Tests for the UI (none exist today).
