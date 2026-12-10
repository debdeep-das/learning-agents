# AgentPath — Product Direction and Learning Strategy

**Version:** 1.0

**Date:** 10 December 2026

**Status:** Approved

## Change History

| Version | Description |
|---|---|
| 0.1 | Initial product direction and learning strategy. |
| 0.2 | Clarified repository responsibilities, evaluation baselines, learning priorities, product maturity, security requirements and delivery sequencing. |
| 1.0 | Approved by the owner. |

---

## 1. Product Development Philosophy

AgentPath is both a learning vehicle and a useful working product. However, the two objectives have different priorities.

**Learning is the primary objective; a useful working product is the secondary objective. When the two conflict, learning takes precedence.**

Product work that does not materially contribute to the current learning objectives, or is not necessary to maintain a credible working solution, should be deferred.

Each agentic technique will first be studied and implemented as a controlled experiment against a simpler baseline. The product will retain the approach that demonstrates the best overall result against defined evaluation criteria, even when that approach is simpler.

A finding that a more sophisticated technique does not outperform a simpler approach is a successful learning outcome, not a failed project.

The product should remain reasonably useful, maintainable, testable and extensible throughout this process. Enterprise-level capabilities should be introduced only when justified by actual requirements or as a deliberately scoped learning exercise.

**Important distinction:**

- Learning objectives justify conducting experiments.
- Product requirements and demonstrated benefits justify retaining experimental techniques in AgentPath.

A technique must not become part of the product merely because implementing it provides a learning opportunity.

## 2. Product Maturity Objectives

AgentPath should evolve through three maturity levels.

### Level 1 — Credible Working Product (Initial Objective)

The initial product should:

- Solve its core use-case assessment and solution recommendation problem.
- Provide useful, explainable and evidence-backed recommendations.
- Assess traditional software, workflows, ML, LLMs, RAG, agentic and hybrid approaches.
- Recommend appropriate architecture and engineering practices.
- Support basic organisation-specific configuration for one organisation.
- Use versioned, structured organisation-rule files.
- Have a modular and extensible architecture.
- Include automated tests, error handling, security fundamentals and measurable quality.
- Maintain assessment history and decision traceability.
- Protect LLM-assisted assessment against prompt injection and untrusted input.
- Demonstrate measurable value against simpler assessment approaches, including a strong frontier-model prompt baseline.

**Level 1 exit criteria**

Level 1 will be considered achieved when:

1. A user can submit a problem or proposed solution through a structured intake.
2. AgentPath can assess the problem and produce a solution paradigm recommendation.
3. It can produce an engineering and architecture recommendation appropriate to the requirements.
4. It can evaluate applicable organisation rules and identify conflicts or gaps.
5. Its important findings include supporting evidence, rationale and limitations.
6. Its assessment process is reproducible using recorded requirements, assessment criteria, policy versions and model configuration.
7. A benchmark suite exists with reference outcomes and regression tests.
8. Its performance has been compared against a strong single-prompt frontier-model baseline.
9. It demonstrates useful, measurable improvements in at least one meaningful dimension, without unacceptable regression in other critical dimensions.
10. Core security, including prompt-injection handling, access controls and safe handling of untrusted inputs, has been tested.
11. It has documented limitations, known failure modes and operational requirements.
12. The product can be used end-to-end for its intended assessment scenarios without requiring manual intervention for every internal processing step.

Level 1 is the intended product maturity target by the end of Stage 5, subject to the learning and evaluation results.

If the evidence does not support a claim of improvement over the baseline, we must report that honestly rather than declare the product successful by default.

### Level 2 — Organisation-Ready Product (Future Evolution)

Potential capabilities include:

- Support for multiple organisations.
- Organisation administration UI.
- Advanced identity and permission management.
- Enterprise integrations.
- Sophisticated audit and governance workflows.
- Custom approval processes.
- Enhanced deployment and operational controls.
- Organisation-specific extensions and policy administration.

