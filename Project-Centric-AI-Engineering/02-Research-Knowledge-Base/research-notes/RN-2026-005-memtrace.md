---
note_id: RN-2026-005
source_id: SRC-2026-005
title: "MemTrace: State-Consistent Memory for Long-Horizon Coding Agents"
authors: ["Hongming Xu", "Le Zhou", "ZhongHe Jin", "Xiang Zhang", "Bo Tang", "Zhiyu Li", "Xuanhe Zhou", "Juncheng Zhang"]
publication_venue: "arXiv"
publication_date: "2026-10-04"
source_version: "arXiv:2610.04838; exact revision label to confirm"
doi: null
url: "https://arxiv.org/abs/2610.04838"
access_date: "2026-12-27"
source_status: SOURCE_VERIFIED
research_status: CONTENT_REVIEWED
license: "PENDING_VERIFICATION"
local_source: null
sha256: null
---

# Research Note — RN-2026-005

**Status:** Primary arXiv HTML full text reviewed. Complete authors and submission date confirmed from the arXiv record. Exact revision string and reuse license remain to be checked; no local PDF/hash is claimed.

## 1. Bibliographic Information
- Authors: Hongming Xu, Le Zhou, ZhongHe Jin, Xiang Zhang, Bo Tang, Zhiyu Li, Xuanhe Zhou, Juncheng Zhang.
- Title: *MemTrace: State-Consistent Memory for Long-Horizon Coding Agents*.
- arXiv:2610.04838; submitted 4 October 2026.
- Primary URL: https://arxiv.org/abs/2610.04838
- Project repository linked by the paper: https://github.com/Homy-Xu/MemTrace
- DOI: Not identified.
- Source type: Research preprint.
- Revision/license: exact revision and selected reuse license pending direct metadata verification.
- Local source/SHA-256: Not stored / NOT_AVAILABLE.

## 2. Research Problem
Long-horizon coding agents face two coupled problems: interaction histories exceed practical context budgets, and repository changes can invalidate previously recorded observations, tests or decisions. Retrieving old history is insufficient if the evidence no longer applies to the current repository/task state.

The paper frames this as a state-memory alignment problem: reconstruct current task progress and reuse only historical evidence that remains valid.

## 3. Main Concepts and Architecture
MemTrace introduces:
- **Memory Traces:** immutable records of completed execution history, bound to files, symbols, tests or other repository entities.
- **Memory Trace Graph (MTG):** records execution ordering and dependency, verification, correction and supersession relations.
- **Repository State Graph (RSG):** represents current repository files, symbols, tests and structural relationships.
- **Memory Anchors:** compact references retained when trace bodies are offloaded.
- **Trace-to-entity bindings:** connect historical records to evolving repository state.
- **Validated restoration:** checks whether candidate evidence remains applicable and has not been superseded before restoring it to working context.

If evidence is stale or unverifiable, the system requires current inspection or rerunning the relevant test rather than automatically reusing the historical result.

## 4. Methodology
The paper evaluates MemTrace on DeepSWE, SWE-EVO and SWE-Milestone using two harnesses: Codex CLI and mini-swe-agent. The reported backbone is deepseek-v4-flash-0731-high with a 200K context window. Baselines include native harness context handling, observation masking and RepoGraph (with RepoGraph evaluated only on Python tasks).

The paper reports benchmark-specific effectiveness metrics and wall-clock time, plus ablations and analyses of memory behavior, repository revisions and evidence invalidation.

## 5. Evidence and Findings
| Claim ID | Source-reported finding | Evidence location | Boundary |
|---|---|---|---|
| CLM-MEM-001 | MemTrace uses immutable Memory Traces, MTG/RSG relationships and compact Memory Anchors to recover current task state. | Sections 1 and 3 | Architecture described by authors. |
| CLM-MEM-002 | Historical evidence is restored only if relevant, aligned with current repository state and not superseded. | Section 3.3, Eq. 2 and Algorithm 1 | A method-level applicability rule; correctness depends on recorded bindings and checks. |
| CLM-MEM-003 | Under Codex CLI, DeepSWE pass@1 is 56.6% versus native 35.4%; SWE-EVO resolved rate 69.6% versus 47.8%; SWE-Milestone score 46.4% versus 28.6%. | Section 4.2, Table 2 | Reported benchmark settings; do not generalize to all agents/tasks. |
| CLM-MEM-004 | Under mini-swe-agent, MemTrace also leads the listed primary metrics, but SWE-EVO Apply is 93.5%, below the best baseline 97.8%. | Section 4.2, Table 2 | Performance varies by metric; not uniformly best on every metric. |
| CLM-MEM-005 | Ablations report complementary roles for persistent storage, structured execution memory and repository-state grounding. | Section 4.3 | Interpret according to specific ablation design. |
| CLM-MEM-006 | Historical traces can be invalidated as files evolve; the paper analyzes trace survival and evidence invalidation over long execution. | Appendix A.3/A.4, Tables 9–13 | Descriptive analysis; exposure is not identical to proof of harmful reuse. |

