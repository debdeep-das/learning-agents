# Agentic AI Engineering — Learning Path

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

## 3. Learning Stages

### Stage 1 — Agent Fundamentals

**Related project:** Project 01 — Agentic Workflows

Learning objectives:

- Understand agentic workflows and how they differ from conventional LLM applications.
- Learn task decomposition and planning.
- Understand tool invocation and observation.
- Study feedback and reflection loops.
- Understand bounded autonomy.
- Define completion and termination conditions.

Practical capabilities:

- Design a single-agent workflow.
- Implement a basic tool interface.
- Control the execution loop.
- Evaluate task completion.

Learning status:

- [x] Andrew Ng Agentic AI course — Module 1: Introduction to Agentic Workflows
- [x] Supplementary assessment
- [ ] Implement a bounded single-agent workflow
- [ ] Evaluate workflow reliability

### Stage 2 — Agent Execution and State Management

**Related projects:** Project 02 — Tool Use and Orchestration; Project 03 — Agent Memory and State Management

Learning objectives:

- Understand function and tool calling.
- Study orchestration patterns.
- Learn execution state and lifecycle management.
- Understand short-term and long-term memory.
- Study context management and persistence.
- Learn retry, timeout and recovery strategies.

Practical capabilities:

- Build reusable tool interfaces.
- Implement controlled tool execution.
- Maintain agent state across interactions.
- Recover from execution failures.
- Implement explicit permission boundaries.

### Stage 3 — Retrieval Intelligence

**Related project:** Project 04 — Agentic RAG

Learning objectives:

- Understand information retrieval fundamentals.
- Study document processing and chunking.
- Learn dense, sparse and hybrid retrieval.
- Understand query decomposition and rewriting.
- Study reranking and retrieval evaluation.
- Learn multi-hop retrieval and evidence synthesis.
- Understand provenance and citation.

Practical capabilities:

- Build a retrieval pipeline.
- Compare retrieval strategies.
- Implement evidence-based responses.
- Measure retrieval quality.
- Handle missing and inconclusive evidence.

### Stage 4 — Collaborative Agent Systems

**Related project:** Project 05 — Multi-Agent Systems

Learning objectives:

- Understand agent specialization.
- Study supervisor and worker patterns.
- Learn delegation and coordination.
- Understand shared state and communication.
- Study parallel execution.
- Understand multi-agent failure modes.
- Evaluate when multiple agents are justified.

Practical capabilities:

- Implement multiple specialized agents.
- Coordinate agent execution.
- Manage shared context.
- Compare single-agent and multi-agent approaches.

### Stage 5 — Production Engineering and Evaluation

**Related project:** Project 06 — Agent Evaluation and Reliability

Learning objectives:

- Understand deterministic and model-based evaluation.
- Study agent observability and tracing.
- Learn reliability and regression testing.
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

## 4. Learning Resources

Use a combination of structured learning and primary technical references.

Initial resources:

- DeepLearning.AI — Agentic AI course
- DeepLearning.AI — Relevant courses on LLM applications, retrieval and evaluation
- Official documentation for selected LLM providers and frameworks
- Research papers and technical articles relevant to each project's architecture
- Hands-on experiments within this repository

Additional
