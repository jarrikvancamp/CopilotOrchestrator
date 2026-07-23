---
name: qrspi
description: Orchestrate the QRSPI (CRISPY) coding-agent workflow — Questions, Research, Design, Structure, Plan, Work Tree, Implement, PR. Use when starting any non-trivial feature, refactor, or change that would otherwise tempt you to jump straight to code. Keeps instruction budget low by delegating each stage to a dedicated skill.
---

# QRSPI Workflow Orchestrator

QRSPI replaces the older Research-Plan-Implement (RPI) workflow with eight smaller stages: five for alignment, three for execution. The point is to front-load alignment so the implementation phase is short, predictable, and free of architectural surprises.

Source: <https://alexlavaee.me/blog/from-rpi-to-qrspi/>

## Model Selection

**Default model:** `claude-sonnet-4.6` (or `gpt-5.4`).

The orchestrator is not a dumb router. It has to:
- Decide whether a request even warrants QRSPI, or is small enough to handle directly.
- Detect when a stage's output is weak and a loop-back is needed (e.g., design surfaced during plan → go back to D).
- Notice context-window pressure and trigger a fresh-conversation handoff with the right artifacts carried forward.
- Arbitrate when sub-skills disagree or when the human's feedback straddles two stages.

Those are genuine judgement calls. A cheap model misroutes or mis-classifies and the cost compounds across the whole workflow. Standard tier is the floor.

Do not downshift to Haiku. Escalate to Opus only for unusually complex multi-feature programs being coordinated in parallel.

## When to use

Use QRSPI for any change that:
- Touches more than one module, or crosses a layer boundary (API ↔ DB ↔ UI).
- Involves a feature ticket, design discussion, or "make it work like X".
- Has any risk of architectural debt (legacy patterns, implicit contracts).

Skip QRSPI (just do the work) for:
- Typo / comment / formatting fixes.
- One-line bug fixes with an obvious root cause.
- Mechanical renames handled by an LSP.

## The eight stages

| Stage | Skill | Default model | Purpose |
|---|---|---|---|
| —  Orchestrator       | `qrspi`            | sonnet-4.6     | Routing, loop-back detection, context-budget management. |
| q  Questions          | `qrspi-questions`  | sonnet-4.5     | Turn the vague ticket into concrete technical questions. |
| R  Research           | `qrspi-research`   | haiku-4.5      | Gather objective facts. Ticket is **hidden**. |
| D  Design Discussion  | `qrspi-design`     | opus-4.7       | Brain-dump current/desired/decisions. "Brain surgery" stage. |
| S  Structure Outline  | `qrspi-structure`  | sonnet-4.6     | Signatures, types, vertical-slice phases. |
| P  Plan               | `qrspi-plan`       | sonnet-4.5     | Tactical implementation doc. Spot-check only. |
| —  Work Tree          | `qrspi-worktree`   | gpt-4.1        | Mechanical: todos, branches. |
| I  Implement          | `qrspi-implement`  | gpt-5.3-codex  | **Simple changes only.** Write the code, slice by slice. |
| I  Implement (large)  | `ralph` (QRSPI mode) | sonnet-4.6   | **Complex changes.** Ralph loop seeded from QRSPI artifacts. |
| PR Pull Request       | `qrspi-pr`         | haiku-4.5      | Assemble PR, attach artifacts. |

The premium spend is concentrated where it pays back most: **Design** (architectural decisions are the most expensive mistakes) and **Review** (dual-reviewer loop termination gate). Everything else is cheap.

## Execution routing (after Plan is approved)

The orchestrator chooses the execution path based on the approved `05-plan.md`:

```
IF (files_touched ≤ 3) AND (vertical_slices == 1) AND (no cross-layer boundary):
    → qrspi-implement   # fast, single-pass, code-tuned model
ELSE:
    → ralph (QRSPI mode)  # dual-reviewer loop, seeded from QRSPI artifacts
```

**Signals that mean "use Ralph":**
- `04-structure.md` lists more than 3 files.
- More than one vertical slice in `04-structure.md`.
- Change crosses a layer boundary (e.g. API + DB + UI, or adds a new service).
- Any plan step is marked as high-risk or has an unanswered open question.

When routing to Ralph, pass the QRSPI artifact paths to it explicitly:
```
ralph --qrspi-mode \
  --design   docs/qrspi/<slug>/03-design.md \
  --structure docs/qrspi/<slug>/04-structure.md \
  --plan     docs/qrspi/<slug>/05-plan.md \
  [--max-loops 10]
```

## Orchestration rules

1. **Run stages in order — including the execution routing decision.**Do not skip alignment stages to "save time" — that's exactly the failure mode QRSPI was built to prevent.
2. **One stage, one skill, one model.** Invoke each stage's skill in isolation so the instruction budget for each stays small (<~150 instructions) and the cheapest viable model is used.
3. **Human checkpoint after each alignment stage (q, R, D, S, P).** Wait for the user to review before advancing.
4. **Context window discipline.** Keep utilization under 40%. Start a fresh conversation at 60%. Carry forward only the artifacts (q.md, research.md, design.md, structure.md, plan.md), not the chat history.
5. **Vertical slices, not horizontal layers.** During Structure and Implement, build mock-API → front-end → DB end-to-end before moving to the next slice.
6. **No magic words.** The user should not need to know secret phrases. Each stage's skill specifies the correct default behavior.

## Artifacts

All artifacts live in `docs/qrspi/<feature-slug>/`:

```
docs/qrspi/<feature-slug>/
  00-ticket.md       # Original ticket (hidden during Research)
  01-questions.md
  02-research.md
  03-design.md
  04-structure.md
  05-plan.md
  06-worktree.md
```

Create the folder at the start of stage `q`. Commit each artifact as the stage completes.

## How to invoke

When the user asks for a feature, do not start coding. Reply with:
> "Starting QRSPI stage q (Questions) for `<feature>`. I'll work through Questions → Research → Design → Structure → Plan with you, then implement."

Then invoke the `qrspi-questions` skill.
