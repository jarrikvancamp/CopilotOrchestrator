---
name: ralph-review
description: Ralph loop stage 4 — spawn two independent reviewers in parallel, each producing schema-enforced structured output. Conservative merge rule: either reviewer flagging "patch is incorrect" (or producing schema-invalid output) fails the iteration. P3 nits are filtered before the merge. This is the loop's termination gate.
---

# Ralph Loop · Stage 4 · Review

**Goal:** Determine — with schema-enforced certainty — whether the current changeset is correct. Produce `04-review-a-iter{n}.md` and `04-review-b-iter{n}.md`.

## Model Selection

**Default model:** `claude-opus-4.7` (or `gpt-5.5`).

Review is the **termination gate**. A false positive (`"patch is correct"` when it isn't) exits the loop and ships bugs. This is the second and only other stage that warrants premium spend — a cheap reviewer is structurally unable to find the subtle cross-file invariant violations that make multi-file changes hard.

Both reviewers use the same premium model. Do not mix tiers between reviewer A and reviewer B; asymmetric capability produces asymmetric findings and undermines the conservative merge guarantee.

## QRSPI mode: additional validation

When operating in QRSPI mode, each reviewer must perform one extra check beyond the RFC:

**Validate against the QRSPI Structure Outline (`04-structure.md`):**
- Every type/interface listed in `04-structure.md` must exist in the changeset with the specified shape.
- Every function/endpoint listed must exist with the specified signature, inputs, outputs, and error modes.
- Every new file listed must exist.
- Any deviation (missing item, wrong signature, extra public symbol not in the outline) is a P1 finding:
  ```
  file_path: src/api/drafts.ts
  priority: P1
  summary: createDraft signature deviates from structure outline
  detail: Structure outline specifies output as Draft; implementation returns Draft|null without RFC justification.
  ```

This check is in addition to the normal RFC validation. The structure outline is the human-approved contract from QRSPI's alignment phase — deviating from it without an RFC amendment is always a defect.

## Input preparation (before reviewers spawn)

1. Shell out and capture the full diff relative to the parent branch:
   ```
   git diff main...HEAD
   git diff --name-status main...HEAD
   git status --short
   ```
   This string is injected into **both** reviewer prompts verbatim. Reviewers do not discover the changeset — they read the same input.
2. Include `01-discover.md` in both prompts.
3. Include the current RFC (`02-rfc-iter{n}.md`) in both prompts.

## Reviewer prompt structure

Each reviewer must:
1. Run every **fast** gate from `01-discover.md` (lint, typecheck). Quote the command and exit status.
2. For each changed file in the diff:
   - Read the file in full.
   - Check it against the RFC's Detailed Design and Test Plan.
   - Surface any defect as a finding.
3. Check for cross-file invariant violations (things that look correct per-file but break at integration).
4. Produce structured output conforming to the schema below.

Append to every reviewer prompt:
> Caveman style: no articles, no pleasantries, technical terms exact, code blocks unchanged, schema literals unchanged.

## Output schema

```typescript
type Priority = "P0" | "P1" | "P2" | "P3";

type ReviewFinding = {
  file_path: string;
  line_range?: string;        // e.g. "42-78"
  priority: Priority;
  summary: string;            // one line, imperative
  detail: string;             // root cause, not surface symptom
  suggested_fix?: string;
};

type ReviewResult = {
  findings: ReviewFinding[];
  overall_correctness: "patch is correct" | "patch is incorrect";
  overall_explanation: string;
  overall_confidence_score?: number;  // 0.0 – 1.0
};
```

The agent MUST produce this exact structure. Any deviation is treated as `"patch is incorrect"`.

## Conservative merge rule

```
merged_verdict =
  IF reviewer_a output is schema-invalid          → "patch is incorrect"
  IF reviewer_b output is schema-invalid          → "patch is incorrect"
  IF reviewer_a.overall_correctness == "incorrect" → "patch is incorrect"
  IF reviewer_b.overall_correctness == "incorrect" → "patch is incorrect"
  ELSE                                             → "patch is correct"
```

**P3 filter (apply before merge):** drop all findings with `priority == "P3"` from both reviewers. If the only remaining findings across both are P3, treat the verdict as `"patch is correct"` and exit the loop. Do not iterate on nits.

## Exit criteria

- Both reviewer artifacts committed.
- Merged verdict computed and passed to the orchestrator.
- If `"patch is correct"` → orchestrator terminates the loop ✅
- If `"patch is incorrect"` → advance to `ralph-replan`.
