# BVC-TM-TC-007 Revision 1 — Human Owner Gate Split and Execution Authorization Record

**Record ID:** BVC-TM-TC-007-OWNER-AUTH-002  
**Recorded date:** 2026-11-25  
**Contract:** BVC-TM-TC-007, Revision 1 — APPROVED  
**R4 Domain Decision:** `APPROVED_WITH_CONDITIONS`, canonical through merged PR #92  
**Decision authority:** Human Owner / Product Owner  
**Implementation executor:** Gemini in Google AI Studio  
**Coordinator / Prompt Architect / R4 Domain Authority:** ChatGPT  
**Technical reviewer:** DeepSeek  
**Record status:** CANONICAL_ON_MAIN_VIA_MERGED_PR_93; CND-001 CLOSURE ADDENDUM PROPOSED IN THE 2026-11-29 SYNCHRONIZATION PR  
**GAIS execution:** NOT STARTED

---

## 1. Human Owner decisions recorded

The following explicit Human Owner decisions were given in the ChatGPT conversation on 2026-11-25:

1. **Execution Authorization:** “Tôi phê duyệt cấp phép cho Gemini thực thi Contract #007.”
2. **Execution roadmap:** approve the proposed C1 workflow W0–W7.
3. **CND-003 / CND-004 handling:** split these controls into implementation requirements and acceptance/verification gates; they are not separate pre-execution blockers once the pre-execution gates below are closed.
4. **Public static assets:** the Human Owner subsequently approved Option A on 2026-11-29. Prompt #0005 is classified as public learner-facing canonical material; the Context Pack attachment is a public historical copy and non-authoritative. The exact assets remain unchanged; current GAIS runtime reachability remains `NOT_VERIFIED` under R4-004.

This record publishes those decisions and defines their operational interpretation. It does not modify Contract #007 Revision 1.

## 2. Execution Authorization — exact scope and effect

The Human Owner has issued a separate action-level authorization for Gemini to execute **Contract #007 Revision 1 only**, within its exact approved scope.

The authorization is recorded as:

`HUMAN_OWNER_AUTHORIZATION_GRANTED_CONDITIONALLY`

It becomes executable only after all pre-execution conditions in Section 4 are closed and verified. It does not permit Gemini to begin editing immediately upon reading this record.

### Exact authorized boundary

- Target: existing Beginner GAIS application identified in Contract #007.
- Application ID: `ca589018-617d-4919-bbe2-6b9c588ccd85`.
- Allowed modified file: `app/page.tsx` only.
- Maximum changed files: 1.
- Maximum modified files: 1.
- Maximum diff: 500 total diff lines.
- Creates: 0.
- Deletes: 0.
- Binary changes: 0.
- No new dependencies, lockfiles, package changes, configuration, routes, CSS/shared component files, database, Supabase, Auth, RLS, APIs, external services, cloud synchronization, GitHub integration, deployment or unrelated features.
- Product/UI baseline: canonical BVC Task Management Product Definition, accepted architecture/design and UX/Interaction sources, and Owner-approved DR-001, DR-002, DR-017 and DR-020 on GitHub `main`.
- Learning requirement: explain the work to the newbie in Vietnamese before the copy-ready execution prompt, and explain the result and verification after execution.

No authority is granted to expand the Contract or alter another file. Any out-of-scope change requires STOP and a separate approved Contract.

## 3. Gate split approved by the Human Owner

The R4 Domain Review Decision remains `APPROVED_WITH_CONDITIONS`. The Human Owner approves the following operational split:

| Condition | New gate class | Must be satisfied | Execution effect |
|---|---|---|---|
| CND-001 — v2-preserving recovery procedure and isolated-copy test | **PRE-EXECUTION GATE** | Define and execute the copy-based recovery test; ChatGPT Domain Authority reviews evidence | Blocks Gemini from editing until PASS |
| CND-002 — exact B2 v1 validation baseline | **PRE-EXECUTION GATE** | Reconcile the accepted B2 `parseWorkspace` behavior and Context Pack into explicit migration validation cases | Blocks Gemini from editing until baseline is approved |
| CND-003 — truthful storage error UI | **IMPLEMENTATION + ACCEPTANCE GATE** | Include explicit error-vs-empty behavior and beginner-safe Vietnamese guidance in Prompt #0006; verify in Preview | Does not separately block prompt preparation after CND-001/002; must pass before C1 acceptance |
| CND-004 — safe migration failure semantics | **IMPLEMENTATION INVARIANT + ACCEPTANCE/VERIFICATION GATE** | Prompt and code must prohibit fallback from present invalid v2, automatic v2 deletion, v1 overwrite and success claims after failure; migration failure tests must verify behavior | Does not separately block the start of implementation after CND-001/002; any design/prompt that omits these invariants is rejected; must pass before C1 acceptance |
| CND-005 — public static Context Pack/Prompt assets | **CLOSED — OWNER-APPROVED CLASSIFICATION (2026-11-29)** | Prompt #0005: public learner-facing canonical material; Context Pack attachment: public historical copy, non-authoritative. Keep both exact files unchanged. Current runtime reachability remains NOT_VERIFIED under R4-004. | Classification decision recorded; no deletion/move/edit under Contract #007 |
| CND-006 — verification evidence | **POST-IMPLEMENTATION VERIFICATION + PRE-ACCEPTANCE GATE** | Collect actual VC evidence and mark any unexecuted test NOT_RUN / NOT_VERIFIED | Blocks C1 acceptance, not recovery planning |

