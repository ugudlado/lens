# tasks.md format reference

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
