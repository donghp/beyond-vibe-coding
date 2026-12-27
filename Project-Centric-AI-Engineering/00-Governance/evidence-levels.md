# Evidence and Verification Status

Keep source-processing status, claim evidence strength, execution evidence, publication status, and research maturity separate. One label must never substitute for another.

## Source verification statuses

| Status | Meaning |
|---|---|
| SOURCE_VERIFIED | Bibliographic identity and originating source have been checked. |
| PDF_VERIFIED | Exact PDF file/version has been accessed and identified. |
| CONTENT_REVIEWED | Relevant source content has been read and reviewed. |
| CLAIM_EXTRACTED | One or more source claims have been tied to precise evidence locations. |
| PENDING_VERIFICATION | Required source or content verification remains outstanding. |
| SUPERSEDED | This source/version has been superseded; retain its historical record. |

A source can be SOURCE_VERIFIED without PDF_VERIFIED. A web article may be CONTENT_REVIEWED without a local PDF. SUPERSEDED is a lifecycle marker; retain the prior version's record.

## Claim evidence strength

- **DIRECT:** Explicit result, statement, table, or artifact in the source.
- **INDIRECT:** Interpretation supported by source material but not directly stated.
- **CONTEXTUAL:** Relevant background or framing, not evidence for the claim itself.
- **INFERENCE:** Reasoned interpretation by this research.
- **UNVERIFIED:** Insufficient source evidence.

## Execution and acceptance states

| State | Meaning |
|---|---|
| WORKER_REPORTED | Executor reports what it did and observed. |
| SOURCE_VERIFIED | Relevant source revision and changes have been independently inspected. |
| TEST_VERIFIED | Required tests or deterministic checks have run and are bound to the evaluated revision. |
| WINDOWS_VERIFIED | Relevant behavior has been checked in the target Windows environment, where applicable. |
| OWNER_ACCEPTED | Authorized project decision-maker has accepted the result. |

Record the exact commit/revision, command, environment, evidence artifact, reviewer, and decision. A transition is not implied by a worker's self-report.

## Research maturity

DISCOVERED → SOURCE_VERIFIED → CONTENT_REVIEWED → CLAIM_EXTRACTED → CROSS_SOURCE_REVIEWED → CASE_STUDY_SUPPORTED → EMPIRICALLY_VALIDATED → OWNER_ACCEPTED

These are maturity markers, not an automatic linear workflow. Publication status is tracked separately. A published article may contain conceptual proposals that have not been empirically validated.

## Publication status

- **DRAFT:** Not publicly released.
- **PUBLISHED:** A public article/page exists at a canonical URL.
- **SUPERSEDED:** Replaced by a later publication or version.

PUBLISHED does not imply peer review, source verification of every claim, empirical validation, or Owner acceptance.
