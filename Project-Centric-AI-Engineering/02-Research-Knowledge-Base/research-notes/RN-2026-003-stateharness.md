---
note_id: RN-2026-003
source_id: SRC-2026-003
title: "StateHarness: Maintaining Evolving Project State for Long-Horizon Coding Agents"
authors: ["Chuan Zou", "Yujun Zhou", "Xiaonan Luo", "Xiangliang Zhang"]
publication_venue: "arXiv"
publication_date: "2026-10-13"
source_version: "arXiv:2610.17616v1 (bibliographic record); verify latest arXiv revision"
doi: null
url: "https://arxiv.org/abs/2610.17616"
access_date: "2026-12-27"
source_status: SOURCE_VERIFIED
research_status: CONTENT_REVIEWED
license: "PENDING_VERIFICATION"
local_source: null
sha256: null
---

# Research Note — RN-2026-003

**Status:** Bibliographic record and full paper content reviewed through an accessible alphaXiv rendering of arXiv:2610.17616v1 and an indexed arXiv discovery record. Direct arXiv page/PDF retrieval was unavailable in this review. Treat page references as paper-internal page markers reported by the rendering, not as locally verified PDF page numbers. License remains pending.

## 1. Bibliographic Information
- Authors: Chuan Zou, Yujun Zhou, Xiaonan Luo, Xiangliang Zhang.
- Title: *StateHarness: Maintaining Evolving Project State for Long-Horizon Coding Agents*.
- arXiv:2610.17616v1; submitted 13 October 2026.
- Primary URL: https://arxiv.org/abs/2610.17616
- Accessible full-text rendering: https://www.alphaxiv.org/abs/2610.17616
- DOI: Not identified.
- Source type: Research preprint.
- Exact current revision and selected reuse license: pending direct primary-record verification.
- Local PDF/SHA-256: Not stored / NOT_AVAILABLE.

## 2. Research Problem
Long-horizon coding agents need an evolving representation of the project: current problem and hypothesis, findings and decisions, affected repository relationships, and unfinished work. When this information is scattered across interaction history, edits can become disconnected from downstream consequences and progress is difficult to resume.

The paper studies whether a runtime can preserve and refresh this project state without modifying model parameters.

## 3. Main Concepts and Architecture
StateHarness records:
- Current problem and hypothesis.
- Important findings and decisions.
- Relationships to callers, tests, documentation and configuration.
- Unfinished work and repeatedly failing procedures.

Runtime mechanisms prompt state updates, search for potentially affected artifacts before supported changes, and maintain a compact working brief. A separate diagnostic session may inspect task state and event history when behavioral signals suggest the working agent is missing important context.

The paper distinguishes this design from LongHorizon-Harness: StateHarness keeps one working agent's evolving understanding in persistent project records rather than using a manager, fresh-context executor and independent auditor.

## 4. Methodology
The paper reports three repository-level evaluations and case trajectories. Comparisons use Claude Sonnet 5 as the working model, with matched task inputs for Claude Code and StateHarness. Outcomes are determined by benchmark tests or external verifiers rather than agent self-report.

Reported evaluation settings include RefactorBench, Long-Horizon Terminal-Bench (LHTB) and ChainSWE. The paper also analyzes execution cost indicators and regression behavior. One LHTB task exceeded the execution budget and was excluded from the five-task mean reported in the comparison.

## 5. Evidence and Findings
| Claim ID | Source-reported finding | Evidence location | Boundary |
|---|---|---|---|
| CLM-STATE-001 | StateHarness persists hypotheses, decisions, repository relationships and unfinished work in editable project records. | Abstract; paper pp. 3–5 markers | Runtime design description. |
| CLM-STATE-002 | RefactorBench full-chain completion rose 29.4% to 35.3%; cleanup-check accuracy rose 87.0% to 95.4%. | Results, paper pp. 6–7 markers | 17 combined tasks; distinguish cleanup check from full-chain completion. |
| CLM-STATE-003 | LHTB mean reward was 0.576 versus 0.525 for LongHorizon-Harness over five evaluated tasks. | Results, paper pp. 6–7 markers | One additional task exceeded execution budget; performance varied by task. |
| CLM-STATE-004 | ChainSWE bug-fix rate rose 35.1% to 39.5%, while pass-to-pass regressions rose 16 to 23. | Results, paper pp. 7 and 19 markers | Improvement is accompanied by regression trade-off. |
| CLM-STATE-005 | RefactorBench recorded tokens rose 25.6K to 33.1K, tool calls 81 to 110, and elapsed time 383 to 529 seconds. | Results, paper pp. 8 and 19 markers | Diagnostic-session tokens not fully included; not total inference cost or compute-matched. |
| CLM-STATE-006 | The authors' illustrative sqlglot trajectory shows a full-suite check detecting a regression missed by a targeted test. | Case study, paper p. 9 marker | Single trajectory, not an aggregate effect estimate. |

