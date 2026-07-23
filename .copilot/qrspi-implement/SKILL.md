---
name: qrspi-implement
description: QRSPI stage I — write the code, one vertical slice at a time, hitting the checkpoint after each slice before starting the next. Fast because alignment is already done.
---

# QRSPI · Stage I · Implement

**Goal:** Translate the plan into code, slice by slice, with a working checkpoint after each slice.

## Model Selection

**Default model:** `gpt-5.3-codex` (or `claude-sonnet-4.6`).

Code generation is where a code-tuned model earns its keep — `gpt-5.3-codex` is purpose-built for this and avoids the verbose narration cost of a general-purpose premium model. Sonnet-4.6 is a strong fallback if you prefer the Claude family.

Avoid Opus here: alignment is already locked, so reasoning overhead translates to extra tokens for very little code-quality lift. If a single todo really does need premium reasoning, that's a signal the plan was incomplete — go back to stage P, don't escalate the model.

## Delegate to Ralph for large changes

Before writing any code, check `05-plan.md` against the routing rule in `qrspi`:

```
IF (files_touched ≤ 3) AND (vertical_slices == 1) AND (no cross-layer boundary):
    proceed with this skill (qrspi-implement)
ELSE:
    stop — invoke ralph in QRSPI mode instead
```

If handing off to Ralph:
1. Do **not** start implementing.
2. Pass the three QRSPI artifacts to Ralph explicitly (see `qrspi` for the exact invocation).
3. Ralph will seed its RFC from those artifacts, run infra discovery, then enter the dual-reviewer loop.
4. When Ralph completes successfully, return here and proceed to `qrspi-pr`.

The `qrspi-pr` step is always done by QRSPI regardless of which execution path was taken — it attaches all QRSPI alignment artifacts to the PR alongside Ralph's iteration artifacts.

## Process

1. Pick the next `pending` todo whose dependencies are all `done`. Set it to `in_progress`.
2. Implement only that todo. Do not pull in unrelated changes.
3. Run the validation command from `05-plan.md` for that step.
4. Mark the todo `done`. Commit with a message that references the plan step:
   ```
   slice1.2: in-memory createDraft

   Per docs/qrspi/<slug>/05-plan.md step 1.2.
   ```
5. After the **last todo in a slice**, run the slice's checkpoint from `04-structure.md`. Do not start the next slice until the checkpoint passes.
6. If you discover the plan is wrong:
   - **Stop.** Do not patch it inline.
   - Note what's wrong in the todo description, mark it `blocked`.
   - Return to stage D or S as appropriate. Re-run downstream stages.

## Hard rules

- **No scope creep.** If you spot an unrelated bug, file a todo for later; don't fix it now.
- **No skipping checkpoints.** A slice that "looks done" but wasn't demoed has not, in fact, shipped.
- **No silent design changes.** If implementation forces a design change, surface it.
- **Read the code you produce.** Every diff before commit.

## Exit criteria

- All todos `done`.
- Every slice checkpoint passed.
- Then advance to `qrspi-pr`.
