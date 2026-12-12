---
name: evaluate-agent
description: Evaluate agent correctness, reliability, performance and failure cases against permitted benchmarks.
disable-model-invocation: true
---

# Agent Evaluation Workflow

Evaluation scope: $ARGUMENTS

Read AGENTS.md, CLAUDE.md and docs/PROBLEM.md.

Delegate evaluation to the evaluator subagent.

## Steps

1. Identify official scoring metrics.
2. Inspect existing evaluation infrastructure.
3. Establish or retrieve the verified baseline.
4. Define representative evaluation cases.
5. Include difficult and malformed inputs.
6. Test relevant failure and recovery scenarios.
7. Execute permitted evaluation cases.
8. Record actual results.
9. Categorize failures.
10. Analyze root causes.
11. Recommend high-impact improvements.
12. Compare results with previous experiments.

## Metrics

Where applicable, record:

- Accuracy
- Task completion rate
- Output validity
- Failure rate
- Latency
- Token consumption
- API calls
- Estimated cost
- Consistency across repeated runs

## Deliverables

Update docs/EVALUATION.md with:

- Evaluation methodology
- Dataset or test case description
- Baseline results
- Current results
- Failed cases
- Root-cause analysis
- Recommended improvements
- Known limitations

Never fabricate metrics.
Never exploit hidden tests.
Never hardcode expected answers.
Never modify tests to conceal failures.

Do not modify production code without approval.
Do not perform Git mutations.
