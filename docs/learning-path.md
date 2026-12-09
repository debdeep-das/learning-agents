# Agentic AI Engineering — Learning Path

**Version:** 1.1

**Status:** Approved

**Last updated:** 2026-12-09

## 1. Purpose

This learning path defines the sequence of concepts, engineering capabilities and practical skills to develop while building the `learning-agents` portfolio.

The objective is to progress from understanding basic agentic workflows to designing, implementing and evaluating reliable agentic systems.

Learning will be driven by a combination of structured courses, technical reading, architecture exercises and hands-on implementation.

## 2. Learning Philosophy

- Understand concepts before selecting frameworks.
- Build small working systems before introducing complexity.
- Validate theoretical understanding through implementation.
- Study failure modes and limitations, not just successful demonstrations.
- Measure system behaviour wherever possible.
- Document engineering decisions and trade-offs.
- Use AI coding assistants as collaborators, not substitutes for engineering judgement.

The learning programme is cumulative. Each stage introduces concepts required by subsequent stages, and each project reuses and extends what earlier projects established.

## 3. Learning Stages

The programme has five learning stages covering six independent projects. Stage 2 covers two projects — Project 02 and Project 03 — because tool execution and state management are closely related execution concerns. The projects themselves remain separate.

| Stage | Project(s) |
|---|---|
| Stage 1 — Agent Fundamentals | Project 01 — Agentic Workflows |
| Stage 2 — Agent Execution and State Management | Project 02 — Tool Use and Orchestration; Project 03 — Agent Memory and State Management |
| Stage 3 — Retrieval Intelligence | Project 04 — Agentic RAG |
| Stage 4 — Collaborative Agent Systems | Project 05 — Multi-Agent Systems |
| Stage 5 — Production Engineering and Evaluation | Project 06 — Agent Evaluation and Reliability |

### Stage 1 — Agent Fundamentals

**Related project:** Project 01 — Agentic Workflows

Learning objectives:

- Understand agentic workflows and how they differ from conventional LLM applications.
- Understand LLM invocation, messages, context and message handling.
- Understand tool definitions and function calling.
- Learn task decomposition and planning.
- Understand tool invocation and observation.
- Study feedback and reflection loops.
- Understand bounded autonomy.
- Define completion and termination conditions.
- Understand what LangChain abstracts in model invocation, prompts, tools and the agent loop.
- Understand explicit graph-based orchestration with LangGraph: graph execution, state and control flow.
- Compare handcrafted and framework-based implementations.

Implementation scope:

The learning objectives above do not commit Project 01 to three equally large implementations. The implementation commitments are:

| Implementation | Scope |
|---|---|
| Pure Python | Full implementation of the Personal Research Assistant. |
| LangChain | Reimplementation of the essential agent workflow, sufficient to understand its abstractions. |
| LangGraph | Focused comparative implementation demonstrating graph execution, state and control flow. |

Tool contracts, permissions and detailed implementation scope are finalised during Project 01 architecture design. The Project 01 milestones and the model provider decision checkpoint are defined in `ROADMAP.md`, Project 01.

Practical capabilities:

- Design a single-agent workflow.
- Build an agent execution loop using pure Python.
- Implement a basic tool interface.
- Control the execution loop.
- Evaluate task completion.

Evaluation:

- Task success.
- Output quality.
- Completion criteria.
- Reflection effectiveness.

Learning status (levels are defined in Section 6.1):

Conceptual understanding:

- [x] Andrew Ng Agentic AI course — Module 1: Introduction to Agentic Workflows
- [x] Supplementary assessment

Implementation experience (Project 01 milestones):

- [ ] M1 — Understand and design the handcrafted agent
- [ ] M2 — Implement and evaluate the pure Python version (full implementation; establishes the first measurable evaluation baseline)
- [ ] M3 — Introduce LangChain and compare against the M2 baseline (essential agent workflow)
- [ ] M4 — Introduce a focused LangGraph implementation and compare against the M2 baseline
- [ ] M5 — Perform comparative evaluation and document findings (see [Framework Learning Guide](framework-learning-guide.md))

Demonstrated mastery:

- [ ] Stage 1 mastery evidence met (Section 6.3)

Completing Module 1 and its assessment is evidence of conceptual understanding only. It is not implementation experience or demonstrated mastery.

### Stage 2 — Agent Execution and State Management

**Related projects:** Project 02 — Tool Use and Orchestration; Project 03 — Agent Memory and State Management

#### Part A — Tool Execution and Orchestration (Project 02)

Learning objectives:

- Understand function and tool calling in depth.
- Define tool contracts with structured inputs and outputs.
- Study tool selection, routing and orchestration patterns.
- Learn retry, timeout, error-handling and recovery strategies.
- Understand idempotency and bounded execution.
- Apply human approval and permission boundaries.
- Compare framework-specific tool integration with handcrafted tool interfaces.

Practical capabilities:

- Build reusable tool interfaces.
- Implement controlled tool execution.
- Recover from execution failures.
- Implement explicit permission boundaries.

Evaluation:

- Tool-selection accuracy.
- Tool execution success rate.
- Retry effectiveness.
- Recovery and task completion.

#### Part B — Memory and State Management (Project 03)

Learning objectives:

- Distinguish conversation state from execution state.
- Learn execution state and lifecycle management.
- Understand short-term and long-term memory.
- Study context management.
- Learn persistence and checkpointing.
- Understand state recovery and consistency.
- Study memory retrieval and relevance.

Practical capabilities:

- Maintain agent state across interactions.
- Persist and restore agent state.
- Recover from interrupted execution.

Evaluation:

- Memory accuracy.
- Memory retrieval precision and recall.
- State consistency.
- Recovery correctness.

### Stage 3 — Retrieval Intelligence

**Related project:** Project 04 — Agentic RAG

Learning objectives:

- Understand information retrieval fundamentals.
- Study document ingestion, processing and chunking.
- Understand embeddings and retrieval.
- Learn dense, sparse, vector and hybrid retrieval.
- Understand query decomposition and rewriting.
- Study reranking and context construction.
- Learn multi-hop retrieval and evidence synthesis.
- Understand grounded generation, provenance and citation.

Practical capabilities:

- Build a retrieval pipeline.
- Compare retrieval strategies.
- Implement evidence-based responses.
- Measure retrieval quality.
- Handle missing and inconclusive evidence.

Evaluation:

- Context precision and recall.
- Retrieval relevance.
- Answer relevancy.
- Faithfulness and groundedness.
- End-to-end answer quality.

### Stage 4 — Collaborative Agent Systems

**Related project:** Project 05 — Multi-Agent Systems

Learning objectives:

- Understand agent specialization.
- Study supervisor and worker patterns.
- Learn delegation, handoffs and coordination.
- Understand shared state and communication.
- Study parallel execution.
- Understand multi-agent failure modes, failure isolation and recovery.
- Evaluate when multiple agents are justified.

Practical capabilities:

- Implement multiple specialized agents.
- Coordinate agent execution.
- Manage shared context.
- Compare single-agent and multi-agent approaches.

Evaluation:

- Delegation accuracy.
- Agent contribution.
- Coordination overhead.
- End-to-end task success.
- Reliability compared with a single-agent baseline.

### Stage 5 — Production Engineering and Evaluation

**Related project:** Project 06 — Agent Evaluation and Reliability

Learning objectives:

- Understand deterministic and model-based evaluation.
- Design and version evaluation datasets.
- Establish ground truth through human annotation.
- Use and calibrate LLM-as-a-judge.
- Apply statistical evaluation, including confidence intervals and significance.
- Learn reliability, regression and comparative testing.
- Distinguish offline evaluation from online evaluation and production monitoring.
- Study agent observability and tracing.
- Understand safety and governance controls.
- Measure latency, token usage and cost.
- Study performance optimization.
- Understand production deployment considerations.

Practical capabilities:

- Build evaluation datasets.
- Measure task success and tool-use accuracy.
- Implement tracing and structured logging.
- Detect regressions.
- Establish operational limits.
- Document reliability and cost trade-offs.

Evaluation:

- Evaluation architecture.
- Dataset management.
- LLM-as-a-judge calibration.
- Statistical analysis.
- Regression testing.
- Production evaluation and monitoring.

## 4. Framework Learning Progression

Frameworks are learned progressively, after the underlying mechanics are understood:

| Step | Primary stage |
|---|---|
| 1. Handcrafted agents using pure Python | Stage 1 |
| 2. LangChain | Stage 1, extended in Stages 2 and 3 |
| 3. LangGraph | Stage 1, extended in Stages 2 and 4 |
| 4. Selective exploration of alternative frameworks: OpenAI Agents SDK, CrewAI, Google Agent Development Kit (ADK), Microsoft Agent Framework, LlamaIndex and Pydantic AI | Stages 2–4 |
| 5. Framework comparison and architecture selection | Stage 5 and every project's design phase |

Multi-agent frameworks are not introduced before Stage 4, when the need for multi-agent orchestration has been established. Framework adoption requires an engineering justification and explicit owner approval; selection is based on requirements, not popularity.

Framework familiarity alone is not evidence of mastery. The learner must understand the abstractions and their trade-offs.

The [Framework Learning Guide](framework-learning-guide.md) is the detailed reference for the learning method, each framework, the comparison criteria and the comparative exercises.

## 5. Evaluation Progression Across Stages

Evaluation is not a standalone final-stage subject. It is introduced in Stage 1 and grows with each stage; Stage 5 makes advanced evaluation its primary focus.

| Evaluation level | Introduced in | Extended in |
|---|---|---|
| Task success and output quality | Stage 1 | All stages |
| Tool and execution evaluation | Stage 2 (Part A) | Stages 4 and 5 |
| Memory and state evaluation | Stage 2 (Part B) | Stage 3 |
| RAG evaluation | Stage 3 | Stage 5 |
| Multi-agent evaluation | Stage 4 | Stage 5 |
| Statistical and production evaluation | Stage 5 | All future projects |

