---
name: ralph-discover
description: Ralph loop stage 1 — three parallel sub-agents (codebase-locator, codebase-analyzer, codebase-pattern-finder) surface the exact build, test, lint, and CI commands for the current repo. Runs once per session; output is injected into every Review prompt verbatim.
---

# Ralph Loop · Stage 1 · Discover

**Goal:** Produce `01-discover.md` — a verified list of every build/test/lint/CI command the repo uses — so later reviewers can run gates rather than guess them.

## Model Selection

**Default model:** `claude-haiku-4.5` (or `gpt-4.1`).

This stage is pure file reading and command extraction. Three sub-agents grep config files and run `--version` / `--help` checks. No design reasoning involved. Cheap models handle this without error.

## Sub-agents to spawn (in parallel)

### codebase-locator
Find every file that configures the build, test, lint, or CI pipeline:
- `package.json`, `Makefile`, `Taskfile.yml`, `justfile`, `CMakeLists.txt`
- `.github/workflows/*.yml`, `.gitlab-ci.yml`, `Dockerfile`
- `pyproject.toml`, `Cargo.toml`, `.csproj`, `build.gradle`
Record: file path + the relevant script/command entries (no content, just commands).

### codebase-analyzer
For each command found by the locator:
- Verify the command is runnable (binary exists, lockfile present, etc.).
- Capture the exact invocation (including flags that suppress interactive prompts).
- Note which commands are fast (<5s) vs slow (>30s) — reviewers should prefer fast gates.

### codebase-pattern-finder
Find test-file naming conventions, coverage thresholds, and any pre-commit or husky hooks that run additional checks. Reviewers must satisfy these too.

## Output format (`01-discover.md`)

```markdown
## Build
- `npm run build` (fast, ~3s)

## Test
- `npm test` (slow, ~45s)
- `npm test -- --testPathPattern=<file>` (fast, per-file)

## Lint
- `npm run lint` (fast, ~4s)
- `npm run typecheck` (fast, ~6s)

## CI gates (from .github/workflows/ci.yml)
- build → lint → typecheck → test

## Hooks
- pre-commit: `npm run lint`

## Notes
- No coverage threshold enforced in CI.
```

## Exit criteria

- All three sub-agents have completed and their outputs are merged.
- `01-discover.md` is committed.
- Every command has been verified runnable (or flagged as unverifiable with reason).
- Advance to `ralph-rfc` (iteration 1) or return to orchestrator if this was a re-run.
