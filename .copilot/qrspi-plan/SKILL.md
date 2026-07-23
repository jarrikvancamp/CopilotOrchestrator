---
name: qrspi-plan
description: QRSPI stage P — produce the tactical implementation document. Because alignment was already done in Design and Structure, this plan is constrained and only needs a spot-check, not a deep review.
---

# QRSPI · Stage P · Plan

**Goal:** A concrete, step-by-step `05-plan.md` that an implementer (human or agent) can follow without making further design decisions.

## Model Selection

**Default model:** `claude-sonnet-4.5` (or `gpt-5.4-mini`).

This stage is *decomposition*, not design. The hard thinking is already in `04-structure.md`; the planner just enumerates steps, files, tests, and validation commands. A mid-tier model handles this comfortably.

Do **not** use Opus — if the planner is making real decisions, that's a sign stage D or S was incomplete; go back, don't paper over with a smarter model.

## Inputs

- `03-design.md`, `04-structure.md` (both approved).

## Process

1. For each vertical slice in the structure outline, enumerate the steps to build it. Each step must be:
   - Small enough to complete in one focused work session.
   - Independently verifiable (test, demo, or `cargo check`-style validation).
   - Tied to specific files/signatures from `04-structure.md`.
2. For each step, list:
   - **Files touched**
   - **Tests to add/update**
   - **Validation command** (e.g., `npm test -- drafts`, `cargo test drafts::`, manual demo steps).
3. Mark dependencies between steps explicitly (`depends on: 2.1`).
4. Do **not** re-litigate design decisions. If you find yourself wanting to, stop and go back to stage D.

## Format

```markdown
## Slice 1 — Mock end-to-end
### 1.1 Add `Draft` type
- Files: `src/types/draft.ts` (new)
- Tests: type-check only.
- Validate: `npm run typecheck`

### 1.2 Implement in-memory `createDraft`
- Files: `src/api/drafts.ts` (new)
- Tests: `src/api/__tests__/drafts.test.ts` — happy path + empty-title error.
- Validate: `npm test drafts`
- Depends on: 1.1
```

## Spot-check, not deep review

The human reviews only:
- Are all structure items covered?
- Are validation commands real and runnable?
- Any step that secretly hides a design decision?

If yes to the last → back to stage D.

## Exit criteria

- `05-plan.md` covers every slice and every item in the structure outline.
- User has spot-checked and approved.
- Then advance to `qrspi-worktree`.
