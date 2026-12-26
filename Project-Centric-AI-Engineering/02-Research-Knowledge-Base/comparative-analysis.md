# Comparative Analysis — P0 Sources

## Status and method

This is a preliminary comparison of the five P0 sources. RN-2026-004 is abstract-level only; StateHarness was reviewed through an alphaXiv rendering and still requires primary-PDF confirmation. The comparison must not interpret provisional coverage as proof that a source omits a mechanism.

## Cross-source comparison

| Source | Dominant focus | Strongest pillar relationships | Authority relationship | Main limitation / caution |
|---|---|---|---|---|
| Anthropic Harness Design | Practical harness design for long-running application development | Task, Context, Change, Evidence | Role separation and sprint agreements, but no formal project Owner acceptance chain in the article | Practitioner report; model/task-specific; non-monotonic iterations and high case costs |
| AI Harness Engineering | Runtime substrate and trace-based evaluation | All five pillars are explicitly represented among eleven responsibilities | Explicit permission boundary and human intervention logging | Controlled small Node.js task; not broad production validation |
| StateHarness | Evolving project state and downstream consistency | State, Context, Change, Evidence | State records and decisions, but not a full project authorization/acceptance model in reviewed content | More work and increased regressions in one evaluation; cost accounting incomplete; primary PDF pending |
| UNU Agent Harness Governance | Harness as technical and policy governance object | Provisional: all five | Strong potential overlap through scoped permissions, approvals and institutional accountability | Abstract only; full report not reviewed |
| MemTrace | Provenance-aware memory and validity of historical evidence against repository state | Context, State, Change, Evidence | Evidence provenance is not equivalent to action authorization or acceptance authority | Benchmark/harness-specific; operational graph and binding overhead; reuse license pending |

## Cross-source findings

1. The five pillar labels are not, by themselves, a defensible novelty claim. AI Harness Engineering explicitly enumerates task specification, context selection, project memory, task state, observability, failure attribution, verification, permissions, entropy auditing and intervention recording.
2. Persistent project state is directly studied by StateHarness. A project-centric proposal must go beyond retaining hypotheses, decisions, repository relationships and unfinished work.
3. Evidence provenance and freshness are directly studied by MemTrace. A new contribution cannot simply claim to preserve evidence lineage or invalidate stale test results.
4. Harness governance, permissions and approval gates are already central to the UNU report's abstract. Its full text is a critical novelty review dependency.
5. Anthropic provides practical evidence that harness structure should adapt to model capability and task difficulty; more agents/iterations are not inherently better.
6. A possible differentiating direction remains the project-level governance contract connecting Owner authority, task authorization, authoritative baseline/state, controlled change, evidence sufficiency and explicit acceptance across multiple tasks and replaceable harnesses. This is a hypothesis, not a novelty finding.

## Open questions

- Does UNU formalize an authority/approval lifecycle that overlaps the proposed Authority Contract?
- Does AI Harness Engineering's permission boundary and intervention logger already provide a sufficient governance model for the proposed scope?
- Can Project-Centric AI Engineering define a cross-task state and acceptance model that is demonstrably distinct from StateHarness and MemTrace?
- What empirical case evidence from Dong Hong Video Engine supports the proposed project-level relationships?
- What overhead does the proposed governance add, and how does it affect cost per validated task?

## Current conclusion

The P0 literature has already covered a large part of the conceptual territory. The project must narrow its contribution from a list of components to a precise set of project-level relationships, lifecycle semantics and evidence-backed acceptance rules. No research-gap or novelty claim is approved at this stage.
