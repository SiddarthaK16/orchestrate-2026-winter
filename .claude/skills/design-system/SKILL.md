---
name: design-system
description: Design and compare architectures for the approved hackathon requirements.
disable-model-invocation: true
---

# Architecture Design Workflow

Read AGENTS.md, CLAUDE.md and docs/PROBLEM.md.

Delegate architectural analysis to the architect.
Use the researcher for technical verification.

## Steps

1. Identify the core system responsibilities.
2. Propose at least two feasible approaches.
3. Compare accuracy, complexity, latency and cost.
4. Identify deterministic and LLM-based components.
5. Define interfaces and data contracts.
6. Design agent state and execution flow.
7. Define tools and structured output schemas.
8. Identify failure scenarios and recovery strategies.
9. Define security boundaries.
10. Design the testing and evaluation strategy.
11. Recommend the simplest competitive architecture.
12. Divide implementation into logical milestones.

## Deliverables

Update docs/ARCHITECTURE.md with:

- Architecture overview
- Mermaid architecture diagram
- Component responsibilities
- Data flow
- Technology stack
- Execution lifecycle
- Error handling strategy
- Testing strategy

Update docs/DECISIONS.md with architectural
alternatives, trade-offs and recommendations.

Recommend feature branches and implementation order.

Do not implement until the human approves.
Do not perform Git mutations.
