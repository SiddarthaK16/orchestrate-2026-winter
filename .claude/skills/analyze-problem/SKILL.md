---
name: analyze-problem
description: Analyze the official hackathon problem, requirements, constraints, and evaluation criteria.
disable-model-invocation: true
---

# Problem Analysis Workflow

Read AGENTS.md and CLAUDE.md.

Use the architect and researcher subagents where useful.

## Steps

1. Read the complete official problem statement.
2. Extract mandatory and optional requirements.
3. Identify expected inputs and outputs.
4. Identify evaluation metrics and scoring weights.
5. Identify allowed tools, APIs, models and resources.
6. Identify submission requirements and restrictions.
7. List ambiguities, assumptions and edge cases.
8. Identify high-impact opportunities.
9. Define measurable success criteria.
10. Recommend a minimum viable baseline.

## Deliverables

Create or update docs/PROBLEM.md with:

- Problem summary
- Functional requirements
- Non-functional requirements
- Input/output specifications
- Evaluation criteria
- Constraints
- Risks and assumptions
- Acceptance criteria

Distinguish official requirements from assumptions.

Do not implement the solution yet.
Do not install dependencies.
Do not perform Git mutations.

Present findings for human approval.
