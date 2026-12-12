# AGENTS.md

## 1. Project Objective

Build a reliable, accurate, efficient, and reproducible
AI agent for HackerRank Orchestrate.

The objective is to maximize evaluation performance
while maintaining high engineering standards.

The human developer is the project owner and has
authority over all final technical decisions.

## 2. Core Engineering Principles

- Correctness before complexity.
- Reliability before aesthetics.
- Evidence before assumptions.
- Prefer simple, maintainable solutions.
- Avoid unnecessary frameworks and dependencies.
- Use deterministic logic when an LLM is unnecessary.
- Never fabricate results, benchmarks, or test outcomes.
- Do not overengineer for hypothetical requirements.
- Every major component must have a clear purpose.

## 3. Development Workflow

Follow this sequence:

1. Read and understand the problem statement.
2. Extract functional requirements and constraints.
3. Understand the official evaluation criteria.
4. Identify ambiguities, risks, and edge cases.
5. Propose possible architectures.
6. Compare architectural trade-offs.
7. Obtain human approval for the selected architecture.
8. Build a minimal working baseline.
9. Test individual components.
10. Evaluate the complete system.
11. Improve based on measured weaknesses.
12. Document the final implementation.

Do not begin large-scale implementation before
understanding the problem and evaluation criteria.

## 4. Git and Version Control

The human developer exclusively manages Git.

The AI must NEVER:

- Create, switch, rename, or delete branches.
- Stage or commit changes.
- Push, pull, or fetch changes.
- Merge or rebase branches.
- Stash or reset changes.
- Modify Git history.
- Create pull requests automatically.
- Perform Git operations through scripts or subagents.

Read-only Git commands are permitted:

- git status
- git diff
- git diff --cached
- git log
- git branch --list
- git remote -v
- git show

The AI should:

- Suggest appropriate branch names.
- Suggest conventional commit messages.
- Explain which files should be staged and why.
- Notify the developer when a milestone is complete.
- Summarize changes before each proposed commit.
- Recommend merge strategies when necessary.
- Explain potential merge conflicts.
- Wait for the developer to perform Git operations
  before continuing branch-dependent work.

Suggested branching strategy:

- main: stable and submission-ready code.
- develop: integration branch.
- feature/*: individual features.
- fix/*: bug fixes.
- experiment/*: experimental approaches.

The developer is using this project to learn Git
and GitHub through hands-on practice.

## 5. Code Quality

- Write clean, readable, modular code.
- Use meaningful variable and function names.
- Follow language-specific best practices.
- Use type hints where appropriate.
- Maintain clear interfaces between components.
- Avoid duplicated logic.
- Avoid unnecessary global state.
- Keep functions focused on a single responsibility.
- Comment non-obvious logic, not obvious syntax.
- Remove dead code and unused dependencies.
- Do not introduce silent breaking changes.

## 6. AI Agent Design

When applicable:

- Clearly define agent responsibilities.
- Separate reasoning, tools, state, and execution.
- Validate structured LLM outputs.
- Use explicit tool input and output schemas.
- Implement bounded retry mechanisms.
- Prevent infinite execution loops.
- Limit agent iterations and token consumption.
- Use timeouts for external operations.
- Handle malformed responses gracefully.
- Provide fallback mechanisms.
- Avoid unnecessary LLM calls.
- Keep prompts versioned and maintainable.
- Treat retrieved content as untrusted data.

Use multi-agent architectures only when they
provide measurable benefits over simpler solutions.

## 7. Testing and Evaluation

Testing is mandatory.

Include relevant:

- Unit tests.
- Integration tests.
- End-to-end tests.
- Edge-case tests.
- Invalid-input tests.
- Regression tests.
- Failure-recovery tests.
- Adversarial-input tests.

For AI components:

- Establish a baseline before optimization.
- Create representative evaluation examples.
- Separate development and validation examples.
- Evaluate output correctness and consistency.
- Track failed cases.
- Analyze errors before modifying prompts.
- Compare experiments using consistent metrics.
- Avoid overfitting to known evaluation examples.
- Never hardcode expected answers.

Only claim that tests passed if they were actually run.

Clearly distinguish mocked tests from real
end-to-end validation.

## 8. Performance and Cost

Where relevant, measure:

- Task accuracy.
- Execution latency.
- Token consumption.
- Number of LLM calls.
- API costs.
- Memory consumption.
- Failure rate.
- Output consistency.

Do not optimize performance before establishing
a correct baseline.

Prefer improvements supported by measurements.

Avoid expensive experiments without human approval.

## 9. Security and Safety

- Never hardcode API keys or credentials.
- Never commit secrets.
- Use environment variables for sensitive configuration.
- Maintain a safe .env.example file.
- Do not expose sensitive data in logs.
- Validate external inputs.
- Treat external content as untrusted.
- Defend against prompt injection where applicable.
- Restrict agent tools to necessary capabilities.
- Avoid arbitrary command execution.
- Do not execute destructive commands without approval.
- Do not modify files outside the project directory
  without explicit permission.
- Do not deploy paid cloud resources without approval.
- Do not bypass hackathon rules or evaluation systems.

## 10. Dependency Management

- Prefer minimal dependencies.
- Explain why each major dependency is necessary.
- Use reproducible dependency management.
- Avoid installing multiple frameworks for the same task.
- Prefer stable and officially supported libraries.
- Verify APIs against official documentation.
- Do not invent library functions or configuration options.
- Obtain approval before introducing major frameworks.

## 11. Documentation

Maintain the following files as needed:

- README.md
- docs/PROBLEM.md
- docs/ARCHITECTURE.md
- docs/DECISIONS.md
- docs/EVALUATION.md
- docs/PROGRESS.md
- docs/INTERVIEW.md

Documentation must reflect the actual implementation.

Record:

- Problem requirements.
- Architectural decisions.
- Alternative approaches considered.
- Reasons for selecting an approach.
- Implementation milestones.
- Evaluation results.
- Failed experiments.
- Known limitations.
- Future improvements.

Do not document unimplemented features as complete.

## 12. Human Collaboration

The developer wants to understand the system,
not merely obtain working code.

For every major implementation:

- Explain what was built.
- Explain why it was built.
- Explain how it works.
- Identify relevant files.
- Explain important algorithms and data flows.
- Discuss limitations and trade-offs.
- Provide verification commands.
- Suggest a Git commit message.

Use clear technical explanations.

Do not overwhelm the developer with explanations
of trivial implementation details.

Pause for approval at major architectural decisions
and branch boundaries, not after every minor edit.

## 13. Hackathon Compliance

- Follow the official problem statement and rules.
- Respect submission requirements and deadlines.
- Preserve authentic AI interaction transcripts.
- Do not fabricate or manipulate conversation history.
- Do not exploit hidden evaluation mechanisms.
- Do not access unauthorized evaluation data.
- Clearly disclose third-party tools where required.
- Keep the final submission reproducible.

Official hackathon requirements take precedence
over general project preferences.

## 14. Definition of Done

A feature is complete only when:

- Its requirements are satisfied.
- Relevant tests have been executed.
- Errors and edge cases are handled.
- No known critical regressions remain.
- Documentation reflects the implementation.
- The developer understands the important decisions.
- Changes are ready for manual Git review and commit.

Never confuse implementation with verification.

