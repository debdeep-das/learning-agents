# Agent Framework Learning Guide

**Version:** 1.0

**Status:** Approved

**Last updated:** 2026-12-09

## 1. Purpose

Understand the engineering abstractions, capabilities, limitations, and trade-offs of commonly used agent development frameworks.

The objective is not to become dependent on a particular framework. It is to understand how agent systems are implemented and make informed architecture decisions.

This guide is the detailed reference for framework learning. It supports the five-stage [Learning Path](learning-path.md) and the six projects in the [Roadmap](../ROADMAP.md), which keep concise summaries and stage and project mappings. It does not define a separate curriculum.

Experimentation is encouraged, but adopting a framework in a project requires an engineering justification and explicit owner approval. Framework choices, dependencies and versions are approved by the owner when a project is planned (see `AI_WORKING_AGREEMENT.md`, Sections 4 and 9.2, and [Engineering Standards](engineering-standards.md), Sections 7 and 13). This guide therefore does not pin framework versions.

## 2. Learning Sequence

| Step | Focus | Primary stage |
|---|---|---|
| 1. Handcrafted agents (pure Python) | Agent mechanics without abstractions | Stage 1 |
| 2. LangChain | Model, prompt and tool abstractions | Stage 1, extended in Stages 2 and 3 |
| 3. LangGraph | Explicit graph-based orchestration and durable state | Stage 1, extended in Stages 2 and 4 |
| 4. Alternative frameworks | Selective comparative exercises | Stages 2–4 |
| 5. Framework comparison and selection | Framework-independent architecture and selection | Stage 5 and every project's design phase |

For each framework, the learning method is:

1. Understand the underlying concept.
2. Implement a minimal version without a framework.
3. Reimplement using an appropriate framework.
4. Compare architecture, complexity, control and reliability.
5. Document when the framework is useful and when it is unnecessary.

Framework familiarity alone is not evidence of mastery. The learner must understand the abstractions and their trade-offs.

## 3. Handcrafted Agents

**Implementation:** Python without an agent framework.

**Concepts:**

- LLM invocation.
- Message management.
- Tool definitions and tool calling.
- Execution loops.
- State and context management.
- Reflection and planning.
- Retry limits and error handling.
- Termination and execution controls.

**Why it comes first:** every framework implements some version of this loop. Building it by hand makes the framework's abstractions recognizable rather than opaque.

**Outcome:** understand the fundamental mechanics of agent execution. The execution loop can be explained without framework terminology, and its stop conditions, budgets and failure behaviour are explicit in the code.

## 4. LangChain

**Focus:**

- Model and provider abstractions.
- Prompt templates.
- Structured output.
- Tools.
- Agent abstractions.
- Middleware and integrations.

**Useful when:** provider portability, structured output handling or existing integrations remove meaningful custom code.

**Possibly unnecessary when:** the application uses a single provider and a small, fixed set of tools, and the handcrafted loop is already clear and well tested.

**Questions to answer:** What does the framework abstract away? Which execution decisions become harder to see or control?

**Outcome:** understand how a framework simplifies common LLM application development.

## 5. LangGraph

**Focus:**

- Graph execution.
- Nodes and edges.
- State schemas.
- Conditional routing.
- Cyclic workflows.
- Checkpointing.
- Persistence, recovery and durable execution.
- Human-in-the-loop execution and interrupts.

**Useful when:** the workflow has explicit branches or cycles, must be paused for human approval, or must resume after interruption.

**Possibly unnecessary when:** the workflow is a simple linear loop with no persistence or approval requirements.

**Questions to answer:** When does making control flow explicit as a graph improve reliability and observability, and when does it add ceremony?

**Outcome:** understand explicit control over stateful and long-running agent workflows.

**Depth by stage:** Stage 1 focuses on graph execution, state and control flow. Checkpointing, persistence and recovery are studied in depth in Stage 2 Part B (Project 03), and multi-agent graphs in Stage 4 (Project 05).

## 6. Alternative Frameworks

Study these selectively. Prioritise architecture and design comparisons over implementing every framework. Entries marked optional are comparative learning exercises, not mandatory implementation commitments.

| Framework | Primary learning focus | Suggested stage |
|---|---|---|
| OpenAI Agents SDK | Agent execution, tools, handoffs, guardrails | Stage 2 (Project 02) |
| LlamaIndex | Data-centric agents and retrieval | Stage 3 (Project 04) |
| Pydantic AI | Typed inputs, outputs, and validation | Stage 2, as an optional comparison |
| CrewAI | Role-based agents and crew orchestration | Stage 4 (Project 05) |
| Microsoft Agent Framework | Agent and workflow orchestration | Stage 4 (Project 05) |
| Google Agent Development Kit (ADK) | Agent development and orchestration | Stage 4, as an optional comparison |

Multi-agent frameworks are not introduced before Stage 4, when the need for multi-agent orchestration has been established against a single-agent baseline.

Each comparison must be approved by the owner before implementation and must have a stated learning objective.

## 7. Framework Comparison Criteria

