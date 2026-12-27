# Project-Centric AI Engineering

**Dong Hong · Beyond Vibe Coding**

*Researching reliable AI-assisted engineering through project-level governance.*

[LinkedIn](https://www.linkedin.com/in/donghp) · [GitHub](https://github.com/donghp/beyond-vibe-coding/) · [DEV.to](https://dev.to/donghp) · [Google Play Books](https://play.google.com/store/books/details?id=geQaEgAAQBAJ)

## Published research

**[Beyond Agent Harnesses: Why Reliable AI Engineering Must Be Project-Centric]( https://dev.to/donghp/beyond-agent-harnesses-why-reliable-ai-engineering-must-be-project-centric-5g38 )**

The English architectural position paper introduces a project-level governance model that connects five engineering concerns—**Task, Context, State, Change, and Evidence**—under cross-cutting **Authority**.

> An AI agent may execute the work, but the project must own the engineering process.

**Publication status:** Published on DEV.to.  
**Research status:** Conceptual architectural position; not a peer-reviewed or empirically validated universal framework.

## Working definition

**Project-Centric AI Engineering** is a proposed approach to governing AI-driven engineering change through persistent project knowledge, explicit project authority, controlled execution, traceable state transitions, and independently verifiable evidence across tasks, agents, models, and harnesses.

This is a project-level governance architecture, not a completed software framework, runtime SDK, wire schema, or deployed enforcement system.

## Five connected pillars

1. **Task** — bounded objectives, baseline, scope, contract, acceptance criteria, and stop conditions.
2. **Context** — authoritative knowledge, provenance, freshness, and relevance.
3. **State** — approved baseline, decisions, dependencies, candidate changes, blockers, and pending approvals.
4. **Change** — authorized, bounded, traceable modifications and recovery information.
5. **Evidence** — revision-bound artifacts, verification results, provenance, and acceptance records.

**Authority is cross-cutting, not a sixth pillar.** The five pillars are many-to-many governance concerns, not five sequential execution steps or isolated runtime modules.

## Core governance rules

- Runtime Permission does not imply Project Authority.
- Effective actions must satisfy both runtime permission and project authorization (fail-closed intersection).
- Candidate state is not authoritative baseline state.
- A worker report is not independent verification or project acceptance.
- Rework within scope is distinct from re-authorization after a scope, risk, or authority change.
- Non-accepted outcomes must not silently advance the baseline.
- Evidence must be bound to the exact revision being evaluated.
- Governance effort should be proportional to risk and optimized for cost per validated task.

## Controlled lifecycle

`Authorize → Ground → Execute → Record → Verify → Accept / Reject / Defer / Escalate → Update Baseline`

The authoritative baseline is updated only after acceptance. Non-accepted outcomes are routed through revision, quarantine, rollback, deferral, escalation, or re-authorization as appropriate.

## Research questions

- **RQ1 — Project Governance:** Which mechanisms preserve project authority, authoritative knowledge, and approved baselines across long-running and concurrent AI-assisted tasks?
- **RQ2 — Trustworthy Change:** How should authorization, execution, state transitions, evidence integrity, failure handling, and independent verification form an auditable change chain?
- **RQ3 — Practical Adaptability:** How can project-level governance adapt across models, harnesses, risk tiers, and budgets without unnecessary overhead?

## Repository map

| Directory | Purpose |
|---|---|
| [00 — Governance](00-Governance/README.md) | Charter, research questions, epistemic rules, scope, and non-claims |
| [01 — Source Library](01-Source-Library/README.md) | Bibliographic identity, source versions, provenance, and reading queue |
| [02 — Research Knowledge Base](02-Research-Knowledge-Base/README.md) | Research notes, claim/evidence registers, comparison, and critique |
| [03 — Case Study](03-Case-Study/README.md) | Evidence-led Dong Hong Video Engine case-study protocol |
| [04 — Architecture Formalization](04-Architecture-Formalization/README.md) | Candidate contracts, models, transitions, and enforcement requirements |
| [05 — Publication](05-Publication/README.md) | Published article record, historical drafts, figures, and publication metadata |

## Research boundaries and open verification

- The UNU agent-harness governance report remains at abstract-level review; full-text verification is pending.
- StateHarness primary-PDF/revision confirmation remains pending in the current source record.
- The article's references to ITIL, TOGAF, SLSA, and NIST AI RMF are contextual prior art, not a completed systematic comparison.
- Dong Hong Video Engine is an illustrative governance context, not a completed empirical case study.
- The article's proposed concurrency, verifier-trust, and failure-semantics controls are not claims of deployed or validated mechanisms.

## Research discipline

Preserve original-source integrity. Separate source facts, research interpretation, and project proposals. Do not claim novelty before comparative review. Distinguish `INHERITED`, `SYNTHESIZED`, `PROPOSED`, and `VALIDATED`. Never invent evidence locations, hashes, licenses, metrics, or test outcomes.

See [Evidence and Verification Status](00-Governance/evidence-levels.md), [Non-Claims and Boundaries](00-Governance/non-claims-and-boundaries.md), and [Changelog](CHANGELOG.md).