### Meaning of “split”

CND-003 and CND-004 are not waived, deleted or downgraded. They become explicit instructions in the authorized implementation prompt, mandatory engineering invariants, and acceptance tests after implementation. They remain failure/acceptance blockers if the implementation does not satisfy them.

CND-004 is a design-time constraint as well as a test requirement: Gemini must know the safe behavior before writing code. The split only removes the requirement to prove the final implementation behavior before any implementation can begin.

## 4. Mandatory pre-execution gates

Gemini may not make a source change until all of the following are recorded as PASS:

### GATE-PRE-001 — CND-001 recovery test
- A complete synthetic/copy v2 workspace is created in an isolated test environment.
- A v1-compatible projection is produced without modifying the complete v2 copy.
- Every task ID/title and record count is compared.
- Every v2-only field remains in the preserved full v2 payload.
- The B2 v1 reader successfully reads the projection in an isolated test.
- Failure cases and evidence are recorded.
- No real user browser storage is overwritten or reset.
- ChatGPT reviews and accepts the evidence; any real-key replacement remains prohibited absent a later explicit Owner action.

### GATE-PRE-002 — CND-002 v1 baseline
- Read the exact accepted B2 `app/page.tsx`, `parseWorkspace`, B2 Context Pack and Prompt #0005.
- Record the accepted envelope and validation rules.
- Preserve compatibility for historical task IDs: non-empty unique strings as accepted by B2; do not impose a new UUID-only rule on historical task IDs.
- Record invalid/malformed/unsupported cases and expected stop behavior.
- ChatGPT approves the baseline for use in Prompt #0006.

### GATE-PRE-003 — authorization and live preflight
- This Owner authorization record is canonical on `main`.
- After GATE-PRE-001 and GATE-PRE-002 pass, perform a fresh, read-only Contract VC-001 preflight on the exact live GAIS app: verify app ID, read current `app/page.tsx`, record content fingerprint, inspect browser v1 storage read-only, ensure no dirty editor state and confirm single-writer.
- Compare the live source against the 2026-11-25 export; material unexplained differences require STOP and re-baselining.
- Gemini provides a read-only acknowledgment of the exact app, allowed file, file-count/diff budget and stop conditions. This acknowledgment must not edit source and is not Prompt #0006.
- Only after CND-001, CND-002, VC-001 and Gemini's read-only scope acknowledgment pass may ChatGPT allocate and issue Prompt #0006.

All three pre-execution gates are cumulative. The Human Owner's authorization is already given, but its effective use is conditional on these gates.

## 5. Implementation and acceptance requirements after authorization becomes effective

When Prompt #0006 is eventually issued, it must include:

- CND-003: distinct loading, storage-error, empty and data-present states. A storage error must never render the normal “No tasks yet” empty-state message. Explain in Vietnamese that the learner must not clear site data, reset storage or attempt manual repair; they should stop and ask for help.
- CND-004: exact safe migration sequence from Contract #007. Validate before write; write v2 once; read back and validate before activating; keep v1 unchanged; if a v2 key exists but is malformed/unsupported, STOP without v1 fallback; on parse/validation/write/read-back errors, stop mutations, preserve both keys as observed and do not claim success. Never automatically call `removeItem(v2)`, delete v2, overwrite v1 or silently clear data.
- Retain the no-insecure-fallback behavior when `crypto.randomUUID()` is unavailable; UI must clearly show the stopped state.
- Preserve the approved DR-005 disclosure and acknowledgement.
- Preserve the exact C1 section order and DR-020 placement.
- Keep all changes within `app/page.tsx` and the 500-line maximum.

