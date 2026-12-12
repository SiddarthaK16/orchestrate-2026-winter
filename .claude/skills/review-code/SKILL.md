---
name: review-code
description: Independently inspect implementation quality, correctness, security and submission readiness.
disable-model-invocation: true
---

# Independent Code Review Workflow

Review scope: $ARGUMENTS

Read AGENTS.md and CLAUDE.md.

Inspect the relevant code and Git diff using
read-only commands.

Delegate independent review to the reviewer.

## Review Areas

- Functional correctness
- Requirement compliance
- Architecture consistency
- Error handling
- Edge cases
- Resource management
- Security vulnerabilities
- Prompt injection resistance
- Unsafe tool execution
- Credential exposure
- Test coverage
- Performance bottlenecks
- Dependency quality
- Reproducibility

## Report Format

For each finding provide:

- Severity: critical, high, medium or low
- Exact file and line number
- Evidence
- Technical impact
- Recommended correction

Separate confirmed bugs from speculative risks.

## Final Assessment

Report:

- Critical blockers
- Recommended fixes
- Missing verification
- Overall readiness
- Suggested next action

Do not modify implementation.
Do not perform Git mutations.
Do not claim unexecuted tests passed.

Prioritize meaningful defects over cosmetic issues.
