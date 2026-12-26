---
article_id: ARTICLE-001
title: "Beyond Agent Harnesses: Why Reliable AI Engineering Must Be Project-Centric"
subtitle: "A Project-Level Engineering Governance Architecture for Context, State, Authority, Change, and Evidence"
author: "Dong Hong"
publication_target: "DEV.to"
document_type: "Technical Research & Architectural Position Paper"
status: "EDITORIAL_REVISION_REQUIRED"
research_cutoff: "2026-12-27"
canonical_source: "GitHub repository — Project-Centric AI Engineering"
---

# Beyond Agent Harnesses: Why Reliable AI Engineering Must Be Project-Centric

**A Project-Level Engineering Governance Architecture for Context, State, Authority, Change, and Evidence**  
**Author:** Dong Hong · Beyond Vibe Coding  
**Status:** Position Paper Draft — Governance Architecture Framing (`EDITORIAL_REVISION_REQUIRED`)

## Abstract

AI coding agents are increasingly capable of planning, editing repositories, invoking tools, inspecting outputs, and operating across extended sessions. Yet the reliability of an engineering project cannot be reduced to model capability or agent harness sophistication. A harness coordinates execution; it does not by itself establish project authority, authoritative project memory, or institutional acceptance.

This position paper frames **Project-Centric AI Engineering** as a **project-level engineering governance architecture**—distinct from a completed software framework, runtime SDK, or wire schema. It connects five concerns (**Task**, **Context**, **State**, **Change**, and **Evidence**) under cross-cutting **Authority**, asking how a project preserves baselines, bounds modifications, retains verifiable evidence, and treats acceptance as an explicit decision.

Central proposition: **An AI agent may execute the work, but the project must own the engineering process.**  
Architectural claim (provisional): **The unit of reliable AI engineering is not the conversation or the agent. It is the governed project.**

## 1. The Unit of Work Is Changing

Consider a familiar situation in AI-assisted development: an agent reports that all tests have passed, yet its changes have silently violated an earlier project constraint or overlooked a decision made in a previous session. The tests may be green, but the engineering outcome is not necessarily correct.

Traditional software engineering relies on durable artifacts—requirements, ADRs, version control, issue tracking, test suites, release gates, and review logs—to survive team turnover and pauses. Agentic workflows introduce a different operational unit: autonomous or semi-autonomous episodes that plan, edit, and call tools.

That raises a governance question that outlives any single run: *what remains authoritative when a session ends, a context is compacted, a model is upgraded, or a harness is replaced?* Conversations are ephemeral; agents are replaceable; harnesses are execution mechanisms. A project must retain identity, approved baselines, scope boundaries, and accountability.

## 2. What Existing Harness Research Already Tells Us

A disciplined position paper must separate inherited foundations from proposed framing:

- **Runtime substrates (Zhong & Zhu, `arXiv:2605.13357`, 2026-05-13):** Metadata and abstract confirm a harness framework with 11 responsibilities (task specification, context selection, tool registration, project memory, task state, observability, failure attribution, verification, permissions, entropy auditing, and intervention logging) and trace-based episode evaluation. Deeper component or result claims require full-paper verification.
- **Evolving project state (Zou et al., `arXiv:2610.17616`, StateHarness, submitted 2026-10-13):** The abstract describes tracking problems, hypotheses, findings, decisions, repository links, and unfinished work across long horizons, alongside trade-offs such as increased pass-to-pass regressions in reported evaluations. Findings remain scoped to that study's setup.
- **State-consistent memory (Xu et al., `arXiv:2610.04838`, MemTrace):** Metadata and abstract describe provenance-aware memory and checking historical evidence validity against current repository state. Full-text verification is required before citing benchmark numbers or comparative claims.
- **Adaptive harness design (Rajasekaran, Anthropic, 2026-03-24):** The official article documents generator/evaluator separation, sprint contracts, structured handoffs, runtime inspection, and pruning harness complexity as underlying models evolve.
- **Runtime governance (Liu, UNU, 2026-07-21):** The public abstract frames the harness as both runtime and governance object (scoped permissions, approval gates, recovery, and auditability). **Full-text verification pending.**

## 3. From Agent-Centric Execution to Project-Centric Governance

Agent-centric orchestration asks *what the agent should do next* and *whether it reported completion*. Project-centric governance adds project-level accountability questions:

- Which baseline and architectural decisions govern this task?
- Which sources are authoritative versus historical or superseded?
- What exact modifications are authorized, and what must remain untouched?
- What independent evidence justifies acceptance, and who holds approval rights?

## 4. Five Connected Pillars (Not Five Isolated Modules)

The five pillars are governance responsibilities with many-to-many relationships across the project—not standalone software components:

1. **Task:** Bounded objective, baseline reference, permitted scope, deliverables, acceptance criteria, and explicit stop conditions.
2. **Context:** Curated, provenance-tracked, current project knowledge—separating primary sources, approved decisions, hypotheses, and stale notes.
3. **State:** Externalized baseline, decisions, dependencies, blockers, and pending approvals that survive session resets and model swaps.
4. **Change:** Controlled modification tied to an authorizing contract, target baseline, diff provenance, rollback notes, and risk disclosures.
5. **Evidence:** Reproducible artifacts, revision bindings, freshness checks, review records, and explicit acceptance states (worker-reported is not Owner-accepted).

## 5. Authority Is Cross-Cutting

**Authority** is not a sixth peer pillar; it constrains all five pillars and separates two concepts often conflated in practice:

| Dimension | Runtime Permission | Project Authority |
| :--- | :--- | :--- |
| **Governs** | Technical capability | Authorized decision rights |
| **Defined by** | Tools, credentials, sandbox, runtime policy | Project governance and task contract |
| **Answers** | What can this actor do? | What may this actor do for this task? |
| **Example** | Worker can write to a repository branch. | Worker is authorized to modify only specified files and cannot approve its own work. |

Technical access does not imply project authorization. The project remains accountable for decisions; the agent remains an executor.

## 6. Controlled Lifecycle and Failure Handling

```mermaid
flowchart TB
    AUTH["CROSS-CUTTING AUTHORITY<br/>Decision rights · Scope · Escalation · Acceptance"]

    subgraph P["FIVE CONNECTED PROJECT PILLARS"]
        TASK["Task"]
        CTX["Context"]
        STATE["State"]
        CHG["Change"]
        EVID["Evidence"]
    end

    subgraph LC["CONTROLLED ENGINEERING LIFECYCLE"]
        L1["1. Authorize"]
        L2["2. Ground"]
        L3["3. Execute"]
        L4["4. Record"]
        L5["5. Verify"]
        L6{"6. Accept / Reject"}
        L7["7. Update Baseline"]
        Q["Quarantine / Revise / Rollback"]

        L1 --> L2
        L2 --> L3
        L3 --> L4
        L4 --> L5
        L5 --> L6
        L6 -->|Accept| L7
        L6 -->|Reject| Q
        Q -->|Re-authorized work only| L1
    end

    AUTH -.-> TASK
    AUTH -.-> CTX
    AUTH -.-> STATE
    AUTH -.-> CHG
    AUTH -.-> EVID
    AUTH -.-> L1
    AUTH -.-> L6

    TASK --- L1
    TASK --- L2
    TASK --- L6
    CTX --- L1
    CTX --- L2
    CTX --- L3
    STATE --- L1
    STATE --- L2
    STATE --- L4
    STATE --- L7
    CHG --- L3
    CHG --- L4
    CHG --- Q
    EVID --- L1
    EVID --- L4
    EVID --- L5
    EVID --- L6
```

Acceptance criteria and evidence expectations are bound at Authorize, not bolted on at Verify. Rejected outcomes must enter quarantine, revision, or rollback handling rather than silently advancing the project baseline. Any subsequent execution requires the appropriate authorization.

Edges between pillars and lifecycle stages represent conceptual governance relationships—not exclusive mappings or a deployed runtime workflow.

## 7. Contribution Boundaries and Non-Claims

| Category | Current Position in Article 01 | Scope Boundary & Verification Requirement |
|---|---|---|
| **INHERITED** | Task decomposition, structured handoffs, context and memory management, persistent state, trace-based evaluation, permissions, and human oversight. | Grounded in prior harness, memory, governance, and software engineering literature. Not claimed as novel. |
| **SYNTHESIZED** | Project-level integration of task authorization, authoritative context, state transitions, controlled change, and evidence-based acceptance. | Conceptual integration of existing mechanisms. Requires a full comparative literature audit before making uniqueness claims. |
| **PROPOSED** | Cross-cutting project Authority, the governance lifecycle, the distinction between runtime permission and project authority, and project-owned baseline continuity. | Provisional architectural positioning. Schemas, APIs, runtime enforcement, and transition specifications are deferred to follow-up artifacts. |
| **VALIDATED** | No general architecture-level validation is claimed in this paper. | Requires repository audits, controlled evaluations, reproducible evidence, and independent review. |
| **EPISTEMIC STATUS** | The paper advances conceptual and architectural propositions, not empirically established universal laws. | Each claim must be classified by source support, analytical inference, proposal status, or empirical validation. |

