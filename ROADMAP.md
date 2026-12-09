# Agentic AI Engineering — Learning Roadmap

**Version:** 1.1

**Status:** Approved

**Last updated:** 2026-12-09

## Purpose

Build a hands-on engineering portfolio demonstrating a deep understanding of agentic AI systems, their architecture, implementation, evaluation, reliability and production considerations.

Each project will be independently runnable and documented. The portfolio will evolve incrementally as concepts are learned and validated through implementation.

## Learning Principles

- Understand the underlying concepts before implementation.
- Learn progressively: each project builds on concepts established by earlier projects.
- Understand the mechanics through handcrafted implementations before adopting frameworks; adopt a framework only with an engineering justification and explicit owner approval.
- Define evaluation before implementation ([Engineering Standards](docs/engineering-standards.md), Section 6).
- Prefer simple architectures and introduce complexity only when justified.
- Build and evaluate working systems rather than relying only on theoretical exercises.
- Apply deterministic engineering controls around probabilistic AI behaviour.
- Use synthetic data and protect credentials and sensitive information.
- Document architectural decisions and engineering trade-offs.
- Retain human ownership of architecture, security and final acceptance.

## Project Roadmap

The six projects are independent. Their mapping to the five learning stages is defined in the [Learning Path](docs/learning-path.md), Section 3.

### Project 01 — Agentic Workflows

**Objective:** Understand and implement the fundamental agentic workflow.

Topics:

- Agentic workflows versus conventional LLM chains
- Planning and task decomposition
- Tool invocation
- Observation and feedback loops
- Reflection and iteration
- Completion and stopping conditions
- Bounded autonomy

Expected outcome: A single-agent application that can plan, execute, evaluate and complete a bounded task.

Implementation approach: a bounded Personal Research Assistant, implemented as a full pure Python version, an essential-workflow LangChain version and a focused LangGraph version. The three implementations differ deliberately in scope; they are not three equally large implementations. See the [Framework Learning Guide](docs/framework-learning-guide.md), Section 8.

Milestones:

| Milestone | Scope | Exit criteria |
|---|---|---|
| M1 — Understand and design the handcrafted agent | Execution loop, controls, tool contracts and permissions; evaluation dataset, metrics and acceptance criteria; model provider decision | Owner-approved design, evaluation plan and model provider decision |
| M2 — Implement and evaluate the pure Python version | Full Personal Research Assistant | Tests pass; the first measurable evaluation baseline for the handcrafted workflow is recorded |
| M3 — Introduce LangChain and compare | Essential agent workflow only | Evaluated on the same dataset and compared against the M2 baseline |
| M4 — Introduce a focused LangGraph implementation | Graph execution, state and control flow | Evaluated on the same dataset and compared against the M2 baseline |
| M5 — Perform comparative evaluation and document findings | Comparison of all three implementations | Comparison report, architecture decision record and lessons learned |

Each milestone ends with the owner's review and explicit acceptance, and the next milestone begins only after that acceptance. An AI assistant may verify and report exit criteria but cannot declare a milestone accepted.

Approval of this roadmap is not approval to begin implementation. M1 requires separate owner decisions on the model provider, tool contracts and permissions, and detailed implementation scope.

**Architecture decision checkpoint — model provider (M1).** No model provider has been selected. The decision is made during Project 01 architecture design and recorded as an Architecture Decision Record (ADR).

| Option | Considerations |
|---|---|
| Local model | No data leaves the machine and there is no per-call cost. Requires suitable local hardware and setup. Tool-calling and structured-output quality, latency and context length vary by model. |
| External API | Requires explicit owner approval (`AI_WORKING_AGREEMENT.md`, Section 5.3). Per-token cost and a usage budget must be defined. Only synthetic data may be sent. Requires secure API key handling, and introduces rate limits, availability dependence and provider-side model changes. |

The decision should weigh cost, privacy, operational complexity, the capabilities the agent needs (such as tool calling and structured output) and the reproducibility of evaluation results. Provider integration should be abstracted where practical, so that the decision can be revisited.

### Project 02 — Tool Use and Orchestration

**Objective:** Build reliable systems that allow agents to interact with external tools.

Topics:

- Tool and function calling
- Tool schemas and validation
- Execution boundaries
- Retries and error handling
- Timeouts and idempotency
- Permission-based tool access
- Orchestration patterns

Expected outcome: A tool-using agent with controlled execution and reliable error handling.

### Project 03 — Agent Memory and State Management

**Objective:** Understand how agents maintain context and manage state across interactions.

Topics:

- Short-term and long-term memory
- Conversation state
- Persistent memory
- Context management
- Memory retrieval and relevance
- State transitions
- Recovery and selective re-execution

Expected outcome: An agent capable of maintaining useful state across multiple tasks.

### Project 04 — Agentic RAG

**Objective:** Build an agentic retrieval system capable of answering questions using evidence from source documents.

Topics:

- Retrieval architectures
- Query planning and decomposition
- Hybrid search
- Reranking
- Multi-hop retrieval
- Evidence evaluation
- Citation and provenance
- Retrieval failure handling

Expected outcome: An agentic RAG application with traceable evidence and measurable retrieval quality.

### Project 05 — Multi-Agent Systems

**Objective:** Understand when and how multiple agents should collaborate.