Each stage's evaluation objectives are listed in Section 3. The required evaluation elements for every project, and the rules for LLM-as-a-judge, are defined in [Engineering Standards](engineering-standards.md), Section 6.

## 6. Learning Levels and Evidence of Learning

### 6.1 Learning Levels

Progress in each stage is tracked at three independent levels. Reaching one level does not imply the others.

| Level | Meaning | Typical evidence |
|---|---|---|
| Conceptual understanding | Can explain the concepts, their purpose and their trade-offs. | Course modules, technical reading, assessments, written explanations. |
| Implementation experience | Has built, tested and evaluated a working implementation. | Project milestones completed, with test and evaluation results. |
| Demonstrated mastery | Can justify design decisions with evidence and apply them to new problems. | The stage's mastery evidence in Section 6.3, reviewed by the owner. |

Course completion is evidence of conceptual understanding only. It is not implementation experience or demonstrated mastery.

### 6.2 Progress by Stage

| Stage | Conceptual understanding | Implementation experience | Demonstrated mastery |
|---|---|---|---|
| Stage 1 | Andrew Ng Module 1 and supplementary assessment complete; other Stage 1 topics not recorded | Not started | Not recorded |
| Stage 2 | Not recorded | Not started | Not recorded |
| Stage 3 | Not recorded | Not started | Not recorded |
| Stage 4 | Not recorded | Not started | Not recorded |
| Stage 5 | Not recorded | Not started | Not recorded |

*Not recorded* means there is insufficient evidence to record progress. Progress and mastery are never inferred; they are recorded only from evidence. *Not started* for implementation reflects that no project implementation exists yet.

### 6.3 Mastery Evidence by Stage

Completing a course or a working implementation is not, by itself, evidence of mastery. Each stage defines the evidence required to demonstrate it. Each stage's evidence is more demanding than the previous stage's.

#### Stage 1 — Agent Fundamentals

- Explain an agent execution loop without relying on framework terminology.
- Implement a bounded agent with deterministic tools.
- Explain what LangChain abstracts away.
- Explain when graph-based orchestration is useful.
- Evaluate task completion and output quality.

#### Stage 2 — Agent Execution and State Management

- Design a tool contract with validated structured inputs and outputs, and justify its error semantics.
- Demonstrate bounded retries and idempotent execution under injected tool failures.
- Enforce a permission boundary that requires human approval for a consequential action.
- Persist, interrupt and resume an agent run, and show that the recovered state is consistent.
- Explain the difference between conversation state, execution state and long-term memory, and when each is needed.
- Measure tool-selection accuracy, retry effectiveness and memory accuracy against a baseline.

#### Stage 3 — Retrieval Intelligence

- Justify chunking, embedding and retrieval choices with measured results rather than defaults.
- Compare at least two retrieval strategies (for example vector and hybrid) on the same dataset.
- Show that answers are grounded, with citations traceable to source passages.
- Handle missing and inconclusive evidence explicitly instead of producing unsupported answers.
- Separate retrieval failures from generation failures using component-level metrics.
- Measure context precision and recall, faithfulness and end-to-end answer quality.

#### Stage 4 — Collaborative Agent Systems

- Justify, with evidence, when a multi-agent design is preferable to a single agent or a deterministic workflow.
- Design delegation and handoff contracts with explicit ownership of shared state.
- Demonstrate failure isolation, so that one agent's failure does not corrupt the overall outcome.
- Measure delegation accuracy, each agent's contribution and coordination overhead.
- Compare end-to-end reliability, latency and cost against a single-agent baseline.
- Explain the trade-offs between the multi-agent frameworks compared.

#### Stage 5 — Production Engineering and Evaluation

- Design a repeatable evaluation pipeline.
- Defend metric selection and acceptance thresholds.
- Analyse failures and identify root causes.
- Compare model and framework versions.
- Explain production evaluation trade-offs.

## 7. Learning Resources

Use a combination of structured learning and primary technical references.

Initial resources:

- DeepLearning.AI — Agentic AI course
- DeepLearning.AI — Relevant courses on LLM applications, retrieval and evaluation
- Official documentation for selected LLM providers and frameworks
- Research papers and technical articles relevant to each project's architecture
- Hands-on experiments within this repository

## Change History

| Version | Date | Status | Summary |
|---|---|---|---|
| 1.0 | 2026-11-29 | Initial version | Initial five-stage learning path. |
| 1.1 | 2026-12-09 | Approved | Expanded the five stages with framework and evaluation content; split Stage 2 into Part A (Project 02) and Part B (Project 03). Added framework progression, evaluation progression, three learning levels and mastery evidence. Organised Stage 1 status by learning level and Project 01 milestones. Removed a stray trailing word. Recorded progress is unchanged. |