The headline percentage-point improvements are comparisons against the best fully evaluated baseline under the specified benchmark/harness, not universal gains. On SWE-EVO under Codex, the Fix Rate for MemTrace (70.6%) is slightly below Observation Masking (72.1%) even though Resolved Rate is higher. This distinction matters.

## 6. Limitations
- Results are tied to three benchmarks, two harnesses and the specified model backbone.
- RepoGraph is evaluated only on Python tasks, limiting direct comparability for some settings.
- Different baselines show strong harness sensitivity.
- Improvements on a primary completion metric do not imply superiority on every secondary metric.
- The approach requires trace schemas, repository bindings, graph maintenance and applicability checks; operational overhead and integration cost deserve scrutiny.
- The paper's own analysis shows historical traces can become invalid as repositories evolve; memory persistence alone is unsafe.
- The study does not establish project-level Owner authority or governance acceptance.

## 7. Relationship to Five Pillars
- **Task — Strong:** execution frontier, milestone state and unfinished work recovery.
- **Context — Very strong:** selective restoration within a context budget.
- **State — Very strong:** explicit task-state reconstruction tied to repository state.
- **Change — Strong:** revisions and corrections update the validity of historical traces.
- **Evidence — Very strong:** provenance-aware records, verification links, invalidation and supersession.

## 8. Relationship to Cross-cutting Authority
The paper focuses on evidence-valid memory and task-state recovery rather than authorization governance. It does not, in the reviewed sections, define who owns project decisions, who authorizes a change, or who accepts the result. Its trace provenance should not be mistaken for authority provenance: knowing where a fact came from does not establish that an action was authorized.

## 9. Contribution Assessment
### INHERIT
Immutable execution records; repository-bound evidence; dependency/verification/correction/supersession relations; selective context restoration; invalidation of stale evidence.

### SYNTHESIZE
Connect evidence freshness and repository state to project-level change records and acceptance decisions.

### EXTEND
Investigate a project-owned authority layer that determines which tasks/changes may proceed and which evidence is sufficient for acceptance. This must be differentiated from MemTrace's technical provenance and state alignment.

## 10. Potential Novelty Conflict
**Very high** for Context, State and Evidence. MemTrace directly formalizes provenance-aware memory, repository-state alignment, evidence validity, supersession and selective restoration.

Do not claim persistent memory, evidence provenance, state recovery or stale-evidence invalidation as novel. Any extension must specify a distinct project-governance relationship, not merely rename MemTrace concepts.

## 11. Research Assessment
- RQ1: relevant to authoritative project state, though not itself an authority framework.
- RQ2: highly relevant to traceability and evidence validity after changes.
- RQ3: relevant to long-horizon execution and context-budget trade-offs.
- Evidence quality: benchmark comparisons, ablations and detailed trace analysis.
- Confidence: high for the reported paper content; external generalization remains bounded.
- Next action: compare the full paper's formal state/provenance model with StateHarness and the proposed project-level evidence/acceptance chain.

## 12. Evidence References
| Evidence ID | Section | Page | Table/Figure | URL | Claim |
|---|---|---|---|---|---|
| EVD-MEM-001 | Introduction; Method | N/A (HTML) | Figures 1–3 | https://arxiv.org/abs/2610.04838 | CLM-MEM-001 |
| EVD-MEM-002 | Validated Restoration | N/A (HTML) | Eq. 2; Algorithm 1 | same | CLM-MEM-002 |
| EVD-MEM-003 | Main Results | N/A (HTML) | Table 2 | same | CLM-MEM-003 |
| EVD-MEM-004 | Main Results | N/A (HTML) | Table 2 | same | CLM-MEM-004 |
| EVD-MEM-005 | Analysis / Ablations | N/A (HTML) | Ablation tables | same | CLM-MEM-005 |
| EVD-MEM-006 | Appendix A.3–A.4 | N/A (HTML) | Tables 9–13 | same | CLM-MEM-006 |

No unsupported PDF page references are asserted.
