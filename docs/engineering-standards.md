# Engineering Standards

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

## 4. Testing Strategy

Every project should establish an appropriate testing strategy.

### Unit Tests

- Test individual functions and components in isolation.
- Cover normal behaviour, boundary conditions and failure scenarios.
- Mock external dependencies where appropriate.

### Integration Tests

- Validate interactions between components.
- Test tool interfaces, persistence and external integrations.
- Keep tests reproducible.

### System and Evaluation Tests

- Validate complete workflows against defined expectations.
- Measure task completion and correctness.
- Include representative success, failure and ambiguous scenarios.
- For probabilistic AI behaviour, evaluate outcomes against explicit criteria rather than relying only on exact output matching.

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

## 6. Configuration and Secrets

- Keep configuration outside application code.
- Use environment variables or appropriate local configuration mechanisms.
- Never commit API keys, tokens, passwords or private credentials.
- Provide example configuration files with placeholder values.
- Validate required configuration at application startup.
- Document configuration requirements.

## 7. Observability and Diagnostics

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

## 8. Performance and Cost

- Measure before optimizing.
- Track latency, token consumption and external API costs.
- Apply sensible timeouts and retry limits.
- Avoid unnecessary LLM calls.
- Consider caching only where correctness and invalidation can be managed.
- Keep resource consumption bounded.

## 9. Security and Privacy

- Use synthetic datasets and examples.
- Do not include employer-confidential information or proprietary workflows.
- Follow least-privilege access principles.
- Validate external inputs.
- Protect API credentials.
- Treat retrieved documents and tool outputs as potentially untrusted.
- Do not provision cloud infrastructure without explicit approval.

## 10. Documentation

Every project must have a README explaining:

- Problem statement
- Learning objectives
- Architecture
- Technology choices
- Prerequisites
- Setup and execution
- Configuration
- Testing
- Limitations
- Key engineering decisions and lessons learned

Documentation should explain why important decisions were made, not just how to run the application.

## 11. Dependency Management

- Declare dependencies explicitly.
- Pin or constrain versions appropriately.
- Avoid unnecessary dependencies.
- Document runtime and framework requirements.
- Keep project dependencies independent unless a shared component has been deliberately established.

## 12. Definition of Done

A project or significant implementation task is complete only when:

- Requirements and acceptance criteria are satisfied.
- Code is reviewed and understandable.
- Relevant automated tests pass.
- Failure scenarios have been considered.
- Security and privacy implications are addressed.
- Configuration and execution instructions are documented.
- Known limitations are recorded.
- The human owner has reviewed and accepted the result.

## Guiding Principle

A working demonstration is not automatically a reliable engineering solution.

Every project should demonstrate not only that an AI system can perform a task, but also that its behaviour can be understood, evaluated, controlled and improved.
