---
name: ralph-replan
description: Ralph loop stage 5 — group review findings by file_path, cluster related symptoms by underlying module or defect, root-cause the actual problem, and produce a findings brief that the next iteration's ralph-rfc will use to revise the design document. Never patches symptoms; always targets root causes.
---

# Ralph Loop · Stage 5 · Replan

**Goal:** Transform review findings into a structured brief that forces the next RFC revision to fix the root cause, not the surface symptom. Produces `05-replan-iter{n}.md`.

## Model Selection

**Default model:** `claude-sonnet-4.6` (or `gpt-5.4`).

Replan is analytical synthesis: group → cluster → root-cause → brief. It requires genuine reasoning (clustering across files, identifying the shared defect behind multiple surface symptoms) but the design decisions are deferred to the RFC stage. Sonnet handles this reliably at lower cost than Opus.

Escalate to Opus only if findings span a complex distributed system where cross-service root-causing requires deep reasoning.

## Inputs

- `04-review-a-iter{n}.md` and `04-review-b-iter{n}.md` (post P3-filter).

## Process

### Step 1 — Merge findings lists

Combine findings from both reviewers. Deduplicate by `(file_path, line_range, summary)` — if both reviewers flag the same issue, keep one copy tagged `[both]`. If only one flagged it, tag `[a]` or `[b]`.

### Step 2 — Group by file_path

```markdown
## src/api/drafts.ts
- [both P1] createDraft does not validate empty title before DB write
- [a P2] Error type does not match RFC §Error Modes spec
```

### Step 3 — Cluster by module / underlying defect

Look across groups: do multiple findings in different files share a common cause?

Examples:
- Five files all import `getUser()` without null-checking → root cause: `getUser()` nullable return type is undocumented.
- Three test files fail → root cause: test helper `makeRequest()` does not set the `Content-Type` header.

Form a **cluster** for each shared underlying defect. Unrelated findings stay as singleton clusters.

### Step 4 — Root-cause each cluster

For each cluster, write:
- **Defect:** one sentence naming the actual problem (not the symptom).
- **Evidence:** the finding references that support this root cause.
- **RFC section to revise:** which section of the current RFC produced this defect.
- **Suggested correction:** one sentence on the design fix (not the code fix).

### Step 5 — Write `05-replan-iter{n}.md`

```markdown
# Replan Brief — Iteration {n}

## Cluster 1: Nullable return type on getUser()
**Defect:** getUser() returns User|null but callers treat it as User throughout.
**Evidence:** [a P1] src/api/drafts.ts:42, [both P1] src/api/users.ts:88
**RFC section:** §Detailed Design — getUser() signature
**Suggested correction:** Declare return type as User|null in RFC and require all callers to handle null.

## Cluster 2: ...
```

## What this brief is NOT

- It is **not** a list of code changes. The next RFC revision decides the design fix.
- It is **not** a TODO list for the implementer. That comes from Decompose in the next iteration.
- It is **not** a patch note. Do not write "change line 42 to X".

## Exit criteria

- `05-replan-iter{n}.md` committed.
- Return to orchestrator → orchestrator increments `iteration_count` and calls `ralph-rfc` (revise) for the next iteration.
