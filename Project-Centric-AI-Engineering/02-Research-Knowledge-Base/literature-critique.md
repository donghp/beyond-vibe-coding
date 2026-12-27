# Literature Critique

This file records methodological and conceptual critique across the literature. It distinguishes source findings from this project's interpretations and research proposals.

## Initial critique — Anthropic (2026-03-24)

- **Strength:** Gives concrete engineering details about context management, agent-role separation, evaluator calibration, and iterative simplification.
- **Strength:** Discusses cost, latency, and complexity trade-offs of a more elaborate harness.
- **Limitation:** Practitioner experiments do not establish broad generalizability.
- **Limitation:** The evaluator remains an LLM and is not equivalent to independent human acceptance.
- **Limitation:** The reviewed article does not formalize a complete project authority and durable acceptance model.
- **Open issue:** What metrics and controls determine when evaluator or context-management components are worth their operational cost?

## Cross-source critique — current P0 set

- **AI Harness Engineering:** Broad responsibility taxonomy and trace-evaluation framing create substantial overlap with the five-pillar vocabulary. The proposal must differentiate project-level relationships and decision authority, not merely rename runtime responsibilities.
- **StateHarness:** Directly addresses evolving project state and long-horizon continuity. The project's State contribution must define how state is bound to authorization, current baselines, concurrent changes, and acceptance.
- **MemTrace:** Directly addresses provenance-aware memory and validity of historical evidence against repository state. The project's Evidence contribution must not claim provenance or stale-evidence detection as novel.
- **UNU report:** The abstract indicates substantial overlap in scoped permissions, approval gates, recovery, and auditability. Full-text review is a priority before any novelty claim.
- **Anthropic:** Demonstrates that additional harness complexity is not inherently beneficial; the project's governance overhead must be justified against validated outcomes and task economics.

## ARTICLE-001 editorial synthesis

The published position paper adds proposed governance analysis of concurrency and baseline conflicts, evidence integrity/verifier trust, failure semantics for external side effects, and cost-oriented operational measures.

These are analytical proposals, not findings already validated by the P0 sources.

Open review questions:
- Does concurrency analysis add a project-level acceptance rule beyond repository-level state maintenance in StateHarness?
- Does verifier-trust analysis distinguish evidence provenance from the authority to accept a result?
- Does failure-semantics analysis separate reversible diffs, compensatable operations, and irreversible effects without promising universal recovery?
- Does the contextual mention of ITIL, TOGAF, SLSA, and NIST AI RMF remain appropriately modest until systematic comparison is complete?

Next actions: complete UNU full-text review, verify primary source versions, screen traditional governance sources, and audit actual project traces before assigning case-study or empirical-validation status.
