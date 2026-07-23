---
name: qrspi-pr
description: QRSPI stage PR — open the pull request, attach the QRSPI artifacts, and ensure a human reads and owns every line. No slop into production.
---

# QRSPI · Stage PR · Pull Request

**Goal:** A reviewable PR with full QRSPI provenance so reviewers can verify alignment without re-deriving it.

## Model Selection

**Default model:** `claude-haiku-4.5` (or `gpt-4.1`).

This stage assembles a templated PR description, runs lint/build/test commands, and emits a self-review checklist. Mechanical and templated — Haiku is sufficient.

Note: the *human code review* that follows this stage is non-negotiable and not subject to model selection. The model only prepares the PR.

## Process

1. Push the feature branch(es). If multiple slice branches exist, either:
   - Open one PR per slice (preferred, reviews stay small), or
   - Squash into a single PR for trivial changes.
2. PR description **must** include:
   - Link to `00-ticket.md` (or upstream ticket).
   - Links to `02-research.md`, `03-design.md`, `04-structure.md`, `05-plan.md`.
   - The list of slice checkpoints and how they were verified (commands, screenshots, recordings).
   - Explicit "Out of scope" section copied from `03-design.md`.
3. Run the full repo lint / build / test suite. Paste results into the PR.
4. Self-review the diff first. The agent must read every changed line and confirm:
   - No commented-out code.
   - No TODOs added without a tracking issue.
   - No unrelated changes.
   - Every public symbol matches the structure outline.
5. Request human review. The human **must** read and own the code — this is non-negotiable.

## PR template snippet

```markdown
## QRSPI artifacts
- Ticket: docs/qrspi/<slug>/00-ticket.md
- Research: docs/qrspi/<slug>/02-research.md
- Design: docs/qrspi/<slug>/03-design.md
- Structure: docs/qrspi/<slug>/04-structure.md
- Plan: docs/qrspi/<slug>/05-plan.md

## Slices & checkpoints
- [x] Slice 1 — Mock end-to-end — verified by `npm test drafts` + manual demo.
- [x] Slice 2 — Persistence — verified by `npm test drafts` + page-refresh demo.

## Out of scope
- Draft sharing across users (see ticket follow-up).

## Validation
- `npm run lint` ✅
- `npm run typecheck` ✅
- `npm test` ✅ 247/247
```

## Exit criteria

- PR merged after human approval.
- QRSPI folder `docs/qrspi/<slug>/` remains in the repo as living documentation.
