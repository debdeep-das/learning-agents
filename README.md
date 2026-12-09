# learning-agents

A monorepo of small, independent projects for learning agentic AI and modern AI engineering practices: tool orchestration, memory, retrieval, multi-agent systems and evaluation.

Each project is meant to run on its own, locally, without needing any other project.

## Repository Layout

```text
learning-agents/
├── projects/      # Independent mini-projects, each with its own README, dependencies and tests
├── shared/        # Small reusable modules, extracted only once real reuse appears
├── docs/          # Common engineering and learning documentation
├── AI_WORKING_AGREEMENT.md
├── ROADMAP.md
└── README.md
```

`projects/` and `shared/` will be created as work begins.

## Core Principles

- **Local-first:** projects run on a local machine by default. Cloud infrastructure is optional and needs explicit approval.
- **Independent projects:** every project is self-contained and can be run on its own.
- **Deliberate reuse:** shared modules are extracted only once at least two projects need the same thing.
- **Bounded autonomy:** every agent has explicit tools, permissions, budgets and stop conditions.
- **Measured quality:** systems are judged on correctness, reliability, cost and recovery, not on whether their output sounds plausible.
- **Synthetic data only:** no confidential, proprietary or personal information.

## Documentation

| Document | Purpose |
| --- | --- |
| [AI Working Agreement](AI_WORKING_AGREEMENT.md) | How AI assistants work on this repository, and which decisions need human approval |
| [Architecture Principles](docs/architecture-principles.md) | Repository structure, dependency boundaries and design principles for agentic systems |
| [Roadmap](ROADMAP.md) | Planned projects and learning objectives |
| [Engineering Standards](docs/engineering-standards.md) | Engineering practices, including the authoritative AI evaluation requirements and Definition of Done |
| [Learning Path](docs/learning-path.md) | The five learning stages, learning levels and evidence of learning |
| [Framework Learning Guide](docs/framework-learning-guide.md) | Detailed reference for learning and comparing agent frameworks |

Governance and learning documents carry a version, status and change history. A status of *Draft — pending owner review* means the content has not yet been approved by the owner. A document's status changes to *Approved* only after the owner explicitly approves it. Approval of a document is not approval to begin implementation.

## Getting Started

Each project has its own setup instructions in `projects/<project-name>/README.md`.

## Status

Early setup. Governance, architecture and learning documents are in place, and no projects exist yet.
