# Engineering Standards

**Version:** 1.2

**Status:** Approved

**Last updated:** 2026-12-10

## 1. Purpose

Define consistent engineering practices across the `learning-agents` repository.

These standards apply to all projects, regardless of programming language, framework or implementation approach.

The objective is to demonstrate sound engineering judgement and build systems that are understandable, testable, maintainable and reliable.

## 2. Design and Architecture

- Start with the simplest architecture that satisfies the requirements.
- Separate business logic, orchestration, infrastructure and external integrations.
- Keep components focused and responsibilities explicit.
- Avoid unnecessary abstractions and premature generalization.
- Document significant architectural decisions through Architecture Decision Records (ADRs).
- Make dependencies explicit and avoid hidden coupling.
- Prefer composition over unnecessary inheritance.

## 3. Code Quality

- Write readable, self-explanatory code.
- Use meaningful names for variables, functions, classes and modules.
- Keep functions and classes focused on a single responsibility.
- Avoid duplicated logic where a stable abstraction is justified.
- Handle errors explicitly; do not silently suppress exceptions.
- Avoid hard-coded credentials, environment-specific values and unexplained constants.
- Use type annotations and static analysis where supported by the language.

### Version Control

- `main` is always in a working state and is protected: changes reach it only through a pull request, and force-pushes and deletion are blocked.
- Do all work on a short-lived branch created from an up-to-date `main`, named `<type>/<scope>-<description>`. Types: `feat`, `fix`, `docs`, `chore`, `exp` (experiments, which may never be merged). Example: `feat/p01-agent-loop`.
- Keep branches small: ideally one or two days of work.
- Commit in small steps using Conventional Commits (`type(scope): summary`). Each commit should leave the project building with its tests passing.
- Merge by squash merge, so that each pull request becomes one commit on `main`. Merged branches are deleted.
- Tag the commit that completes each project milestone (for example, `p01-m2`), so that learning evidence and evaluation baselines are linked to the exact code that produced them.

## 4. Testing Strategy

Every project should establish an appropriate testing strategy.

Software testing and AI evaluation answer different questions:

| | Software testing (this section) | AI evaluation (Section 6) |
|---|---|---|
| Question | Does the code behave as specified? | How well does the AI behaviour achieve its objective? |
| Subject | Deterministic code: functions, tool interfaces, state transitions, control flow, error handling | Probabilistic behaviour: model outputs, tool selection, retrieval quality, task outcomes |
| Method | Assertions against expected behaviour, with stubbed model responses | Metrics over versioned datasets, compared with baselines and acceptance thresholds |
| Result | Pass or fail | Measured quality with known uncertainty |

Both are required for AI-enabled projects. This section covers software testing; evaluation requirements are defined only in Section 6.

### Unit Tests

- Test individual functions and components in isolation.
- Cover normal behaviour, boundary conditions and failure scenarios.
- Mock external dependencies where appropriate.

### Integration Tests

- Validate interactions between components.
- Test tool interfaces, persistence and external integrations.
- Keep tests reproducible.

### System Tests

- Validate that complete workflows execute end to end: control flow, tool invocation, state handling, limits and stop conditions.
- Include representative success, failure and ambiguous scenarios.
- Use stubbed model responses for deterministic assertions.
- Keep deterministic system tests separate from real-model evaluation. Both are required, because they answer different questions.
- Measuring the quality of AI behaviour is evaluation, not testing; see Section 6.

### General Requirements

- Tests must be repeatable.
- Test data must be synthetic.
- Failures should provide actionable diagnostic information.
- Critical behaviour must not depend solely on manual testing.

## 5. AI and Agent Engineering

Agentic systems require additional engineering discipline.

- Treat LLM output as untrusted input.
- Validate tool arguments before execution.
- Apply explicit tool permissions and execution boundaries.
- Define iteration limits, timeouts and resource budgets.
- Establish deterministic stop conditions.
- Distinguish successful, partial, failed and inconclusive outcomes.
- Preserve evidence and provenance where decisions depend on retrieved information.
- Do not allow an agent to modify its own permissions or governance policies.
- Make human approval mandatory for consequential operations.

## 6. AI Evaluation Standards

This section is the authoritative source for evaluation requirements in this repository. Other documents summarise these requirements and refer to this section rather than restating them.

Every AI-enabled project must define an evaluation strategy. Evaluation is defined during requirements and architecture design, before implementation.

### Required Evaluation Elements

Every project must define:

- A representative evaluation dataset or set of test cases.
- Metrics appropriate to the problem.
- Acceptance criteria.
- Baseline results.
- Failure analysis.
- A regression strategy.
- Known limitations.

Project-specific evaluation objectives are described in `ROADMAP.md` and [Learning Path](learning-path.md).

### Evaluation Design

- Define measurable success criteria before implementation.
- Maintain representative and version-controlled evaluation datasets.
- Separate component-level evaluation from end-to-end evaluation.
- Establish baseline results before making optimization claims.
- Record model, prompt, framework, dataset, and evaluation versions.

### Evaluation Quality

