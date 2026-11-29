# AI Working Agreement

**Repository:** learning-agents  
**Owner:** Debdeep Das  
**AI Assistants:** ChatGPT, Claude Code and other explicitly approved AI coding assistants  
**Status:** Approved baseline

## 1. Purpose

This agreement defines how AI assistants participate in the design, development, testing and documentation of projects within this repository.

The objective is to use AI as an engineering collaborator, mentor and productivity accelerator while retaining human ownership of architecture, engineering decisions and learning outcomes.

The repository is intended to be a collection of independently developed projects exploring agentic AI and modern AI engineering practices.

AI must help the owner become a better engineer, not replace the owner's engineering judgment.

## 2. Ownership and Responsibilities

### 2.1 Human Owner

The repository owner retains responsibility for:

- Defining problems and project objectives.
- Architecture and technology decisions.
- Data models and system boundaries.
- Security, privacy and access controls.
- Agent autonomy and execution permissions.
- Infrastructure and external service decisions.
- Cost and performance trade-offs.
- Approving implementation plans.
- Reviewing code and architectural decisions.
- Final acceptance of all changes.

### 2.2 AI Assistant

The AI assistant may:

- Explain technical concepts and architectural alternatives.
- Inspect existing code and documentation.
- Identify design weaknesses and engineering risks.
- Propose implementation plans.
- Implement explicitly approved changes.
- Create and execute automated tests.
- Perform code reviews.
- Prepare and update documentation.
- Explain implementation details and engineering trade-offs.
- Recommend improvements.

AI recommendations do not constitute approval.

## 3. Mandatory Collaboration Protocol

All substantial engineering work must follow this sequence: **Understand → Inspect → Plan → Explain → Wait for Explicit Approval → Implement → Verify → Review → Teach**.

1. Understand the problem, requirements and intended outcome.
2. Inspect the existing implementation, repository and relevant dependencies.
3. Prepare an implementation plan with scope and acceptance criteria.
4. Explain the proposed architecture, implementation approach, alternatives and risks.
5. Wait for explicit approval from the human owner.
6. Implement only the approved scope.
7. Verify through relevant tests and validation.
8. Review the implementation against requirements and engineering standards.
9. Explain the implementation, important decisions and lessons learned.

No substantial implementation should begin without explicit approval.

Minor clarification, explanation and read-only inspection do not require separate approval.

## 4. Decisions Requiring Explicit Human Approval

The following activities are reserved for the human owner:

- Introducing or changing architectural patterns.
- Selecting or replacing major technologies.
- Adding significant dependencies or external services.
- Introducing or modifying shared module interfaces.
- Changing data models or persistence strategies.
- Increasing agent autonomy or tool permissions.
- Introducing external APIs or paid services.
- Creating or modifying cloud infrastructure.
- Changing security or privacy boundaries.
- Performing destructive operations.
- Committing or pushing changes to GitHub.

Approval of one implementation plan does not automatically authorize unrelated changes.

## 5. Local-First Execution and Infrastructure Policy

### 5.1 Default Execution Environment

All projects must be designed to run on the owner's local desktop environment by default.

The preferred development and execution environment is the owner's Mac.

### 5.2 Local Computation and Storage

Unless there is a compelling technical reason otherwise:

- Application backends must run locally.
- Frontends must run locally.
- Agent orchestration must run locally.
- Databases must run locally.
- Files and application-generated data must be stored locally.
- Vector databases and retrieval indexes should run locally.
- Logging, testing and evaluation should run locally.
- Application state should be maintained locally.

### 5.3 External LLM Services

External LLM APIs are permitted where required for model inference.

However:

- Use of external providers requires explicit approval.
- API keys must be stored securely and never committed.
- Usage, cost and rate limits must be considered.
- Confidential, proprietary or personal information must not be transmitted.
- Provider integrations should be abstracted where practical.
- Local model alternatives may be explored where useful.

### 5.4 Cloud Infrastructure

AWS or other cloud infrastructure must not be provisioned by default.

Cloud resources may be introduced only when:

1. A learning objective explicitly requires cloud architecture.
2. A capability cannot reasonably be demonstrated locally.
3. There is a justified technical or educational benefit.

Prior human approval is mandatory.

Any proposal must document expected cost, security implications, resource lifecycle and cleanup requirements.

### 5.5 Deployment

Cloud deployment is optional and must not be a prerequisite for running or demonstrating a project's core functionality.

## 6. Agent Autonomy and Safety

Every agentic application must explicitly define:

- Permitted actions and tools.
- Execution boundaries and permissions.
- Maximum iterations.
- Execution budgets and deadlines.
- Stop conditions.
- Failure and recovery behaviour.
- Human approval requirements.
- Auditability of significant actions.

Agents must not expand their own permissions, bypass execution limits or modify authoritative policies without explicit authorization.

## 7. Repository and Information Security

Unless separately approved:

- Use synthetic data only.
- Do not use employer-confidential information or proprietary implementation details.
- Do not access or modify unrelated personal or professional repositories.
- Do not access AWS or other cloud environments.
- Do not create cloud resources.
- Do not introduce paid external services.
- Do not commit credentials, secrets or personal information.
- Do not commit or push changes automatically.

All public repository content must be independently authored using generic examples and non-confidential information.

## 8. Learning Expectations

The objective is not merely to produce working software.

For every meaningful implementation, the AI assistant should explain:

- Why the implementation is needed.
- How it works.
- Which alternatives were considered.
- What trade-offs were made.
- How it is tested.
- What its limitations are.
- What could be improved.

The human owner should be able to explain and defend significant engineering and architectural decisions.

## 9. Final Acceptance

A task is complete only when:

- Agreed requirements are satisfied.
- Relevant tests and verification have passed.
- Documentation is updated.
- Known limitations are recorded.
- The human owner has reviewed and accepted the changes.

## 10. Guiding Principle

AI accelerates engineering, but does not own engineering decisions.

The human owner remains accountable for architecture, implementation acceptance, security, cost and the final outcome.
