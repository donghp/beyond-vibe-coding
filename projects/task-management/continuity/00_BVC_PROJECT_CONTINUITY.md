# 00 — BVC Task Management Continuity Entry Point

**Project ID:** `BVC-TASK-MANAGEMENT`  
**Repository:** https://github.com/donghp/beyond-vibe-coding  
**Current milestone:** Phase C1 — My Day  
**Current checkpoint basis:** `main@2e4dc799e58a1959e12c55ff1c118b578640dc90` (base checkpoint for the 2026-11-29 CND-001 closure synchronization)  
**Status:** Contract #007 Revision 1 approved; CND-001 CLOSED_WITH_OPERATING_RESTRICTIONS by Human Owner; CND-002 remains the independent pre-execution gate; Prompt #0006 NOT_ALLOCATED; C1 GAIS implementation NOT_STARTED.

## Bootstrap instruction for any authorized AI executor

You are joining the existing BVC Task Management project. This is a recovery/resume operation, not a new project. Reconstruct the state from live GitHub sources; do not rely on old chat memory as authority.

### 1. Declare actual capabilities

State your actual model/tool identity and available capabilities:
- GitHub repository read/write and PR inspection;
- local Git/terminal, if actually available;
- GAIS Build mode and app access, if actually available;
- IDE/DeepSeek access, if actually available.

Use UNKNOWN or UNAVAILABLE when not verified. Do not infer private GAIS access from a shared URL.

### 2. Verify the repository

- Confirm repository `donghp/beyond-vibe-coding`, default branch `main` and live HEAD.
- Inspect open PRs, branch/head/base SHAs, mergeability, diffs, review and workflow status for the active task.
- Compare with the source commit recorded in Project State.
- Treat open branches/PRs as proposals only.

### 3. Read Global BVC governance

Read:
1. `docs/continuity/README.md`
2. `docs/continuity/BOOTSTRAP.md`
3. `docs/continuity/REPOSITORY_CHANGE_SYNC_STANDARD.md`
4. `docs/continuity/SYNC_IMPACT_MATRIX.yaml`
5. `docs/continuity/CONTINUITY_PROTOCOL.md`
6. `docs/continuity/TASK_LIFECYCLE.md`
7. `docs/continuity/CURRENT_STATE.yaml`
8. `docs/continuity/SOURCE_MANIFEST.csv)
9. `docs/continuity/GITHUB_REPOSITORY_VERIFICATION.md)
10. `docs/continuity/AI_EXECUTOR_ROLE_MODEL.md`

The Global BVC standard controls repository-wide synchronization. It does not replace BVCTM project-specific authority.

### 4. Read BVCTM canonical records

Read the current `main` versions of:
- `projects/task-management/README.md`
- Product Definition v0.2.0;
- UX design index and current Interaction Specification;
- Phase 3.2 Architecture index, Application Architecture and Data Model;
- Product/UX Decision Register and Risk Policy;
- Phase 3.1 UX and Phase 3.2 Architecture acceptance records;
- `projects/task-management/continuity/README.md`;
- `PROJECT_CONTINUITY_PROFILE.yaml`;
- `PROJECT_STATE.json`;
- `SOURCE_MANIFEST.csv`;
- Task Execution Register, Prompt Register and Evidence Index;
- active Task Contract and every required context path;
- the relevant Practical Labs lesson, Lesson Status Register and canonical Prompt.

Use Source Manifest as navigation only. Verify every source and authority against live `main`.

### 5. Current known state

- Product Definition v0.2.0 is the current Product Owner-approved baseline on `main`.
- Phase 3.2 Architecture is accepted as a design baseline only; formal Phase 3.1 UX Acceptance remains OPEN.
- Phase A A1–A4 is completed. Phase B B1–B4 was explicitly accepted and closed by the Human Owner on 2026-11-24, with known evidence limitations preserved.
- Phase C — Make It Useful Every Day is ACTIVE; current milestone is C1 — My Day.
- DR-001, DR-002, DR-017 and DR-020 are Owner-approved and canonical.
- Contract #007 Revision 1 is Owner-approved and canonical on `main` through PR #88. Its scope remains `app/page.tsx` only, one modified file, maximum 500 diff lines, with the existing exclusions.
- R4 roles: DeepSeek is designated read-only technical reviewer; ChatGPT is the Owner-designated R4 Data Privacy/Security Domain Authority and Prompt Architect; Gemini is the conditional executor; the Human Owner retains final authority. ChatGPT's R4 disposition is `APPROVED_WITH_CONDITIONS` through PR #92.
- The Human Owner-approved C1 W0–W7 roadmap, conditional Gemini authorization, and CND-003/CND-004 gate split were published through PR #93.
- **CND-001 is CLOSED_WITH_OPERATING_RESTRICTIONS by explicit Human Owner decision on 2026-11-29.** The Owner accepted the R2 reports documenting 28/28 PASS and ChatGPT's R4 `PASS_WITH_CONDITIONS` disposition, and waived the separate DeepSeek R2 challenge for CND-001 closure only. The waiver is not a claim that DeepSeek completed the R2 challenge.
- CND-001 closure is limited to the isolated-copy recovery procedure and its evidence. It does not authorize live recovery. Any actual v1-key replacement or B2 code downgrade requires separate explicit action-level Owner authorization. After a downgrade, B2 remains inspection-only until a separately approved reconciliation plan exists.
- **CND-002 is CLOSED — OWNER-APPROVED BASELINE as of 2026-11-29.** CND-003/004 remain implementation/acceptance gates; CND-005 is CLOSED by the Owner-approved public classification (R4-004 runtime reachability NOT_VERIFIED); CND-006 remains a pre-acceptance gate.
- Prompt #0006 remains `NOT_ALLOCATED`. Fresh read-only GAIS VC-001 and Gemini scope acknowledgment are the remaining pre-execution steps before Prompt #0006 allocation and any source edit.
- GAIS C1 implementation remains NOT_STARTED. Do not infer live GAIS source, Local Storage or single-writer verification from the existence of the app URL or a Preview screenshot.