These capabilities should be introduced when justified by actual requirements.

### Level 3 — Enterprise-Grade Adoption (Long-Term Possibility)

Potential capabilities include:

- Advanced tenant isolation and administration.
- Enterprise-scale availability and resilience.
- Organisation-specific enforcement and extensions.
- Advanced operational, governance and support capabilities.
- Formal service management and operational assurance.

This is not the initial delivery objective.

**Architectural principle:** Level 1 should avoid decisions that unnecessarily prevent future evolution, but should not implement Level 2 or Level 3 prematurely.

## 3. Repository Strategy

Maintain two separate repositories.

| Repository | Responsibility |
|---|---|
| `learning-agents` | Learning programme, exercises, learning assessments, experiment write-ups, lessons learned and links to AgentPath experiments. |
| `agentpath` | Product source code, tests, experimental implementation code, benchmark data, reference outcomes, evaluation results, architecture and product documentation. |

AgentPath is an integrating product and should have its own development lifecycle.

The learning repository should document what was learned while building and evaluating AgentPath. It should link to relevant code, benchmark results and artefacts in the AgentPath repository rather than duplicate them.

**Repository independence requirements:**

- AgentPath must never import or depend on code from `learning-agents`.
- AgentPath must not require the learning repository to build, test or run.
- Learning documentation may reference AgentPath source files, commits, experiments and benchmark results.
- Shared engineering principles should be adopted by reference, not by introducing runtime dependencies between repositories.

### Working Agreement and Engineering Standards

AgentPath will adopt the applicable AI Working Agreement and Engineering Standards from `learning-agents` by reference.

The adopted documents must be pinned to explicit versions or commit identifiers.

Changes to the learning repository's standards must not silently change AgentPath's governing standards. Any update to AgentPath's adopted versions must be reviewed and explicitly accepted.

Repository creation or structural changes require explicit approval.

## 4. Learning Programme and Product Evolution

The six-project learning programme remains unchanged in structure. AgentPath evolves alongside it.

| Stage | Learning Programme | AgentPath Evolution |
|---|---|---|
| 1 | P01 — Personal Research Assistant | Refine the product charter. Manually assess AgentPath's own use case and document the solution recommendation as an ADR. |
| 2 | P02 — Tool Use and Orchestration; P03 — Agent Memory and State Management | Establish structured requirements intake, deterministic assessment logic, minimal organisation-policy configuration, an initial benchmark set and reference outcomes. |
| 3 | P04 — Agentic RAG | Introduce LLM-assisted assessment and knowledge retrieval for engineering standards, architecture guidance and organisational knowledge. |
| 4 | P05 — Multi-Agent Systems | Experiment with specialist reviewers and compare their performance against a single-reviewer approach. |
| 5 | P06 — Agent Evaluation and Reliability | Mature the evaluation harness and systematically improve AgentPath's assessment quality, reliability and robustness. |

### Workload and sequencing flexibility

The learning programme takes priority over AgentPath implementation work.

Stage 2 contains two learning projects and a meaningful AgentPath baseline implementation. This may become a heavy workload.

AgentPath implementation may therefore trail the learning programme by up to one stage where necessary.

This does not change the learning sequence or project objectives. It prevents product implementation pressure from compromising the primary learning objective.

The learning programme and product roadmap are related but not identical. Completing a learning project does not automatically justify adding its technology to AgentPath.

## 5. Project 01 — Personal Research Assistant

Project 01 will remain the Personal Research Assistant (PRA), not AgentPath.

The PRA provides a more controlled environment for learning agent fundamentals because:

- Research tasks can be clearly defined.
- Source retrieval can be independently checked.
- Citations can be evaluated against their supporting evidence.
- Claims can be compared with source material.
- Evaluation outcomes are easier to establish.

This allows agent loops, tool use, reflection and evaluation to be learned in a domain where correctness is more measurable.