## 8. Research Questions and Candidate Metrics

**RQ1 (Project Governance):** Which mechanisms preserve authority, authoritative knowledge, and baselines across long-running AI-assisted work?

**RQ2 (Trustworthy Change):** How do authorization, execution, state transitions, and independent verification form an auditable chain?

**RQ3 (Practical Adaptability):** How does governance scale across models, harnesses, risk tiers, and budgets without excessive overhead?

Candidate measures (provisional): acceptance against contract, unauthorized-scope incidents, state-reconstruction accuracy, evidence freshness, regression rate, recovery effort, human intervention rate, and cost per validated task.

## 9. Illustrative Case Framing: Dong Hong Video Engine

**Scope note:** This section illustrates governance boundaries conceptually; verified repository audits, commits, and runtime metrics remain to be documented before any empirical claim.

In a multi-constraint engineering project such as Dong Hong Video Engine (identity preservation, motion constraints, runtime verification), separating analysis authorization from implementation/render authorization can help prevent unapproved baseline drift. Worker completion reports remain distinct from source inspection, deterministic checks, and Owner acceptance.

## 10. Governance Must Earn Its Overhead

Optimize for cost per validated task, not ceremony. Low-risk edits justify lightweight contracts and deterministic checks; high-risk or irreversible changes warrant stricter authority gates, independent verification, and explicit human sign-off.

## 11. Open Questions, Epistemic Status, and Next Steps

**Epistemic boundary:** This document states conceptual propositions and architectural hypotheses—not empirical validation or a deployed governance runtime.

Next steps:

1. Complete full-text verification of the UNU report (**full-text verification pending**) and cross-check overlap against `arXiv:2605.13357`, `arXiv:2610.17616`, and `arXiv:2610.04838`.
2. Formalize contracts, schemas, lifecycle transitions, authority rules, and enforcement specifications in `04-Architecture-Formalization/`.
3. Audit actual Dong Hong Video Engine repository records and run controlled evaluations before making empirical claims or proceeding to external publication.

## Conclusion

Harnesses improve execution; memory aids continuity; evaluation increases visibility. None of them replace a governed project that owns its baseline, boundaries, evidence, and acceptance.

**An AI agent may execute the work. The project must own the engineering process.**

## References

1. Rajasekaran, P. (2026, March 24). *Harness design for long-running application development*. Anthropic. https://www.anthropic.com/research/harness-design-long-running-apps
2. Zhong, H., & Zhu, S. (2026). *AI Harness Engineering: A Runtime Substrate for Foundation-Model Software Agents*. arXiv:2605.13357. https://arxiv.org/abs/2605.13357
3. Zou, C., Zhou, Y., Luo, X., & Zhang, X. (2026). *StateHarness: Maintaining Evolving Project State for Long-Horizon Coding Agents*. arXiv:2610.17616. https://arxiv.org/abs/2610.17616
4. Liu, J. A. (2026, July 21). *Engineering and Governing the Agent Harness: A Technology and Policy Framework for the Runtime Layer of Agentic AI*. United Nations University. https://unu.edu/publication/engineering-and-governing-agent-harness-technology-and-policy-framework-runtime-layer
5. Xu, H., Zhou, L., Jin, Z., Zhang, X., Tang, B., Li, Z., Zhou, X., & Zhang, J. (2026). *MemTrace: State-Consistent Memory for Long-Horizon Coding Agents*. arXiv:2610.04838. https://arxiv.org/abs/2610.04838

---

**Research status:** First draft for critical review. Not peer-reviewed, not empirically validated as an architecture, and not yet approved for external publication.

**Suggested canonical publication:** DEV.to  
**Research source of truth:** [Dong Hong — Project-Centric AI Engineering](https://github.com/donghp/beyond-vibe-coding/tree/main/Project-Centric-AI-Engineering)