The paper itself cautions that residual-debt counts are not method-independent and that retained evidence only helps when the agent follows through on it.

## 6. Limitations
- Comparisons are tied to Claude Sonnet 5 and the evaluated harnesses/tasks.
- StateHarness performs more recorded work in at least one reported comparison; diagnostic-session token costs are not fully included.
- The comparison is not compute-matched.
- The full configuration is compared with baselines; component-by-component ablation does not establish which individual mechanism causes the gains.
- ChainSWE shows increased pass-to-pass regressions despite a higher bug-fix rate.
- A recorded project state is not equivalent to correct execution or completed follow-through.
- Current review used an alphaXiv rendering because direct arXiv access failed; exact primary PDF/version/license still need confirmation.

## 7. Relationship to Five Pillars
- **Task — Strong:** current problem, hypothesis, unfinished work and task continuation.
- **Context — Strong:** compact working brief and selective reuse of recorded state.
- **State — Very strong:** central contribution; evolving project state is externalized and refreshed.
- **Change — Strong:** searches for affected callers/tests/docs/configuration and links edits to later consequences.
- **Evidence — Strong:** carries test outcomes and diagnostic evidence forward, but evidence validity and follow-through remain operational challenges.

## 8. Relationship to Cross-cutting Authority
The paper is primarily about state maintenance, not an Owner authorization framework. It records findings and decisions, but the reviewed content does not establish a project-level approval authority or a formal chain of permissions and acceptance. This is a scope observation, not a claim that StateHarness lacks runtime safety controls beyond those reviewed.

## 9. Contribution Assessment
### INHERIT
Persistent project state; explicit findings/decision records; affected-artifact discovery; compact working brief; diagnostic review; evidence-informed continuation.

### SYNTHESIZE
Link persistent state to task contracts, baseline identity, authorized changes and evidence freshness.

### EXTEND
Potentially define project-owned state transitions and bind state records to authorization and acceptance records. Do not claim persistent state or evidence-linked task continuation as novel.

## 10. Potential Novelty Conflict
**Very high for the State pillar.** StateHarness directly studies evolving project state, decisions, repository relationships, unfinished work and downstream verification. A Project-Centric contribution must not claim to originate persistent project state or affected-artifact awareness.

Potential distinction to test: project-level authority and cross-task governance semantics beyond a runtime state-maintenance mechanism.

## 11. Research Assessment
- RQ1: highly relevant to persistent project knowledge and state continuity.
- RQ2: relevant to change impact and regression awareness; not a full authorization-to-acceptance chain.
- RQ3: relevant to operational cost and regression trade-offs.
- Evidence quality: benchmark-based comparisons and case analysis, with scope and cost limitations.
- Confidence: moderate-high for reported results as represented in the reviewed rendering; primary PDF verification pending.
- Next action: obtain the exact arXiv PDF/version and license, then inspect the referenced sections/tables directly.

## 12. Evidence References
| Evidence ID | Section / locator | Page marker | Table/Figure | URL | Claim |
|---|---|---|---|---|---|
| EVD-STATE-001 | State records and working brief | p. 3–5 markers | Architecture diagram | https://www.alphaxiv.org/abs/2610.17616 | CLM-STATE-001 |
| EVD-STATE-002 | RefactorBench results | p. 6–7 markers | Results table | same | CLM-STATE-002 |
| EVD-STATE-003 | LHTB results | p. 6–7 markers | Results table | same | CLM-STATE-003 |
| EVD-STATE-004 | ChainSWE results | p. 7/19 markers | Results table | same | CLM-STATE-004 |
| EVD-STATE-005 | Execution-cost analysis | p. 8/19 markers | Cost table | same | CLM-STATE-005 |
| EVD-STATE-006 | sqlglot trajectory | p. 9 marker | Case-study figure | same | CLM-STATE-006 |

Page markers refer to the paper's own internal citations in the rendering and must be rechecked against the primary PDF.
