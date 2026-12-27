# Comparative Analysis — P0 Sources

## Status and method

This is a preliminary comparison of the five P0 sources. RN-2026-004 is abstract-level only; StateHarness was reviewed through an alphaXiv rendering and still requires primary-PDF confirmation. The comparison must not interpret provisional coverage as proof that a source omits a mechanism.

## Cross-source comparison

| Source | Dominant focus | Strongest pillar relationships | Authority relationship | Main limitation / caution |
|---|---|---|---|---|
| Anthropic Harness Design | Practical harness design for long-running application development | Task, Context, Change, Evidence | Role separation and sprint agreements; no formal project Owner acceptance chain established in the reviewed article | Practitioner report; model/task-specific; iteration and cost trade-offs |
| AI Harness Engineering | Runtime substrate and trace-based evaluation | Responsibilities span all five pillar concerns | Explicit permission boundary and human intervention logging | Controlled small Node.js task; broad production generalization unproven |
| StateHarness | Evolving project state and downstream consistency | State, Context, Change, Evidence | State records and decisions; not a complete project authorization/acceptance model in reviewed content | Evaluation-specific regressions and cost trade-offs; primary PDF pending |
| UNU Agent Harness Governance | Harness as technical and policy governance object | Provisional: all five | Abstract discusses scoped permissions, approvals, recovery, and accountability | Abstract only; full report not reviewed |
| MemTrace | Provenance-aware memory and validity of historical evidence against repository state | Context, State, Change, Evidence | Evidence provenance is not equivalent to action authorization or acceptance authority | Benchmark/harness-specific; operational graph and binding overhead; reuse-license status remains as recorded in metadata |

## Cross-source findings

1. The five pillar labels are not, by themselves, a defensible novelty claim. AI Harness Engineering explicitly covers responsibilities spanning task specification, context selection, project memory, task state, observability, verification, permissions, and intervention recording.
2. Persistent project state is directly studied by StateHarness. A project-centric proposal must go beyond retaining hypotheses, decisions, repository relationships, and unfinished work.
3. Evidence provenance and freshness are directly studied by MemTrace. A new contribution cannot simply claim evidence lineage or stale-evidence invalidation as novel.
4. Harness governance, permissions, and approval gates are already central to the UNU report's abstract. Its full text is a critical novelty-review dependency.
5. Anthropic provides practitioner evidence that harness structure should adapt to model capability and task difficulty; more agents or iterations are not inherently better.
6. The possible differentiating direction remains a project-level governance contract connecting Owner authority, task authorization, authoritative baseline/state, controlled change, evidence sufficiency, and explicit acceptance across multiple tasks and replaceable harnesses. This is a hypothesis, not a novelty finding.
7. ARTICLE-001 also proposes project-level analysis of concurrency, verifier trust, and failure semantics. Those sections are not treated as validated mechanisms or unique contributions.

## Traditional governance relationship

ARTICLE-001 names ITIL change enablement, TOGAF, SLSA provenance, and NIST AI RMF as contextual prior art. No systematic mapping has yet been completed. Do not claim the proposed architecture supersedes or is distinct from these frameworks until their primary materials have been screened against explicit comparison criteria.

## Open questions

- Does UNU formalize an authority/approval lifecycle that overlaps the proposed Authority Contract?
- Does AI Harness Engineering's permission boundary and intervention logger already provide a sufficient governance model for the proposed scope?
- Can Project-Centric AI Engineering define a cross-task state and acceptance model demonstrably distinct from StateHarness and MemTrace?
- How should concurrent-task conflict resolution be authorized?
- What controls prevent verifier tampering or stale-revision acceptance?
- What failure semantics are required when a rejected task has produced external side effects?
- What empirical case evidence from Dong Hong Video Engine supports the proposed project-level relationships?
- What overhead does the proposed governance add, and how does it affect cost per validated task?
- Which established governance mechanisms already provide equivalent project-level guarantees?

## Current conclusion

The P0 literature has already covered a large part of the conceptual territory. The project must narrow its contribution from a list of components to precise project-level relationships, lifecycle semantics, authority boundaries, and evidence-based acceptance. This remains a hypothesis pending full comparative review and case-study evidence.
