---
name: implement-feature
description: Implement a specific approved feature with tests, documentation and manual Git handoff.
disable-model-invocation: true
---

# Feature Implementation Workflow

Requested feature: $ARGUMENTS

Read AGENTS.md, CLAUDE.md and relevant documentation.

## Pre-implementation

1. Inspect the current branch and working tree.
2. Understand the requested feature.
3. Identify relevant requirements.
4. Inspect existing implementation.
5. Define expected file changes.
6. Confirm the appropriate feature branch exists.

If a branch change is required, stop and instruct
the human developer to perform it.

## Implementation

Delegate focused implementation to the developer.

- Implement incrementally.
- Follow approved architecture.
- Use structured data validation.
- Handle relevant failure scenarios.
- Avoid unrelated changes.
- Write appropriate tests.

## Verification

- Execute relevant tests.
- Run linting and formatting where configured.
- Inspect failures and fix regressions.
- Delegate independent evaluation or review
  when the complexity warrants it.

## Deliverables

Update docs/PROGRESS.md and docs/INTERVIEW.md
where relevant.

Report:

- Feature implemented
- Technical explanation
- Files changed
- Tests actually executed
- Results and limitations
- Suggested files to stage
- Suggested conventional commit message
- Recommended next action

Do not stage, commit, push, merge or change branches.
The human exclusively manages Git.