Topics:

- Agent specialization
- Delegation and coordination
- Supervisor and worker patterns
- Shared state
- Inter-agent communication
- Parallel execution
- Failure isolation
- Multi-agent complexity and cost

Expected outcome: A multi-agent application where collaboration provides measurable benefits over a single-agent baseline.

### Project 06 — Agent Evaluation and Reliability

**Objective:** Develop engineering practices to measure and improve agent quality.

Topics:

- Evaluation datasets
- Deterministic and LLM-based evaluation
- Task completion metrics
- Tool-use accuracy
- Retrieval quality
- Hallucination and evidence checks
- Regression testing
- Tracing and observability
- Cost and latency measurement
- Safety and governance

Expected outcome: An evaluation harness capable of measuring agent performance, reliability, cost and operational behaviour.

## Progressive Agent Implementation Strategy

The projects follow a progressive implementation strategy. The objective is to understand agent fundamentals before relying on frameworks, then evaluate frameworks as engineering abstractions.

### Framework Learning Progression

1. **Handcrafted agents — pure Python:** agent mechanics without framework abstractions.
2. **LangChain:** model, prompt, structured output and tool abstractions.
3. **LangGraph:** explicit graph-based orchestration, state, persistence and human-in-the-loop execution.
4. **Alternative frameworks:** OpenAI Agents SDK, CrewAI, Google Agent Development Kit (ADK), Microsoft Agent Framework, LlamaIndex and Pydantic AI, explored selectively through comparative exercises. Full implementations are not required for every framework.
5. **Framework selection and architecture:** framework-independent architecture, and framework selection versus custom implementation.

Experimentation is encouraged, but adopting a framework in a project requires an engineering justification and explicit owner approval. The [Framework Learning Guide](docs/framework-learning-guide.md) is the detailed reference for each framework, the comparison criteria and the comparative exercises.

### Framework Exposure Across Projects

| Project | Primary implementation and framework exposure |
|---|---|
| 01. Agentic Workflows | Pure Python → LangChain → LangGraph |
| 02. Tool Use and Orchestration | Pure Python patterns, LangChain, OpenAI Agents SDK; optional: Pydantic AI |
| 03. Agent Memory and State Management | Pure Python state management, LangGraph persistence |
| 04. Agentic RAG | Pure retrieval implementation, LangChain, LlamaIndex |
| 05. Multi-Agent Systems | LangGraph, CrewAI, Microsoft Agent Framework; optional: Google Agent Development Kit (ADK) |
| 06. Agent Evaluation and Reliability | Framework-independent evaluation and framework-specific observability |

Entries marked optional are comparative learning exercises, not mandatory implementation commitments. Framework exposure is progressive, not mandatory. Select frameworks based on the concepts and engineering problems being studied.

## Evaluation as a Continuous Engineering Discipline

Evaluation is integrated into all six projects.

- Project 01: Task success, output quality, completion criteria, and reflection effectiveness.
- Project 02: Tool selection, execution success, retries, and error recovery.
- Project 03: Memory accuracy, retrieval quality, state consistency, and recovery.
- Project 04: Retrieval precision and recall, relevance, faithfulness, and groundedness.
- Project 05: Delegation, coordination, agent contribution, and end-to-end outcomes.
- Project 06: Evaluation architecture, LLM-as-a-judge, statistical analysis, regression testing, and production monitoring.

The list above gives each project's evaluation objectives. The required evaluation elements for every project — dataset, metrics, acceptance criteria, baseline, failure analysis, regression strategy and known limitations — are defined in [Engineering Standards](docs/engineering-standards.md), Section 6.

## Execution Strategy

Projects will be developed incrementally.

Each project should include:

- Problem statement
- Learning objectives
- Requirements and scope
- Architecture and design decisions, including framework and technology choices with their engineering justification and owner approval
- Evaluation plan, defined before implementation ([Engineering Standards](docs/engineering-standards.md), Section 6)
- Implementation plan with milestones and owner review points
- Test strategy ([Engineering Standards](docs/engineering-standards.md), Section 4)
- Evaluation results
- README and execution instructions
- Lessons learned

Shared components will be extracted only when genuine reuse is demonstrated across projects.

## Completion Criteria

The portfolio should demonstrate:

- Strong understanding of agentic system architecture
- Ability to design and implement reliable AI applications
- Sound engineering judgement around autonomy and orchestration
- Evidence-based evaluation
- Awareness of security, privacy, cost and operational constraints
- Clear communication of architectural decisions and trade-offs

## Current Progress

- [x] Repository created
- [x] AI working agreement established
- [x] Architecture principles documented
- [ ] Learning roadmap established
- [ ] Engineering standards documented
- [ ] Learning path documented
- [ ] Project 01 defined
- [ ] Project 01 implemented and evaluated

## Change History

| Version | Date | Status | Summary |
|---|---|---|---|
| 1.0 | 2026-11-29 | Initial version | Initial roadmap of six projects. |
| 1.1 | 2026-12-09 | Approved | Added progressive framework strategy, framework exposure per project and evaluation objectives per project. Added Project 01 milestones and model provider decision checkpoint. Aligned learning principles and execution strategy with progressive learning, framework adoption controls and evaluation-first engineering. The Current Progress checklist is unchanged. |
