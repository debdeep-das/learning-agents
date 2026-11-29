# Agentic AI Engineering — Learning Roadmap

## Purpose

Build a hands-on engineering portfolio demonstrating a deep understanding of agentic AI systems, their architecture, implementation, evaluation, reliability and production considerations.

Each project will be independently runnable and documented. The portfolio will evolve incrementally as concepts are learned and validated through implementation.

## Learning Principles

- Understand the underlying concepts before implementation.
- Prefer simple architectures and introduce complexity only when justified.
- Build and evaluate working systems rather than relying only on theoretical exercises.
- Apply deterministic engineering controls around probabilistic AI behaviour.
- Use synthetic data and protect credentials and sensitive information.
- Document architectural decisions and engineering trade-offs.
- Retain human ownership of architecture, security and final acceptance.

## Project Roadmap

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

Expected outcome: An evaluation framework capable of measuring agent performance, reliability, cost and operational behaviour.

## Execution Strategy

Projects will be developed incrementally.

Each project should include:

- Problem statement
- Learning objectives
- Requirements and scope
- Architecture and design decisions
- Implementation plan
- Tests and evaluation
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
