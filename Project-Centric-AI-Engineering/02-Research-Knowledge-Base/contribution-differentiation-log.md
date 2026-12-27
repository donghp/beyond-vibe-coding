# Contribution Differentiation Log

This log separates inherited knowledge, synthesis, and possible extension. No item is classified as novel or empirically validated.

| Topic | INHERIT | SYNTHESIZE | EXTEND / PROPOSE | VALIDATION REQUIRED |
|---|---|---|---|---|
| Task | Task decomposition, contracts, acceptance criteria | Bind task contract to project authority and target baseline | Project-level authorization record and explicit stop/acceptance conditions | Compare with UNU full report and runtime responsibility models |
| Context | Context managers, handoffs, source retrieval, provenance-aware memory | Bind selected context to authoritative project sources and current state | Context provenance and freshness policy | Cross-source review and case study |
| Persistent state | StateHarness evolving state; harness task-state responsibilities | Relate state to approved tasks, decisions, and change records | Project-owned state transition model across tasks and concurrent work | Compare StateHarness; validate on real project history |
| Change control | Incremental implementation, controlled writes, recovery, and change governance | Connect authorized task to bounded change record and baseline delta | Cross-task change lifecycle with stop, escalation, re-authorization, and recovery gates | Compare UNU and traditional governance; case-study trace audit |
| Evidence | Harness traces, MemTrace provenance and stale-evidence validation, evaluator observations | Connect evidence to requirements, revision provenance, current baseline, and acceptance | Evidence sufficiency, verifier trust, and freshness rules for project acceptance | Compare P0 sources; deterministic case-study checks |
| Concurrency | Version control and distributed-systems coordination practices | Bind concurrent task acceptance to current baseline and conflict status | Baseline binding, conflict detection, revalidation, and authority-owned conflict resolution | Formalize semantics; evaluate concurrent task traces |
| Cross-cutting Authority | Permission boundaries, intervention logs, approval/least-privilege practices | Distinguish runtime permissions from project-level decision rights | Formal Owner authority contract spanning task, change, escalation, and acceptance | Full UNU review; security/governance critique |
| Failure semantics | Rollback, compensating action, idempotency, and recovery patterns | Link side-effect classification to task authorization and outcome handling | Distinguish rework, re-authorization, defer, escalation, and baseline promotion | Formalize lifecycle; test reversible and side-effecting scenarios |
| Measurement | Existing software-quality, evaluation, risk, and cost metrics | Relate quality and cost to accepted task outcomes | Candidate measures for contract acceptance, evidence freshness, and cost per validated task | Define denominators, sampling, measurement windows, and gaming controls |

## Current differentiation hypothesis

A possible contribution is not a new list of Task, Context, State, Change, and Evidence. It may be a project-level governance model that binds these concerns through explicit authority and lifecycle relationships across multiple tasks, agents, and harness implementations.

This remains a hypothesis. Before using terms such as novel, first, new architecture, or research gap, the project must:
1. Complete the UNU full-report review.
2. Compare AI Harness Engineering's responsibility and episode models in detail.
3. Compare StateHarness and MemTrace state/evidence semantics.
4. Complete a systematic contextual comparison with relevant ITIL, TOGAF, SLSA, and NIST AI RMF material.
5. Audit real Dong Hong Video Engine records for an end-to-end authorization-to-acceptance chain.
6. Identify measurable properties not already adequately addressed by existing systems.
7. Evaluate governance overhead against cost per validated task.

No empirical validation or Owner acceptance is implied by this log.
