---
name: qrspi-design
description: QRSPI stage D — the highest-leverage stage. Brain-dump current state, desired end state, and design decisions into a ~200-line markdown artifact. The human performs "brain surgery" here, redirecting the agent away from legacy patterns before any code is planned.
---

# QRSPI · Stage D · Design Discussion

**Goal:** Produce a `03-design.md` (~200 lines) that the human can correct before any structure or plan exists. This is where architectural mistakes are cheapest to fix.

## Model Selection

**Default model:** `claude-opus-4.7` (or `gpt-5.5`).

This is the **only stage that genuinely warrants premium spend**. A bad design decision costs you the entire downstream cycle — structure, plan, and implementation will all faithfully execute the wrong idea. Premium reasoning here is roughly 50–200× cheaper than discovering the mistake at PR review.

Do not downshift this stage to save cost. If budget is a hard constraint, shorten Implement first.

## Inputs

- `00-ticket.md` (now un-hidden — re-read it).
- `02-research.md` (factual map from stage R).

## Process

1. Re-read the ticket and the research artifact.
2. Draft `03-design.md` with exactly these sections:

   ### Current state
   How the relevant slice of the system works today, in prose. 1–2 paragraphs. Cite research findings.

   ### Desired end state
   How it should work after this change. Describe **behavior**, not implementation. Include observable effects: API responses, UI states, DB rows, side effects.

   ### Design decisions
   Numbered list. For each decision:
   - **What:** the decision in one sentence.
   - **Why:** the reason, grounded in research facts or product requirements.
   - **Alternatives considered:** at least one, with why it was rejected.
   - **Pattern:** which existing pattern in the codebase this follows (cite file paths). If introducing a new pattern, say so explicitly and justify.

   ### Out of scope
   Explicit non-goals. Things the human might assume are included but aren't.

   ### Open questions
   Anything that needs the human to decide before structure can be written.

3. Stop. Present the artifact and **wait for the user's review**.

## Brain surgery checklist (for the human, but agent should flag proactively)

- Does any decision pick a legacy pattern the team has moved away from?
- Does any "new pattern" duplicate one that already exists?
- Are there implicit contracts from `02-research.md` that the design violates?
- Is any decision actually a structure detail in disguise? (Move it to stage S.)

## Exit criteria

- `03-design.md` exists.
- All "Open questions" are resolved by the user.
- User has explicitly approved the design.
- Then advance to `qrspi-structure`.