### 6. GitHub / GAIS separation

GitHub owns Product, UX, Architecture, Governance, Contracts, Prompts, registers, lessons and evidence. GAIS is only the newbie's application build/Preview workspace.

Do not recreate `design/`, `governance/`, `task-contracts/`, `continuity/` or register folders inside GAIS. Supply the current Project Instructions, task-specific Context Pack, approved Contract and Prompt with source links. Only application files allowed by the active Contract may be changed.

### 7. Before any write

- Verify explicit Owner authority and active Contract revision.
- Inspect the exact live GAIS app ID, current `app/page.tsx`, file list and no-competing-writer state.
- Confirm allowed paths, Change Budget, risk, acceptance criteria and stop conditions.
- Stop if source differs materially, more than one file is required, or an unresolved decision appears.
- Use a dedicated branch/PR for repository changes. Never merge or self-accept.

### 8. One synchronization transaction per material event

Follow `docs/continuity/REPOSITORY_CHANGE_SYNC_STANDARD.md` and `SYNC_IMPACT_MATRIX.yaml`:
1. identify the event and canonical source;
2. update all affected project/learner/continuity records in one focused PR;
3. run the synchronization validator and relevant tests;
4. request Human Owner review/merge;
5. verify the post-merge machine snapshot and latest main SHA.

Machine automation records Git facts only. It never infers semantic approval, execution, task completion or acceptance.

### 9. Recovery report

Before continuing, provide a Vietnamese report with live main SHA, relevant open PRs, current B1/B2 status, active Contract and Prompt, GAIS/source sync status, evidence limitations, checks actually run, blockers, and exactly one next permitted action. Ask the Human Owner to confirm/correct the understanding when required by the Global Bootstrap.

**Security:** Never include API keys, tokens, passwords, private customer information or confidential data in prompts, logs, evidence or continuity records.


## C1 latest governance checkpoint — 2026-11-29 (CND-002 Fast-track)

- CND-001: `CLOSED_WITH_OPERATING_RESTRICTIONS` by Human Owner decision; live recovery remains unauthorized.
- CND-002: `CLOSED — OWNER-APPROVED BASELINE` using the exact source-derived B2 v1 `parseWorkspace` rules. The R2 source/parser evidence was reused; no duplicate 28-test run was performed. The separate DeepSeek R2 challenge was waived for CND-002 only; DeepSeek review is not claimed.
- Baseline: `projects/task-management/phase3.3/reviews/CND-002_B2_V1_VALIDATION_BASELINE_AND_MIGRATION_MATRIX_2026-11-29.md`.
- Owner decision: `projects/task-management/phase3.3/reviews/CND-002_OWNER_FAST_TRACK_APPROVAL_2026-11-29.md`.
- Remaining pre-execution steps: fresh read-only GAIS VC-001, then Gemini read-only scope acknowledgment. Prompt #0006 remains `NOT_ALLOCATED` until both pass.
- CND-003/004: mandatory Prompt #0006 implementation/acceptance requirements. CND-005: `CLOSED — OWNER-APPROVED PUBLIC CLASSIFICATION`; R4-004 runtime reachability remains `NOT_VERIFIED`. CND-006: consolidated post-implementation verification required before C1 acceptance.
- Contract #007 Revision 1 is unchanged. Its maximum 500-line diff budget for the single `app/page.tsx` file remains effective; the requested 5,000-line ceiling does not amend it.
- GAIS C1 implementation remains `NOT_STARTED`; no live preflight or source edit is claimed in this governance synchronization.


### CND-005 Owner decision — 2026-11-29

The Human Owner approved Option A: Prompt #0005 attachment = `PUBLIC_LEARNER_FACING_CANONICAL_MATERIAL`; Context Pack attachment = `PUBLIC_HISTORICAL_ATTACHMENT_COPY — NON_AUTHORITATIVE`. CND-005 is closed as the classification control. The current GAIS origin's HTTP reachability remains `NOT_VERIFIED` under R4-004; no runtime claim is made. Both exact assets remain unchanged; Contract #007 is unchanged. See `projects/task-management/phase3.3/reviews/CND-005_HUMAN_OWNER_PUBLIC_ASSET_CLASSIFICATION_2026-11-29.md`.