CND-003/CND-004 close only after implementation evidence and relevant verification checks pass.

## 6. Public static assets — Owner-approved classification

The following exact assets were found in the 2026-11-25 GAIS export:

- `public/assets/aistudio/BVC_TM_P3.3_005_CONTEXT_PACK_V0.1_c77e9347.yaml` — `PUBLIC_HISTORICAL_ATTACHMENT_COPY — NON_AUTHORITATIVE`.
- `public/assets/aistudio/BVCTM_PROMPT_0005_PHASE_B2_SAVE_YOUR_TASK_f004d32b.md` — `PUBLIC_LEARNER_FACING_CANONICAL_MATERIAL`.

On 2026-11-29 the Human Owner approved Option A and accepted the reviewed project/governance content for the stated public learner-facing purpose. The bounded review found no live credentials, actual browser Local Storage contents, or real user task records; it is not a comprehensive security audit.

Handling:
- Preserve both exact files unchanged. This classification authorizes their intended public visibility; it does not itself establish that the current GAIS runtime serves either URL.
- Do not treat the Context Pack attachment as authoritative over the current canonical Context Pack on GitHub `main`.
- No edit, deletion, rename or move is authorized under Contract #007.
- Do not add credentials, private keys, live Local Storage data, actual user task data or unrelated confidential material.
- CHATGPT-R4-004 current-origin reachability remains `NOT_VERIFIED` until read-only HTTP evidence is recorded.

See `projects/task-management/phase3.3/reviews/CND-005_HUMAN_OWNER_PUBLIC_ASSET_CLASSIFICATION_2026-11-29.md`. This decision does not expand or change Contract #007 Revision 1.

## 7. Conditions for final acceptance

C1 cannot be accepted until:
- CND-003 and CND-004 implementation requirements are satisfied.
- Required VC-002 through VC-008 and VC-011 evidence is available; VC-001 preflight is recorded before edit; VC-009 R4 review and VC-010 recovery evidence are recorded.
- No task ID/title or record-count mismatch exists.
- Both original B2 tasks remain visible exactly once in Unscheduled.
- Diff scope is exactly one modified `app/page.tsx`, within 500 lines, with no forbidden changes.
- Build, lint and type checks are reported separately with actual outputs; do not infer lint pass from build.
- Preview behavior is observed, and Human Owner performs final acceptance (Evidence Level 4 for observed user behavior).

## 8. Authority separation

- Human Owner: issued the authorization and retains final governance and acceptance authority.
- ChatGPT: Prompt Architect, R4 Domain Authority, coordinator and evidence assessor.
- DeepSeek: read-only technical reviewer / challenger; no execution authority.
- Gemini: executor only after pre-execution gates pass and Prompt #0006 is issued.
- The prompt cannot expand the Contract or create new authority.

**This record does not itself start GAIS editing, allocate Prompt #0006, perform migration, or claim any test as PASS.**


## 9. CND-001 closure addendum — Human Owner decision 2026-11-29

The Human Owner approved closure of CND-001 with operating restrictions on 2026-11-29.

**Accepted basis:**
- CND-001 R2 recovery procedure/test report records 28/28 PASS in the isolated filesystem/VM harness.
- ChatGPT, as the Human Owner-designated R4 Data Privacy/Security Domain Authority, recorded `PASS_WITH_CONDITIONS`.
- The Human Owner accepted both as the basis for closing the CND-001 pre-execution gate.

**Explicit waiver:** The Human Owner waived the separate DeepSeek read-only challenge of the R2 evidence bundle for CND-001 closure only. This is an Owner-approved waiver, not a claim that DeepSeek completed the R2 challenge. Existing DeepSeek findings and their R2 reconciliation remain documented; the waiver does not waive any Contract #007 acceptance criterion or other gate.

**Gate effect:** CND-001 is `CLOSED_WITH_OPERATING_RESTRICTIONS`. CND-002 remains an independent pre-execution blocker. CND-003/004 remain implementation/acceptance gates, CND-005 is CLOSED by the 2026-11-29 Owner-approved classification decision; CHATGPT-R4-004 runtime reachability remains NOT_VERIFIED. CND-006 remains a pre-acceptance gate. Prompt #0006 remains `NOT_ALLOCATED`; no GAIS source edit is permitted until CND-002, fresh VC-001 and Gemini's scope acknowledgment are complete.

