---
name: prepare-submission
description: Perform final verification, documentation checks, transcript preparation and technical interview preparation.
disable-model-invocation: true
---

# Submission Preparation Workflow

Read AGENTS.md, CLAUDE.md and official event rules.

Use the evaluator and reviewer where appropriate.

## Verification

1. Check all official requirements.
2. Run relevant automated tests.
3. Verify end-to-end execution.
4. Verify required input and output formats.
5. Check dependency reproducibility.
6. Check configuration and environment variables.
7. Inspect for exposed credentials.
8. Check submission file structure.
9. Check execution instructions.
10. Identify remaining critical blockers.

## Documentation

Verify and update:

- README.md
- docs/ARCHITECTURE.md
- docs/DECISIONS.md
- docs/EVALUATION.md
- docs/INTERVIEW.md
- docs/PROGRESS.md

Document only verified capabilities.
Clearly describe known limitations.

## AI Transcript

Identify authentic conversation logs required
by the hackathon rules.

Explain how the human can export and submit them.

Never fabricate, rewrite or manipulate authentic
AI conversation history.

## Interview Preparation

Prepare questions covering:

- Architecture
- Agent execution flow
- Model selection
- Tool calling
- Algorithms
- State management
- Error handling
- Security
- Evaluation methodology
- Performance and cost
- Alternative approaches
- Known limitations

Answers must reflect actual implementation.

## Final Report

- Submission readiness
- Verified results
- Outstanding blockers
- Required manual Git operations
- Required manual submission steps
- Technical interview preparation priorities

Do not perform Git mutations.
Do not submit automatically.
