# Architecture Principles

**Repository:** learning-agents  
**Owner:** Debdeep Das  

**Version:** 1.1

**Status:** Approved

**Last updated:** 2026-12-09

## 1. Purpose

The repository contains multiple independent mini-projects exploring agentic AI, agentic workflows, tool orchestration, memory, retrieval, multi-agent systems, evaluation and AI engineering practices.

The architecture must support independent experimentation while encouraging reuse of genuinely common engineering capabilities.

The repository should demonstrate sound engineering judgement, architectural thinking and practical implementation skills.

## 2. Repository Organization

The repository follows a monorepo structure.

Each mini-project resides within the `projects/` directory.

The repository also maintains:

- `docs/` for common engineering and learning documentation.
- `shared/` for reusable engineering modules.
- Root-level governance and roadmap documents.

Each mini-project represents an independently runnable application or experiment.

A common repository does not imply a common application architecture.

## 3. Independent Project Ownership

Every mini-project must:

- Solve a clearly defined problem.
- Have documented learning objectives.
- Be independently runnable.
- Own its application code.
- Declare its dependencies.
- Maintain its own tests.
- Include its own README and setup instructions.
- Document its architecture and limitations.
- Use synthetic sample data where applicable.

A project must not require another mini-project to be installed or running.

Projects may use different frameworks, technologies and architectural approaches where appropriate. Experimentation is encouraged, but adopting a framework requires an engineering justification and explicit owner approval (see `AI_WORKING_AGREEMENT.md`, Sections 4 and 9.2, and [Engineering Standards](engineering-standards.md), Section 7).

## 4. Shared Modules and Code Reuse

Common capabilities may be extracted into shared modules when genuine reuse has been demonstrated.

Potential shared capabilities include:

- Configuration management.
- Structured logging and correlation IDs.
- LLM provider interfaces.
- Tool contracts and execution interfaces.
- Workflow state abstractions.
- Evaluation utilities.
- Observability utilities.
- Common testing utilities.

### 4.1 Extraction Criteria

A shared module should generally be introduced when:

1. At least two projects demonstrate a genuine common requirement.
2. The abstraction has a clear and stable responsibility.
3. The shared implementation reduces duplication without hiding meaningful differences.
4. Its interface and ownership are documented.
5. It has independent automated tests.

Exceptions may be considered when a clearly reusable capability warrants extraction earlier.

### 4.2 Reuse Principles

- Avoid speculative abstractions.
- Avoid building a common agent framework prematurely.
- Prefer small, focused shared modules.
- Preserve project independence.
- Document compatibility and downstream impact when shared interfaces change.

## 5. Dependency Boundaries

- Projects may depend on approved shared modules.
- Shared modules must never depend on individual projects.
- Circular dependencies are prohibited.
- Shared interfaces should remain explicit and minimal.
- Projects must declare compatible dependency versions.
- Changes to shared interfaces must be reviewed for downstream impact.

## 6. Local-First Architecture

### 6.1 Default Execution Model

All applications should be designed to execute locally on the owner's desktop by default.

The local environment should provide:

- Application runtime.
- Backend and frontend execution.
- Agent orchestration.
- Computation where practical.
- Database and state management.
- File and document storage.
- Retrieval and vector indexing.
- Logging and evaluation.

### 6.2 External Model Inference

External LLM APIs may be used when local inference is impractical or when an external model offers a meaningful learning or technical advantage.

Explicit owner approval is mandatory before using any external LLM provider. Approval is given per project and per provider (see `AI_WORKING_AGREEMENT.md`, Section 5.3).

Applications should use provider abstractions where appropriate to reduce unnecessary coupling to a single model provider.

External model usage must consider:

- Cost.
- Latency.
- Rate limits.
- Data privacy.
- Provider availability.
- Failure handling.

### 6.3 Cloud as an Optional Extension

Cloud infrastructure is not a default architectural dependency.

Cloud adoption requires a documented justification and explicit approval.

Where cloud infrastructure is introduced for learning purposes, the project should retain a locally runnable core wherever practical.

### 6.4 Execution Categories

Projects should document their execution model:

| Category | Description |
| --- | --- |
| Local-only | Application, computation and models execute locally |
| Local + API | Application executes locally; owner-approved external APIs provide model inference or other services |
| Cloud extension | Optional cloud deployment or managed infrastructure |

## 7. Agentic System Design Principles

Agentic applications should be designed around explicit execution boundaries.

Every agentic system should define:

- Task objectives and success criteria.
- Planning and execution responsibilities.
- Available tools and permissions.
- State and context management.
- Execution limits and budgets.
- Deadlines and stop conditions.
- Evaluation and verification mechanisms.
- Failure and recovery strategies.
- Human intervention boundaries.

Agentic behaviour should not be confused with unrestricted autonomy.

## 8. Single-Agent and Multi-Agent Architecture

Start with the simplest architecture that satisfies the requirements.

A single agent should be preferred when one reasoning context can adequately perform the task.

Multiple agents may be introduced when there is measurable value from:

- Distinct specialist responsibilities.
- Independent reasoning contexts.
- Different permissions or security boundaries.
- Parallel execution.
- Independent evaluation.
- Clear separation of ownership.

Multi-agent designs must explicitly address:

- Delegation.
- Coordination.
- Shared state.
- Context transfer.
- Conflicting results.
- Failure propagation.
- Consolidation and final evaluation.

Multiple agents should not be introduced merely for architectural novelty.

## 9. Reliability and Evaluation

Applications must not be evaluated solely on whether they produce plausible responses.

Where relevant, evaluate:

- Task completion quality.
- Correctness and supporting evidence.
- Reliability and failure rates.
- Latency.
- Token and infrastructure costs.
- Recovery effectiveness.
- Policy compliance.
- Reproducibility.

Systems must distinguish successful, partial, inconclusive and failed outcomes where appropriate.

Detailed evaluation requirements are defined in [Engineering Standards](engineering-standards.md), Section 6.

Insufficient evidence must never be represented as verified success.

## 10. State Management and Recovery

Applications should maintain sufficient execution state to support:

- Progress tracking.
- Failure diagnosis.
- Controlled retries.
- Selective re-execution.
- Recovery from interrupted workflows.
- Auditability of significant decisions and actions.

State transitions should be explicit and validated.

Where practical, changes to one task or component should not require restarting an entire workflow.

## 11. Security and Privacy

- Use synthetic data for public demonstrations.
- Keep credentials outside source control.
- Follow least-privilege principles.
- Restrict agent tool permissions.
- Validate inputs and tool outputs.
- Record significant execution actions.
- Avoid sending confidential information to external services.
- Document security limitations and assumptions.

## 12. Engineering Standards

Each project should demonstrate appropriate engineering discipline:

- Clear separation of concerns.
- Explicit interfaces and contracts.
- Configuration outside source code.
- Automated tests.
- Meaningful error handling.
- Structured logging where appropriate.
- Reproducible local setup.
- Documented limitations and trade-offs.

Testing should cover normal execution, edge cases and failure scenarios.

Detailed standards are defined in [Engineering Standards](engineering-standards.md).

## 13. Documentation and Architecture Decisions

Each project should document:

- Problem statement.
- Requirements and acceptance criteria.
- Learning objectives.
- Architecture and component interactions.
- Technology choices.
- Testing and evaluation approach.
- Known limitations.
- Future improvements.

Significant architectural choices should be recorded as Architecture Decision Records (ADRs).

ADRs are expected for decisions with meaningful long-term impact, not every minor implementation choice.

## 14. Evolution of the Repository

The repository will evolve incrementally.

New projects will be introduced as learning objectives emerge.

Shared modules will be extracted based on demonstrated reuse.

Integration between mini-projects will be a deliberate exercise rather than a mandatory dependency.

Technology choices should remain open to experimentation, provided the project's objectives, safety boundaries and engineering standards are maintained. Adopting a framework or major technology still requires an engineering justification and explicit owner approval.

## 15. Guiding Principles

1. Independent experimentation.
2. Deliberate code reuse.
3. Explicit dependency boundaries.
4. Local-first execution.
5. Bounded agent autonomy.
6. Evaluation-first engineering: evaluation is defined before implementation.
7. Measurable quality and reliability.
8. Progressive learning: understand the mechanics through handcrafted implementations before adopting frameworks.
9. Justified, owner-approved framework adoption.
10. Human ownership of engineering decisions.
11. Continuous learning through implementation and review.

**The goal is to build understandable, reliable and well-engineered AI systems—not simply demonstrate the use of AI frameworks.**

## Change History

| Version | Date | Status | Summary |
|---|---|---|---|
| 1.0 | 2026-11-29 | Approved baseline | Initial architecture principles. |
| 1.1 | 2026-12-09 | Approved | Made explicit owner approval mandatory for external LLM providers. Required justification and owner approval for framework adoption. Referenced Engineering Standards for evaluation. Added evaluation-first, progressive learning and framework adoption to the guiding principles. |