The knowledge gained will subsequently be applied to AgentPath, where recommendation quality is a more complex evaluation problem.

## 6. Baseline-First Engineering and Experimentation Strategy

AgentPath must not begin with an assumption that agentic architecture is necessary.

The initial implementation should establish a conventional engineering baseline using:

- Structured requirements intake.
- Explicit assessment criteria.
- Deterministic validation and rules.
- Configurable assessment parameters.
- Structured findings and recommendations.
- Basic evidence and decision traceability.

### The essential comparison: Is AgentPath better than a strong LLM prompt?

AgentPath must be evaluated against a strong single-prompt baseline using a capable frontier model.

This is a standing baseline, not an optional experiment.

The baseline should use:

- The same underlying problem and requirements.
- The same available evidence and relevant context.
- A carefully designed prompt.
- Recorded model and version.
- Recorded prompt and configuration.
- Consistent evaluation criteria.

The comparison must establish whether AgentPath's structured assessment process adds measurable value beyond asking a strong model to perform the same task directly.

Potential areas of comparison include:

- Completeness of requirements analysis.
- Quality of solution paradigm recommendations.
- Architecture recommendation quality.
- Evidence coverage and traceability.
- Identification of risks and missing information.
- Consistency across repeated assessments.
- Adherence to organisation policies.
- Reproducibility and auditability.
- Latency and cost.

AgentPath must demonstrate why its additional structure, assessment logic and controls are valuable.

### Subsequent experiments

Agentic techniques should be introduced as controlled experiments.

Examples:

- Deterministic assessment versus LLM-assisted assessment.
- Strong single-prompt baseline versus structured LLM-assisted assessment.
- Single LLM reviewer versus specialist reviewers.
- Conventional retrieval versus agentic retrieval.
- Single-agent reasoning versus multi-agent collaboration.

Each experiment must define:

1. The problem being addressed.
2. The baseline implementation.
3. The proposed technique.
4. Evaluation criteria.
5. Test cases and reference outcomes.
6. Results and observed limitations.
7. Cost, latency and complexity implications.
8. A decision on whether the technique should be retained in the product.

A more sophisticated approach should only be adopted when it demonstrates sufficient product benefit.

A simpler solution winning an experiment is a valid and valuable engineering outcome.

### Experiment placement

- Stage 2: Establish the deterministic baseline and initial benchmark set.
- End of Stage 2 or beginning of Stage 3: Introduce LLM-assisted assessment and compare it against both deterministic assessment and the strong single-prompt baseline.
- Stage 3: Introduce retrieval where access to engineering and organisational knowledge justifies it.
- Stage 4: Compare specialist reviewers and multi-agent collaboration against simpler alternatives.
- Stage 5: Consolidate the experiments into a mature evaluation and regression framework.

## 7. Data, Ground Truth and Evaluation

Evaluation is a fundamental engineering capability, not a final-stage activity.

AgentPath's recommendation quality is inherently difficult to evaluate because multiple solutions may be technically defensible.

Therefore, evaluation must begin with the deterministic baseline rather than waiting until Stage 5.

### Initial evaluation foundations

Stage 2 must establish:

- Initial benchmark scenarios.
- Reference outcomes and expected findings.
- Explicit assessment criteria.
- Versioned requirements and policies.
- Representative test cases.
- Evidence provenance.
- Initial regression tests.

These provide the foundation against which subsequent LLM and agentic approaches can be compared.

### Evaluation evolution

The evaluation capability should progressively establish:

- Expanded benchmark scenarios.
- Human-reviewed assessment examples.
- False-positive and false-negative measurements.
- Repeatability and consistency measurements.
- Recommendation quality assessments.
- Evidence coverage and completeness.
- Policy adherence.
- Regression testing.
- Statistical analysis where appropriate.
- Cost, latency and reliability measurements.

The initial human reviewer and label adjudicator will be the product owner/learner. Single-reviewer labelling is a known limitation and must be recorded.