For each framework, evaluate:

| Criterion | Questions |
|---|---|
| 1. Agent execution model | How does control flow work? Who decides the next step? |
| 2. Tool integration and permissions | How are tools defined, validated, invoked and restricted? |
| 3. State and memory management | Where does state live, and how is memory scoped and retrieved? |
| 4. Workflow orchestration | How are sequencing, branching and cycles expressed? |
| 5. Human approval and interrupts | Can execution pause for approval and resume safely? |
| 6. Persistence and recovery | How are state persisted, failures retried and partial results recovered? |
| 7. Evaluation and observability | Can each step, tool call and decision be traced and evaluated? |
| 8. Testing and debugging | How easily can components be tested in isolation and failures diagnosed? |
| 9. Security and extensibility | How are untrusted inputs and permissions handled? How is the framework extended? |
| 10. Dependency and operational complexity | What does it add in dependencies, configuration, upgrades and conceptual overhead? |

Framework selection is an engineering decision based on requirements, not popularity. Findings are recorded as an Architecture Decision Record (ADR) or comparison report.

## 8. Comparative Exercise — Personal Research Assistant

The first comparative exercise implements a bounded **Personal Research Assistant** as part of Stage 1 (Project 01), using:

- Pure Python.
- LangChain.
- LangGraph.

The three implementations differ deliberately in scope, so that Project 01 remains manageable while still producing meaningful framework understanding:

| Implementation | Scope |
|---|---|
| 1. Pure Python | Full implementation of the Personal Research Assistant. |
| 2. LangChain | Reimplementation of the essential agent workflow, sufficient to understand its abstractions. |
| 3. LangGraph | Focused comparative implementation demonstrating graph execution, state and control flow. |

The difference in scope concerns depth and breadth of features, not the evaluation tasks: all three use the same tasks and evaluation dataset (Section 8.4). Detailed scope is finalised during Project 01 architecture design.

### 8.1 Task

Given a research question, the assistant plans the research, searches a local corpus of synthetic notes, reads relevant notes, reflects on whether the evidence is sufficient and produces a short answer that cites the notes it used. If the evidence is insufficient, it says so instead of producing an unsupported answer.

### 8.2 Research Source and Tools

- The initial research source is a **local corpus of synthetic notes**, following the local-first principle.
- No web-search API or other external service is used. Any external service requires explicit owner approval.
- Tools are deterministic so that differences in results come from the agent and framework, not the tools.
- The tool interface must be extensible so that external tools can be added later, with explicit owner approval.

Illustrative tool proposals:

- Search notes by query.
- Read a note by identifier.
- Record the final answer with citations.

These are illustrative proposals only, not approved requirements. Tool contracts, permissions and implementation scope are finalised during Project 01 architecture design.

No model provider has been selected. The choice between a local model and an owner-approved external API is a Project 01 architecture decision checkpoint (see `ROADMAP.md`, Project 01).

### 8.3 Controls

All three implementations use the same:

- Maximum iterations.
- Execution budget and timeouts.
- Stop conditions.
- Outcome categories: successful, partial, failed and inconclusive.

### 8.4 Evaluation

All three implementations use the same tasks and evaluation dataset:

- The same versioned set of research questions, including answerable, partially answerable and unanswerable cases.
- The same metrics: task success, output quality, citation correctness, completion criteria and reflection effectiveness.
- The same acceptance criteria.
- Recorded baseline results, failure analysis and known limitations.

The pure Python implementation (Project 01, M2) establishes the first measurable evaluation baseline. The LangChain and LangGraph implementations are compared against that baseline.

The evaluation must also meet the general requirements in [Engineering Standards](engineering-standards.md), Section 6.

### 8.5 Comparison

Compare the three implementations on:

- Agent execution model and control over execution.
- Architecture and implementation complexity.
- Tool integration and tool execution reliability.
- State management.
- Error recovery behaviour.
- Observability.
- Evaluation: task success and output quality against the shared dataset.
- Overall reliability.
- Latency and cost.
- Framework-specific limitations.

### 8.6 Deliverables

- A full pure Python implementation, an essential-workflow LangChain implementation and a focused LangGraph implementation, sharing the same tools, corpus and evaluation dataset.
- Evaluation results for each implementation.
- A comparison report using Sections 7 and 8.5.
- Documented architecture decisions, including a recommendation describing when each approach is appropriate.

## 9. Final Learning Outcome

The learner should be able to:

- Build a basic agent without a framework.
- Explain agent mechanics independently of any framework.
- Explain what common frameworks abstract away, and what that costs in control, transparency and complexity.
- Keep business logic separate from framework-specific code.
- Select an appropriate framework based on documented requirements and measured evidence.
- Identify when a custom implementation is preferable, and recognize when a framework is unnecessary.
- Design framework-independent evaluation, and compare frameworks using a consistent dataset and criteria.
- Explain framework trade-offs at an architecture review.

## Change History

| Version | Date | Status | Summary |
|---|---|---|---|
| 1.0 | 2026-12-09 | Approved | Initial framework learning guide. |
