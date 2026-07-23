---
name: ralph-decompose
description: Ralph loop stage 3 — translate the current RFC into a task DAG (gerund subjects, imperative descriptions, explicit blockedBy deps), run a dependency-graph integrity check, then fan out ready tasks as parallel sub-agents. Worker failures retry up to 3 times before marking error.
---

# Ralph Loop · Stage 3 · Decompose

**Goal:** Translate `02-rfc-iter{n}.md` into a validated task DAG and execute it, producing a committed changeset for the Review stage.

## Model Selection

**Default model:** `claude-sonnet-4.6` (or `gpt-5.4`).

Decomposition requires solid reasoning about task dependency order, parallelism safety, and test coverage sequencing — but no novel design decisions (those are locked in the RFC). Sonnet handles this reliably. Haiku produces dangling dependencies and misorders test tasks.

## Phase 1 — Decompose

For each piece of work in the RFC's Detailed Design:

1. Create a task with:
   - **id:** kebab-case, unique (e.g. `add-draft-type`, `impl-create-draft`, `test-create-draft`).
   - **subject:** gerund phrase (e.g. "Adding Draft type").
   - **description:** imperative sentence stating exactly what to do and which file(s) to touch.
   - **blockedBy:** list of task IDs this cannot start until they are `completed`. Empty list = can start immediately.

2. Persist tasks via the session SQL todos table:
   ```sql
   INSERT INTO todos (id, title, description, status) VALUES
     ('add-draft-type', 'Adding Draft type', 'Create src/types/draft.ts with Draft interface per RFC §Detailed Design', 'pending');
   INSERT INTO todo_deps (todo_id, depends_on) VALUES
     ('impl-create-draft', 'add-draft-type');
   ```

### Decomposition rules (enforce in prompt)
- Tasks must be small enough for one sub-agent to complete in one session.
- Test tasks must list their implementing task in `blockedBy`.
- Foundation tasks (shared types, utils, schema migrations) must come before any task that imports them.
- No task may both implement and test the same thing.

## Phase 2 — Integrity Check

Before spawning any worker:

1. For every `depends_on` value in `todo_deps`, verify a matching `id` exists in `todos`. Drop dangling references and log them.
2. Detect cycles: if A blocks B and B blocks A, mark both `error` and surface to the orchestrator.
3. Confirm at least one task has no dependencies (otherwise nothing can start).

Do not proceed to Phase 3 if integrity check fails — report to the orchestrator.

## Phase 3 — Execute

1. Query ready tasks:
   ```sql
   SELECT t.* FROM todos t WHERE t.status = 'pending'
   AND NOT EXISTS (
     SELECT 1 FROM todo_deps td JOIN todos dep ON td.depends_on = dep.id
     WHERE td.todo_id = t.id AND dep.status != 'done'
   );
   ```
2. Fan out ready tasks as parallel sub-agents. Each sub-agent:
   - Sets its todo to `in_progress`.
   - Implements the task per the RFC.
   - Runs the relevant validation command from `01-discover.md`.
   - Sets its todo to `done` on success.
   - On failure: retries up to **3 times** with the error message in context. After 3 failures, marks `error` and continues (does not block the rest of the graph).
3. As each task completes, re-query for newly unblocked tasks and dispatch them immediately.
4. Loop until all tasks are `done` or `error`.

## Exit criteria

- All tasks `done` or `error` (with errors documented).
- Changeset committed to the feature branch.
- `03-dag-iter{n}.md` written: the full task list with final statuses.
- Advance to `ralph-review`.
