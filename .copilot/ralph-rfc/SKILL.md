---
name: ralph-rfc
description: Ralph loop stage 2 — create the RFC on iteration 1, or revise it on iteration N using clustered review findings from ralph-replan. The RFC is the persistent design document that survives session resets and constrains all downstream decomposition and implementation.
---

# Ralph Loop · Stage 2 · RFC

**Goal:** Produce (or revise) `02-rfc-iter{n}.md` — the design document that the Decompose stage will translate into a task DAG.

## Model Selection

**Default model:** `claude-opus-4.7` (or `gpt-5.5`).

The RFC is the only artifact that **survives iteration boundaries**. Every subsequent decomposition and implementation decision is constrained by it. A flawed RFC means the loop faithfully executes the wrong design for potentially 10 iterations — premium reasoning here is cheap compared to that cost.

Never downshift this stage. If budget is a hard constraint, reduce `max_loops` instead.

## Iteration 1 — Create (standard mode)

### Inputs
- `00-spec.md` (the original user spec).
- `01-discover.md` (infra discovery).

### Sections to produce

#### Background
One paragraph: what exists today and why it needs to change. Cite specific files from discovery.

#### Detailed Design
The core design. Include:
- New/changed types and their shapes.
- New/changed functions: signatures, inputs, outputs, error modes.
- Data flow: how state moves from entry point to storage and back.
- Explicit non-goals (will not do in this change).

#### Alternatives Considered
At least two alternatives, each with a one-line rejection reason grounded in the discovery findings.

#### Test Plan
For each behavioral change: the exact test command from `01-discover.md`, the test file, and the assertion. No vague "add tests" — name the file and the scenario.

#### Open Questions
Anything that requires a human decision before decomposition can begin. Leave blank if none.

## Iteration 1 — Create (QRSPI-seeded mode)

When invoked with `--qrspi-mode`, the RFC for iteration 1 is **adapted from QRSPI artifacts**, not written from scratch. QRSPI's Design Discussion stage already performed the "brain surgery" alignment conversation with the human — do not repeat it.

### Inputs
- `03-design.md` (QRSPI design — source for Background + Detailed Design).
- `04-structure.md` (QRSPI structure — source for signatures).
- `05-plan.md` (QRSPI plan — source for Test Plan).
- `01-discover.md` (infra discovery — build/test commands, CI gates).

### What to do

1. Map each QRSPI section to the corresponding RFC section:
   - `03-design.md` §Current state → RFC §Background.
   - `03-design.md` §Desired end state + §Design decisions → RFC §Detailed Design (prose).
   - `04-structure.md` Types + Functions + Files → RFC §Detailed Design (signatures).
   - `05-plan.md` validation commands + test files → RFC §Test Plan.
   - `03-design.md` §Alternatives Considered → RFC §Alternatives Considered.
   - `03-design.md` §Out of scope → RFC §Out of scope (preserve verbatim).

2. Do **not** invent new design decisions. If something is missing from the QRSPI artifacts, add an Open Question and flag it to the orchestrator before proceeding.

3. Produce `02-rfc-iter1.md` with a header noting it was seeded from QRSPI:
   ```markdown
   > **QRSPI-seeded RFC.** This RFC was adapted from QRSPI alignment artifacts.
   > Design decisions were established in `03-design.md` and are not re-litigated here.
   > Source: docs/qrspi/<slug>/
   ```

### Key difference from standard mode

Standard mode creates the RFC from a raw spec — design judgements happen here.
QRSPI-seeded mode *transcribes* decisions already made — this step is synthesis, not design.
Model cost savings are real: Opus is still the right model, but the task is shorter.

## Iteration N — Revise

### Inputs
- `05-replan-iter{n-1}.md` (findings brief from `ralph-replan`).
- The previous RFC (`02-rfc-iter{n-1}.md`).
- `01-discover.md`.

### Revision rules
1. Read the findings brief. For each cluster:
   - Identify which RFC section produced the bad design.
   - Rewrite that section. Do not add a patch note — rewrite the canonical section.
2. Do not change sections unrelated to the findings.
3. Increment the RFC iteration number in the filename.
4. Add a `## Revision Log` section at the bottom listing what changed and why (one line per cluster addressed).

### Anti-patterns to reject
- Adding a "Patch:" bullet under an existing design decision (patch notes, not design).
- Rewriting the entire RFC when only one section was wrong.
- Copying reviewer findings verbatim as TODO items.

## Exit criteria

- RFC file exists and committed for this iteration.
- All "Open Questions" resolved (or explicitly deferred with a human decision).
- Advance to `ralph-decompose`.
