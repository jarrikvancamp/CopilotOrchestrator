---
name: qrspi-research
description: QRSPI stage R — answer the stage-q questions by reading the current codebase. Produces a factual technical map, not a plan or recommendation. The original feature ticket is HIDDEN during this stage.
---

# QRSPI · Stage R · Research

**Goal:** Build an objective factual record of what the code currently does, with no opinions about how to change it.

## Model Selection

**Default model:** `claude-haiku-4.5` (matches the built-in `explore` sub-agent's default).

This stage is high-volume read-only exploration: grep / glob / view across many files, then short factual summaries. There is no design judgement involved — that's deliberately deferred to stage D. Premium models burn tokens on reasoning that produces no extra value here.

Escalate to `claude-sonnet-4.5` only if the codebase is unusually large/tangled (>200k LOC) and Haiku is missing cross-file connections.

## Critical rule: hide the ticket

Do **not** re-read `00-ticket.md` during this stage. Work only from `01-questions.md`. This prevents premature framing — the agent gathers facts without being pulled toward a particular solution.

If the user references the ticket, redirect: "I'm in stage R; I'll answer that during Design (stage D)."

## Process

1. For each question in `01-questions.md`, find the answer by reading code. Use grep/glob/view; prefer code-intelligence tools when available.
2. Record each answer with:
   - The question (verbatim).
   - File paths + line ranges that establish the answer.
   - A short factual summary (≤5 lines).
   - **No recommendations.** No "we should", "it would be better if", "this is messy".
3. If a question turns out to be unanswerable or wrong, note that. Do not silently drop it.
4. Add a final section **"Incidental findings"** for facts you stumbled on that weren't asked about but are load-bearing (implicit contracts, surprising dependencies, dead code paths).
5. Write everything to `02-research.md` and stop.

## Format

```markdown
## Q1: <question verbatim>
**Files:** `src/foo.ts:42-78`, `src/bar.ts:10-25`
**Answer:** <factual summary>
```

## Exit criteria

- Every question from stage q has an answer (or an explicit "unanswerable, because…").
- `02-research.md` contains zero recommendations or opinions.
- User has reviewed and confirmed the factual record.
- Then advance to `qrspi-design`.
