---
name: qrspi-questions
description: QRSPI stage q — turn a vague feature ticket into a concrete list of technical questions whose answers force the agent to touch every relevant part of the codebase. Use as the first stage of any QRSPI workflow.
---

# QRSPI · Stage q · Questions

**Goal:** Identify what you don't know, in a form specific enough that answering each question requires reading real code.

## Model Selection

**Default model:** `claude-sonnet-4.5` (or `gpt-5.4`).

Why mid-tier and not premium: the agent needs to reason about *what aspects of the codebase matter* for the ticket, which is genuine analysis — Haiku tends to produce shallow or duplicative questions. But it does not need premium reasoning; Opus/GPT-5.5 give marginal gains for ~5× the cost. Sonnet hits the sweet spot.

Why not Haiku: bad questions here corrupt every downstream stage, so this is not a place to undershoot.

## Inputs

- The user's feature ticket / request (paste verbatim into `00-ticket.md`).

## Process

1. Create `docs/qrspi/<feature-slug>/` if it does not exist. Save the ticket to `00-ticket.md`.
2. Read the ticket once. Do **not** start exploring the codebase yet.
3. Draft 8–20 questions. Each question must:
   - Name a concrete area of the codebase (file, module, table, endpoint, type).
   - Have an objectively verifiable answer (no "should we…?" — those belong in Design).
   - Force you to touch a different part of the system than the other questions.
4. Group questions under headings: **Data**, **Control flow**, **External contracts**, **Existing patterns**, **Constraints**.
5. Write to `01-questions.md` and stop. Do not answer them — that's stage R.

## Good vs. bad questions

✅ "Which module owns the persistence of `Conversation` rows, and what's the write path from HTTP request to DB commit?"
✅ "What auth middleware runs before `/api/chat`, and what claims does it put on the request context?"
❌ "Should we use Postgres or SQLite?" (design decision, not a question of fact)
❌ "How does the codebase work?" (not specific)

## Exit criteria

- `01-questions.md` exists, committed, and the user has confirmed the question list is complete.
- Then advance to `qrspi-research`.