Where practical, ambiguous or high-impact reference outcomes should be independently reviewed in later stages. We must not represent single-reviewer labels as objective ground truth.

### Baseline comparison

Every significant improvement to AgentPath should be compared against:

1. The deterministic assessment baseline.
2. The strong single-prompt frontier-model baseline.
3. The previous best-performing AgentPath implementation.

This prevents more complex approaches from being adopted without demonstrated benefit.

### Evaluation failure analysis

Evaluation must distinguish between:

- Incorrect reasoning.
- Incomplete or ambiguous requirements.
- Missing evidence.
- Incorrect policy representation.
- Poor assessment criteria.
- Incorrect recommendations.
- Prompt-injection or adversarial input effects.
- Limitations in the reference outcomes themselves.

LLM-based evaluation should not be the sole measure of correctness.

## 8. Scope and Integration Discipline

External integrations and additional product capabilities should be introduced only when they address a genuine requirement or provide meaningful learning value.

Dataset discovery remains a possible future capability, but Kaggle will not be a mandatory initial integration.

Data-readiness assessment remains in scope. The platform can evaluate data availability, suitability, quality, accessibility and constraints without immediately depending on external dataset providers.

Generic organisation context and control remain part of the product vision.

### Organisation configuration maturity

- Level 1: One organisation, with versioned structured-rule files and basic deterministic policy evaluation.
- Level 2: Multiple organisations, administration UI, richer policy management and approval workflows.
- Level 3: Advanced enterprise-scale governance, integration and operational capabilities.

Their advanced enterprise implementation will be sequenced according to the maturity objectives.

## 9. Principal Engineer Development Objective

The learning programme should develop the ability to independently:

- Identify appropriate architectural paradigms.
- Compare deterministic, LLM-assisted and agentic approaches.
- Design robust agent and tool contracts.
- Manage state, memory and recovery.
- Design retrieval architectures.
- Evaluate agentic systems objectively.
- Engineer secure and reliable AI-enabled systems.
- Understand cost, latency, scalability and operational trade-offs.
- Defend architecture decisions and explain rejected alternatives.

Every major project should produce engineering artefacts such as architecture diagrams, ADRs, design decisions, evaluation results, threat assessments and technical documentation.

Security and threat assessments must explicitly consider:

- Prompt injection through user-submitted problem descriptions and other untrusted content.
- Malicious or misleading retrieved content.
- Unsafe tool outputs and external inputs.
- Sensitive information exposure.
- Unauthorised access and privilege escalation.
- Insecure handling of generated recommendations or artefacts.

The objective is not merely to build a functioning product. It is to develop the judgement and technical depth expected of a Principal Engineer.

## 10. Guiding Decision Rule

When considering a new technology, framework, agentic technique or product capability, apply two separate decisions.

### Decision A — Should we learn or experiment with it?

Ask:

1. Does it support a defined learning objective?
2. Will it help develop a skill or understanding that is part of the learning programme?
3. Can it be evaluated against a simpler baseline?
4. Can the experiment be bounded so that it does not compromise the primary learning programme?

If justified, conduct the experiment in the AgentPath repository and document the findings in the learning repository.

### Decision B — Should it become part of AgentPath?

Ask:

1. Does it address a genuine product requirement?
2. Does it demonstrate measurable benefit against the existing best baseline?
3. Is the benefit sufficient to justify its additional complexity, cost and operational burden?
4. Does it maintain or improve the product's reliability, security and maintainability?
5. Is it necessary now, or can it be deferred?

A learning objective alone is not sufficient justification for retaining a technique in the product.

If the capability does not address a genuine product need or demonstrate sufficient product value, it should remain an experiment rather than become part of AgentPath.

### Final principle

**Learn deeply, experiment rigorously, evaluate honestly, build a useful product and adopt complexity only when evidence justifies it.**

---

**Document status:** Approved v1.0. This document is the authoritative AgentPath product direction.
