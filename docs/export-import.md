# Lens: export and import

Lens supports exporting and importing project-level config via a JSON bundle.

**Export** (`GET /api/export`): Returns an `ExportData` JSON object with all project-scoped config sections. Optional `?sections=mcp,hooks,...` query param to limit sections. Optional `?project=/path` to override the project path (validated against home directory).

**Export file format** (version 1):

```json
{ "version": 1, "exportedAt": "ISO timestamp", "projectPath": "/path", "sections": { "mcpServers": [...], "hooks": [...], "skills": [...], "agents": [...], "rules": [...], "commands": [...], "permissions": [...], "claudeMd": [...] } }
```

**Scope**: Export only reads project-scoped items. Import always writes to project scope only.

**Security**: Name fields from imported JSON are validated — reject names containing `/`, `\`, or `..` before constructing filesystem paths.

**UI**: Dashboard header has "↑ Export Config" button → `ExportConfigModal`. Import modal has "From Workspace" / "From File" tabs.
