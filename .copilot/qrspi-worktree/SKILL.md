---
name: qrspi-worktree
description: QRSPI execution stage — organize the planned steps into a concrete task hierarchy (todos + dependencies) mapped to git branches / worktrees, so each vertical slice can be implemented, tested, and reviewed independently.
---

# QRSPI · Work Tree

**Goal:** Turn `05-plan.md` into an executable task tree that an agent or human can work through without losing place.

## Model Selection

**Default model:** `gpt-4.1` (or `claude-haiku-4.5`).

This is pure mechanical translation: plan steps → SQL inserts → branch names. No reasoning. Use the cheapest model that reliably emits well-formed SQL and shell commands.

## Process

1. For each step in `05-plan.md`, insert a row into the session `todos` table with a kebab-case id derived from the step number and intent (e.g. `slice1-draft-type`).
2. Record dependencies in `todo_deps`.
3. Map each vertical slice to a git branch:
   ```
   feature/<slug>-slice1-mock
   feature/<slug>-slice2-persistence
   feature/<slug>-slice3-polish
   ```
   Use `git worktree add` if working slices in parallel.
4. Write `06-worktree.md` summarizing branch ↔ slice ↔ todo-id mapping for humans.

## SQL snippet

```sql
INSERT INTO todos (id, title, description, status) VALUES
  ('slice1-draft-type', 'Add Draft type', 'src/types/draft.ts per plan 1.1', 'pending'),
  ('slice1-create-draft', 'In-memory createDraft', 'src/api/drafts.ts per plan 1.2', 'pending');

INSERT INTO todo_deps (todo_id, depends_on) VALUES
  ('slice1-create-draft', 'slice1-draft-type');
```

## Exit criteria

- All plan steps are todos with dependencies recorded.
- Branches exist (or worktrees set up if working in parallel).
- `06-worktree.md` committed.
- Then advance to `qrspi-implement`.
