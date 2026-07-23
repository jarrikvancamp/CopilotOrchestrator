---
name: ralph
description: Orchestrate the Atomic Ralph loop — an unattended while-true improvement loop with 5 stages per iteration (Discover, RFC, Decompose, Review, Replan) that terminates only when dual schema-enforced reviewers both confirm correctness, or max_loops is reached. Use for large refactors, multi-file changes, or any task you want to leave running overnight.
---

# Ralph Loop — Orchestrator

The Ralph loop is a `while true` outer loop that runs five stages per iteration and terminates on a strict dual-reviewer gate. Every step produces an inspectable artifact; you can reconstruct exactly what happened after an unattended run.

Source: <https://alexlavaee.me/blog/atomic-ralph-loop/>

## Model Selection

**Default model:** `claude-sonnet-4.6` (or `gpt-5.4`).

The orchestrator decides whether to continue the loop, enforces the termination conditions, manages the context budget between iterations, and coordinates stage sequencing. These are genuine control-flow judgements — not routing. Haiku misses subtle loop-escape conditions and produces incorrect termination logic. Opus is overkill for coordination work; premium spend belongs in RFC and Review.

## QRSPI Mode

When Ralph is invoked after a completed QRSPI alignment cycle, it operates in **QRSPI mode**. This changes two things:

### What's different in QRSPI mode

| Normal Ralph | QRSPI mode |
|---|---|
| Iteration 1 RFC: created from scratch from spec | Iteration 1 RFC: **seeded** from QRSPI artifacts |
| Reviewers check against RFC only | Reviewers check against RFC **and** `04-structure.md` |
| `00-spec.md` = user spec | `00-spec.md` = ticket; QRSPI artifacts linked |

### Artifact mapping (QRSPI → Ralph)

| QRSPI artifact | Ralph equivalent | Notes |
|---|---|---|
| `03-design.md` | RFC §Background + §Detailed Design | Already written by `qrspi-design` |
| `04-structure.md` | RFC §Detailed Design (signatures section) | Already written by `qrspi-structure` |
| `05-plan.md` | RFC §Test Plan + task hints for Decompose | Already written by `qrspi-plan` |
| `02-research.md` | Supplements `01-discover.md` (codebase facts) | Discovery still runs for build/test/CI commands |

### Iteration 1 flow in QRSPI mode

```
Discover (still runs — gets build/test/CI commands)
  ↓
ralph-rfc (QRSPI-seeded) — adapt artifacts into RFC format, do NOT rewrite from scratch
  ↓
ralph-decompose → ralph-review → [ralph-replan if needed] → loop
```

Discovery **still runs** even in QRSPI mode because `qrspi-research` captures codebase facts, not build/CI commands. Both are needed.

### How to invoke in QRSPI mode

```
ralph --qrspi-mode \
  --design    docs/qrspi/<slug>/03-design.md \
  --structure docs/qrspi/<slug>/04-structure.md \
  --plan      docs/qrspi/<slug>/05-plan.md \
  [--max-loops 10]
```

Artifacts are written to `docs/ralph/<slug>/` as usual, with symlinks (or cross-references) to the originating QRSPI folder.

## When to use

Use the Ralph loop for:
- Multi-file refactors (>5 files, or crossing layer boundaries).
- Changes complex enough that a single-pass agent produces unreliable output.
- Any task you want to run unattended while you sleep.

Skip Ralph (just implement) for:
- One-file changes with a clear spec.
- Bug fixes with a known root cause.
- Anything already well-specified by a QRSPI Plan artifact.

## The five stages per iteration

| Stage | Skill | Model | Purpose |
|---|---|---|---|
| 1 Discover  | `ralph-discover`  | haiku-4.5 | 3 parallel sub-agents surface build/test/lint/CI commands. |
| 2 RFC       | `ralph-rfc`       | opus-4.7  | Create (iter 1) or revise (iter N) the design document. |
| 3 Decompose | `ralph-decompose` | sonnet-4.6 | RFC → task DAG → parallel worker execution. |
| 4 Review    | `ralph-review`    | opus-4.7  | Dual schema-enforced reviewers. Conservative merge. |
| 5 Replan    | `ralph-replan`    | sonnet-4.6 | Cluster findings, root-cause, produce revised RFC. |

Stage 5 only runs if the review fails. On success the loop terminates.

## Termination conditions

```
LOOP terminates when:
  (reviewer_a.overall_correctness == "patch is correct"
   AND reviewer_b.overall_correctness == "patch is correct")
OR
  iteration_count >= max_loops   # default: 10
```

There is no third branch. "Looks fine" is not a termination condition.

## Orchestration rules

1. **Run Discover once per session**, not once per iteration. Re-run only if the repo's build/CI setup changes.
2. **Iteration 1:** run stages 1 → 2 (create) → 3 → 4. If review passes, done. If not, run stage 5 then loop.
3. **Iteration N:** run stages 2 (revise) → 3 → 4. If review passes, done. If not, run stage 5 then loop.
4. **Context budget.** Keep context under 40% per iteration. At the start of each new iteration, start a fresh conversation and inject only:
   - The revised RFC artifact.
   - The infra-discovery output (static, from iteration 1).
   - The current `iteration_count` and `max_loops`.
   Do not carry raw chat history across iterations.
5. **On max_loops reached:** stop, report the last set of review findings, and surface to the human. Do not silently exit as if successful.
6. **Artifacts** live in `docs/ralph/<run-slug>/`:
   ```
   docs/ralph/<run-slug>/
     00-spec.md           # original spec (unchanged)
     01-discover.md       # infra discovery output
     02-rfc-iter{n}.md    # RFC per iteration
     03-dag-iter{n}.md    # task DAG per iteration
     04-review-a-iter{n}.md
     04-review-b-iter{n}.md
     05-replan-iter{n}.md # findings brief + next-RFC notes
   ```

## How to invoke

```
ralph <spec or path/to/spec.md> [--max-loops 10]
```

The agent reads the spec, runs Discover, then enters the loop. Attach to the session to watch; all artifacts are written at each stage so the run is inspectable mid-loop.