**Operating restrictions:** No live recovery is authorized. Preserve the complete v2 payload in Owner-controlled encrypted storage; preserve v1 separately; no automatic v2 deletion, v1 replacement or fallback; explicit action-level Owner authorization is required before any real v1-key replacement and B2 code downgrade; after downgrade B2 remains inspection-only until a separately approved reconciliation plan exists.

See [CND-001 Owner Closure Decision, 2026-11-29](../reviews/CND-001_OWNER_CLOSURE_DECISION_2026-11-29.md). Contract #007 Revision 1 remains unchanged.


## 10. CND-002 Fast-track closure addendum — Human Owner decision 2026-11-29

The Human Owner approved and closed CND-002 by approving the exact source-derived B2 v1 Validation Baseline and migration matrix:

`projects/task-management/phase3.3/reviews/CND-002_B2_V1_VALIDATION_BASELINE_AND_MIGRATION_MATRIX_2026-11-29.md`.

The Owner decision and Fast-track sequence are recorded at:

`projects/task-management/phase3.3/reviews/CND-002_OWNER_FAST_TRACK_APPROVAL_2026-11-29.md`.

**Exact baseline:** Follow the B2 source-extracted `parseWorkspace` behavior and accepted B2 Context Pack/Prompt #0005. `workspaceId` must match the B2 UUID pattern. Historical task IDs are non-empty unique strings and are not required to be UUIDs. Titles are non-empty and already trimmed. Top-level and `data` key sets, JSON types, empty unused arrays and empty `settings` are exact as stated in the baseline. Preserve `workspaceId`, every historical task ID/title and order; set legacy `status=todo` and `priority=normal`; omit `due_date` and `focus_date`.

**Evidence reuse:** CND-001 R2 source/parser provenance and test evidence are reused. No duplicate 28-test rerun was performed for CND-002; the new migration matrix is an expected-outcome specification, not a test execution report.

**Explicit waiver:** The Human Owner waived the separate DeepSeek R2 challenge for CND-002 only. This is not a claim that DeepSeek reviewed or approved the baseline. The CND-001 waiver remains separately scoped to CND-001. The waiver does not affect the planned post-implementation read-only technical challenge or any acceptance criteria.

**Gate effect at the time of the CND-002 decision:** CND-002 is `CLOSED — OWNER-APPROVED BASELINE`. CND-001 remains `CLOSED_WITH_OPERATING_RESTRICTIONS`. CND-003/004 remain mandatory Prompt #0006 implementation/acceptance requirements. CND-005 was still `HOLD` at that point; its later status is superseded by the Human Owner's CND-005 classification addendum in §11. CND-006 is consolidated post-implementation verification and remains a pre-acceptance gate.

**Fast-track effect:** W3/W4 administrative preparation may be combined. Fresh read-only VC-001 and Gemini's read-only scope acknowledgment remain mandatory. Only after both pass may Prompt #0006 be allocated/issued. Until then Prompt #0006 remains `NOT_ALLOCATED`, GAIS C1 implementation remains `NOT_STARTED`, and no source edit is permitted.

**Contract budget clarification:** Contract #007 Revision 1 remains unchanged and sets a maximum of 500 total diff lines for the single permitted `app/page.tsx` modification. The Owner's mention of 5,000 lines does not amend the unchanged Contract; the 500-line ceiling remains effective unless a separate approved Contract change authorizes otherwise.

No live GAIS VC-001, live Local Storage operation, migration, code downgrade, or source edit is claimed by this governance addendum.


## 11. CND-005 Public Asset Classification addendum — Human Owner decision 2026-11-29

The Human Owner approved Option A. The exact Prompt #0005 attachment is public learner-facing canonical material; the exact Context Pack attachment is a public historical, non-authoritative copy. The canonical Prompt and current Context Pack remain the versions on GitHub `main`. The reviewed copies contained no live credentials, actual browser Local Storage contents, or real user task records; this bounded review is not a comprehensive security audit.

**Gate effect:** CND-005 is `CLOSED — OWNER-APPROVED PUBLIC CLASSIFICATION`. This classification authorizes the stated intended visibility of the exact assets. It does not prove that the current GAIS origin serves them. CHATGPT-R4-004 runtime reachability remains `NOT_VERIFIED`; no HTTP GET/HEAD check was performed in this governance synchronization. Preserve the files unchanged; do not edit, rename, delete or move them under Contract #007. CND-006, VC-001, Gemini's read-only scope acknowledgment and Prompt #0006 allocation conditions remain unchanged.

See [CND-005 Owner Public Asset Classification](../reviews/CND-005_HUMAN_OWNER_PUBLIC_ASSET_CLASSIFICATION_2026-11-29.md).