- Select metrics based on the actual business and technical objective.
- Do not rely on a single aggregate metric.
- Analyse false positives, false negatives, and failure categories.
- Validate LLM-as-a-judge against human-reviewed examples.
- Document evaluator limitations and potential bias.
- Use statistical methods when comparing results with meaningful uncertainty.

### Regression and Release Gates

- Run repeatable evaluations after material changes to models, prompts, retrieval, tools, or frameworks.
- Define acceptance thresholds appropriate to the project.
- Investigate material regressions before release.
- Preserve evaluation evidence for important changes.

### Production Evaluation

- Monitor quality, latency, cost, failures, and safety.
- Distinguish offline evaluation from online production monitoring.
- Capture appropriate feedback for future evaluation datasets.
- Protect confidential and personal data in evaluation pipelines.

## 7. Framework Engineering Standards

Experimentation with frameworks is encouraged. Adopting a framework in a project requires an engineering justification and explicit owner approval (see `AI_WORKING_AGREEMENT.md`, Sections 4 and 9.2). The [Framework Learning Guide](framework-learning-guide.md) describes the framework learning sequence and comparison criteria.

- Understand the underlying execution model before adopting a framework.
- Keep business logic independent of framework-specific abstractions where practical.
- Avoid unnecessary framework coupling.
- Evaluate maintenance, ecosystem maturity, observability, testing, extensibility, and operational complexity.
- Manage framework versions according to Section 13.
- Document the engineering justification for adopting a framework.
- Prefer the simplest architecture that satisfies the requirements.
- Do not introduce multi-agent orchestration when a single agent or deterministic workflow is sufficient.

## 8. Configuration and Secrets

- Keep configuration outside application code.
- Use environment variables or appropriate local configuration mechanisms.
- Never commit API keys, tokens, passwords or private credentials.
- Provide example configuration files with placeholder values.
- Validate required configuration at application startup.
- Document configuration requirements.

## 9. Observability and Diagnostics

Applications should provide sufficient information to understand their behaviour.

Where appropriate, implement:

- Structured logging
- Meaningful error messages
- Execution identifiers and correlation IDs
- Tool invocation records
- Latency and token usage measurements
- Agent iteration and termination information
- Evaluation results

Avoid logging credentials, sensitive inputs or unnecessary personal information.

## 10. Performance and Cost

- Measure before optimizing.
- Track latency, token consumption and external API costs.
- Apply sensible timeouts and retry limits.
- Avoid unnecessary LLM calls.
- Consider caching only where correctness and invalidation can be managed.
- Keep resource consumption bounded.

## 11. Security and Privacy

- Use synthetic datasets and examples.
- Do not include employer-confidential information or proprietary workflows.
- Follow least-privilege access principles.
- Validate external inputs.
- Protect API credentials.
- Treat retrieved documents and tool outputs as potentially untrusted.
- Do not provision cloud infrastructure without explicit approval.
- Do not use external LLM providers or other external services without explicit owner approval.

## 12. Documentation

Every project must have a README explaining:

- Problem statement
- Learning objectives
- Architecture
- Technology choices
- Prerequisites
- Setup and execution
- Configuration
- Testing
- Evaluation approach and results
- Limitations
- Key engineering decisions and lessons learned

Documentation should explain why important decisions were made, not just how to run the application.

## 13. Dependency Management

- Declare dependencies explicitly.
- Pin exact dependency versions and maintain lock files, so that builds and evaluations are reproducible.
- Framework or model-library upgrades must trigger the relevant regression tests and evaluation runs (Section 6) before the upgrade is accepted.
- Avoid unnecessary dependencies.
- Document runtime and framework requirements.
- Keep project dependencies independent unless a shared component has been deliberately established.
- Framework and major dependency selection is an owner-approved engineering decision based on requirements, not popularity.

## 14. Definition of Done

This section is the authoritative list of completion criteria. The AI Working Agreement's Final Acceptance section refers to it.

A project or significant implementation task is complete only when:

- Requirements and acceptance criteria are satisfied.
- Code is reviewed and understandable.
- Relevant automated tests pass.
- Evaluation results meet the defined acceptance thresholds, and the evidence is recorded.
- Failure scenarios have been considered.
- Security and privacy implications are addressed.
- Configuration and execution instructions are documented.
- Documentation is updated.
- Known limitations are recorded.
- The human owner has reviewed and accepted the result.

## Guiding Principle

A working demonstration is not automatically a reliable engineering solution.

Every project should demonstrate not only that an AI system can perform a task, but also that its behaviour can be understood, evaluated, controlled and improved.

## Change History

| Version | Date | Status | Summary |
|---|---|---|---|
| 1.0 | 2026-11-29 | Initial version | Initial engineering standards. |
| 1.1 | 2026-12-09 | Approved | Added AI Evaluation Standards (Section 6, authoritative for evaluation) and Framework Engineering Standards (Section 7). Distinguished software testing from AI evaluation. Unified the dependency-pinning rule. Made the Definition of Done the authoritative completion criteria. |
| 1.2 | 2026-12-10 | Approved | Added Version Control standards (Section 3). |
