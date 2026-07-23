---
name: qrspi-structure
description: QRSPI stage S — translate the approved design into signatures, new types, and a vertical-slice phase outline. Acts like a C header file for the change. This is where vertical slices (mock API → front-end → DB, with checkpoints) get enforced.
---

# QRSPI · Stage S · Structure Outline

**Goal:** Produce `04-structure.md` that defines *how* the design will be realized, at the signature level, organized into vertical slices.

## Model Selection

**Default model:** `claude-sonnet-4.6` (or `gpt-5.4`).

Structure work requires solid type-system reasoning and idiomatic API-shape design, but the big architectural questions were already settled in stage D. Sonnet handles signatures and slice decomposition reliably; Opus is overkill.

Escalate to Opus only if the design crosses multiple language boundaries or involves an unusually intricate type-level invariant.

## Inputs

- `03-design.md` (approved).
- `02-research.md` (for existing signatures to extend or wrap).

## Process

1. List every new or modified **type / interface / schema**. Show its shape (fields, methods) but not its implementation.
2. List every new or modified **function / endpoint / handler**. Show its signature, inputs, outputs, and error modes. No bodies.
3. List every new or modified **file**, with a one-line role description.
4. Define **vertical slices**. A slice is end-to-end testable. Typical ordering:
   - Slice 1: mock API returning canned data → minimal UI consuming it.
   - Slice 2: real persistence behind the mock API.
   - Slice 3: edge cases, error paths, polish.
   Each slice must have an explicit **checkpoint** — a concrete way to demo and verify it before moving on.
5. **Forbidden:** horizontal slices ("do all the DB work, then all the API work, then all the UI"). If your structure looks horizontal, redesign it.

## Format

```markdown
## Types
### `ConversationDraft` (new, `src/types/draft.ts`)
- `id: string`
- `messages: Message[]`
- `createdAt: Date`

## Functions
### `createDraft(input) -> Draft` (new, `src/api/drafts.ts`)
- Input: `{ title: string }`
- Output: `Draft`
- Errors: `ValidationError` if title empty.

## Files
- `src/api/drafts.ts` (new) — HTTP handlers for drafts.
- `src/db/drafts.sql` (new) — schema migration.

## Vertical slices
### Slice 1 — Mock end-to-end
- `createDraft` returns an in-memory object.
- UI "New Draft" button calls it and renders the result.
- **Checkpoint:** click button, see draft appear; no DB involved.

### Slice 2 — Persistence
- Replace in-memory store with `drafts.sql` table.
- **Checkpoint:** refresh page, draft persists.
```

## Exit criteria

- Every type/function/file from the design appears in the structure.
- Every slice has a checkpoint.
- No horizontal slicing.
- User has approved.
- Then advance to `qrspi-plan`.
