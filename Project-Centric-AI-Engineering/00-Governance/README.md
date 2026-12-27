# Governance

This directory defines the research program's scope, epistemic boundaries, evidence vocabulary, and proposed project-level governance principles.

| File | Purpose |
|---|---|
| research-charter.md | Research purpose, scope, non-scope, and principles |
| research-questions.md | Three research questions and inquiry guidance |
| evidence-levels.md | Separate source, claim, execution, and research-maturity states |
| non-claims-and-boundaries.md | Limits on novelty, validation, and scope claims |
| separation-of-knowledge.md | Source facts, research interpretation, and project proposals |

## Core governance invariants

1. **Authority:** Runtime Permission does not imply Project Authority.
2. **Fail-closed execution:** Effective actions must be permitted by both runtime controls and the current task's project authorization.
3. **Baseline integrity:** Candidate state does not become authoritative baseline state before acceptance.
4. **Independent evidence:** A worker report is not independent verification or Owner acceptance.
5. **Revision binding:** Verification evidence must identify the exact revision it evaluates.
6. **Concurrency:** A candidate based on a stale or conflicting baseline is not automatically eligible for acceptance.
7. **Failure handling:** Rework, re-authorization, defer, escalation, quarantine, rollback, and baseline promotion are distinct outcomes.
8. **Epistemic separation:** Publication, source review, claim extraction, empirical validation, and Owner acceptance are separate states.

These are research and design principles. They are not evidence that an integrated runtime enforcement mechanism has been deployed.
