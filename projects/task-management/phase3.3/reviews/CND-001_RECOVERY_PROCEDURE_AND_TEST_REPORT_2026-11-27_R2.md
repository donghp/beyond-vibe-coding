# BVC-TM-TC-007 — CND-001 Recovery Procedure and Isolated Test Report

**Revision:** 2  
**Date:** 2026-11-27  
**Contract:** BVC-TM-TC-007 Revision 1 — APPROVED  
**Condition:** CND-001 — v2-preserving code-downgrade/recovery procedure  
**Work package:** W1 — Recovery Engineering  
**Evidence level:** Level 3 (synthetic fixture, source-backed parser execution, integrity checks)  
**Disposition:** `TECHNICAL_TEST_PASS_28_OF_28; DEEPSEEK_REVIEW_AND_HUMAN_OWNER_APPROVAL_PENDING`

## 1. Executive result

The original isolated recovery test suite was independently re-run on 2026-11-27 using the complete evidence bundle, the Owner-supplied GAIS source export and its extracted `app/page.tsx`. The original 20 tests reproduced as 20 PASS / 0 FAIL.

Following the DeepSeek technical challenge, the harness and evidence were corrected:

- The synthetic v2 fixture and preserved full-v2 copy are now pre-existing input artefacts. The runner reads them and does not create or overwrite either file.
- REC-007 now describes only rejection by the Contract-derived v2 helper. It explicitly states that application-level no-fallback behavior is not tested by this harness.
- REC-014 now uses a child process that writes an isolated staging projection and then terminates with a controlled non-zero exit code at that checkpoint. The parent verifies that both v2 input files remain byte-identical. This remains a filesystem/VM harness test, not an actual browser or GAIS interruption test.
- Four negative tests were added against the exact extracted B2 `parseWorkspace` function: malformed JSON, missing task `id`, missing task `title`, and missing `workspaceId`. Four more Contract-derived v2 validator tests cover missing `status`, missing `title`, missing `settings.timezone`, and invalid `focus_date`.

**Revised test result: 28 PASS / 0 FAIL.**

The synthetic full-v2 source fixture and pre-existing preserved copy are both 1,482 bytes. Their SHA-256 is identical before and after the run:

`bf677b61925c52dff66a734cc046f9919fc4850606fbbf611bddd2bf9829fbd6`

This is a technical pass for the isolated test scope only. It does not prove actual GAIS rollback, a real Local Storage write, browser Preview recovery, or post-downgrade operation. CND-001 is not formally closed until DeepSeek's review is reconciled and the Human Owner explicitly approves the procedure and operating restriction.

## 2. Authority and source basis

The work follows:

- `projects/task-management/phase3.3/task-contracts/BVC-TM-P3.3-007_TASK_CONTRACT_V0.1.yaml`, especially `data_contract`, AC-011, VC-010 and `recovery.rollback`.
- `projects/task-management/phase3.3/execution/BVC-TM-TC-007_C1_EXECUTION_ROADMAP_2026-11-25.md`, W1 Recovery Engineering.
- Owner-supplied B2 GAIS Source Export dated 2026-11-25.
- Canonical B2 Prompt #0005 and B2 Context Pack.
- Phase 3.2 Data Model for task status and priority enums.

### Source fingerprints verified in this rerun

| Source | SHA-256 | Verification |
|---|---|---|
| GAIS source export ZIP | `0c12a7a4a835947b3cf67eb300a49bc8ab58e3861f9863d130cf09a8751378f7` | Recomputed and matched |
| Exported `app/page.tsx` | `4f926f8c9836c94505f71651871283f4299182fe181ecb432110d06c462ace5e` | Recomputed and matched |
| Exact parser/constants excerpt | `bc0cf15368692d4b5d2dca293360a22487ffe0c45b496c56613d49ebd27dd8bf` | Re-extracted and byte-compared |

The exact parser/constants excerpt is taken from `app/page.tsx` lines 5–7 and 30–95. The runner checks the full source SHA-256, re-extracts the source using its markers, and requires byte equality with `b2_parse_workspace_excerpt.ts` before it runs the parser tests.

The ZIP hash is recorded as Owner-supplied source-export provenance. A reviewer who is not given the ZIP can inspect the separately supplied full `app.page.tsx` and parser excerpt and verify their hashes/extraction, but cannot independently recompute the ZIP hash.

## 3. Exact B2 parser rules exercised

The actual source-extracted B2 `parseWorkspace` enforces:

1. The JSON root is an object with exactly `format`, `formatVersion`, `sourceMode`, `workspaceId`, and `data`.
2. `format` is `bvc-task-management-workspace`, `formatVersion` is `1`, and `sourceMode` is `browser`.
3. `workspaceId` is a UUID string.
4. `data` contains exactly `projects`, `tasks`, `checklistItems`, `settings`, and `appliedStarterKits`.
5. These collections are arrays; `settings` is an object. `projects`, `checklistItems`, and `appliedStarterKits` must be empty; `settings` must be empty.
6. Each task contains exactly `id` and `title`.
7. Task `id` must be a non-empty string and unique. Historical task IDs are not required to be UUIDs.
8. Task `title` must be a non-empty string with no leading/trailing whitespace.

The harness tests both positive and negative inputs against this extracted parser. It does not substitute a reimplementation for the B2 parser tests.

## 4. Synthetic v2 fixture and Contract field coverage

The synthetic v2 fixture contains six non-sensitive tasks and one workspace settings object.

| Contract #007 field | Contract rule | Fixture/test coverage |
|---|---|---|
| `workspaceId` | Required UUID | Present and preserved |
| `tasks[].id` | Required non-empty string; unique | Six values; includes a historical non-UUID ID |
| `tasks[].title` | Required, trimmed, non-empty | Six titles; negative variants tested |
| `tasks[].status` | Required; `todo`, `in_progress`, `done` | All three present |
| `tasks[].priority` | Required; `low`, `normal`, `high` | All three present |
| `tasks[].due_date` | Optional date-only | Both omitted and valid date values represented; invalid date tested |
| `tasks[].focus_date` | Optional date-only | Both omitted and valid date values represented |
| `settings.timezone` | Required valid IANA timezone | `Asia/Ho_Chi_Minh`; invalid timezone tested |

The fixture includes representative records with no dates, due date only, focus date only, both date fields, and completed status. The contract-derived fixture validator checks the required/optional fields and accepted enum values used by this synthetic test. It is not a production C1 parser and does not establish all future application behavior.

## 5. Corrected isolated recovery procedure — performed

1. Verify the source export ZIP and full B2 `app/page.tsx` SHA-256.
2. Extract the parser/constants source ranges and verify exact byte equality with the parser excerpt.
3. Read the pre-existing `synthetic_v2_workspace.json` and `preserved_full_v2_workspace.json`. The runner does not create or overwrite either file.
4. Compare the two input files byte-for-byte before testing. Stop if they differ.
5. Hash the source fixture and preserved copy before running any tests.
6. Validate the synthetic v2 data using the Contract-derived fixture validator.
7. Generate a v1-compatible projection in memory and write it only to the separate projection fixture path.
8. Pass the projection JSON to the exact source-extracted B2 `parseWorkspace` function inside a Node.js VM.
9. Compare `workspaceId`, task count, ordered IDs and ordered titles between the v2 source and projection.
10. Exercise invalid v2 conditions and exact B2 parser negative conditions.
11. Exercise a child-process interruption after writing an isolated staging projection. Verify the source and preserved v2 input files remain unchanged. This does not invoke or simulate browser Local Storage.
12. Recalculate source and preserved-copy SHA-256 and compare their bytes with the pre-test copies.
13. Record actual outcomes in `evidence/cnd001_test_results.json` and the CSV matrices.

## 6. Test cases and actual results

| Test ID | Test | Actual result |
|---|---|---|
| REC-001 | Synthetic v2 fixture contains all accepted status/priority values, both date fields, a legacy-like task and IANA timezone | PASS |
| REC-002 | Create v1-compatible projection without mutating v2 input | PASS |
| REC-003 | Exact B2 parser accepts the projection | PASS |
| REC-004 | Workspace ID, task IDs, titles, count and order match | PASS |
| REC-005 | Pre-existing full-v2 source and preserved copy remain byte-identical before/after | PASS |
| REC-006 | Malformed JSON rejected by v2 test helper | PASS |
| REC-007 | Unsupported `formatVersion` rejected by v2 helper; application fallback not tested | PASS |
| REC-008 | Missing required v2 task priority rejected | PASS |
| REC-009 | Duplicate v2 task IDs rejected | PASS |
| REC-010 | Empty or untrimmed v2 task title rejected | PASS |
| REC-011 | Invalid IANA timezone rejected | PASS |
| REC-012 | Invalid date-only value rejected | PASS |
| REC-013 | Exact B2 parser rejects untrimmed title in v1 projection | PASS |
| REC-014 | Child process exits abruptly after isolated staging write; source and preserved v2 remain unchanged | PASS |
| REC-015 | Injected projection failure leaves preserved v2 unchanged | PASS |
| REC-016 | Exact B2 parser rejects duplicate task IDs | PASS |
| REC-017 | Exact B2 parser rejects non-UUID workspaceId | PASS |
| REC-018 | Unsupported status rejected by v2 test helper | PASS |
| REC-019 | Unsupported priority rejected by v2 test helper | PASS |
| REC-020 | Exact B2 parser rejects empty historical task ID | PASS |
| REC-021 | Exact B2 parser rejects malformed JSON | PASS |
| REC-022 | Exact B2 parser rejects task missing `id` | PASS |
| REC-023 | Exact B2 parser rejects task missing `title` | PASS |
| REC-024 | Exact B2 parser rejects v1 envelope missing `workspaceId` | PASS |
| REC-025 | Contract-derived v2 validator rejects missing task `status` | PASS |
| REC-026 | Contract-derived v2 validator rejects missing task `title` | PASS |
| REC-027 | Contract-derived v2 validator rejects missing `settings.timezone` | PASS |
| REC-028 | Contract-derived v2 validator rejects invalid `focus_date` | PASS |

**Summary: 28 PASS / 0 FAIL.** See `evidence/cnd001_test_results.json` for full machine-readable output and `evidence/CND-001_FAILURE_CASE_MATRIX.csv` for the matrix.

### Test interpretation boundaries

- REC-007 tests only the Contract-derived v2 helper's rejection of an unsupported version. It does not exercise the C1 application's v2-first/no-fallback branch. That application-level invariant remains for CND-004 and post-implementation verification.
- REC-014 tests a controlled abrupt child-process exit after an isolated staging projection is written. It does not test an OS crash, actual browser storage, or a live recovery operation.
- The harness contains no browser Local Storage API call. REC-014's result is based on static source inspection of the runner and a filesystem-only execution path, not an observation of real Local Storage.
- The v2 validation helper is a Contract-derived fixture validator; it is not a C1 application implementation and does not test live migration code.

## 7. Integrity and comparison evidence

| Evidence | Value |
|---|---|
| Synthetic v2 task count | 6 |
| Projection task count | 6 |
| Workspace ID | `a6a63c5e-0d9f-4a39-93c1-4b74c5881c11` |
| Source fixture SHA-256 before | `bf677b61925c52dff66a734cc046f9919fc4850606fbbf611bddd2bf9829fbd6` |
| Preserved copy SHA-256 before | Same |
| Source fixture SHA-256 after | Same |
| Preserved copy SHA-256 after | Same |
| Full v2 byte length | 1,482 |
| v1 projection SHA-256 | `19dc197db1b43afad9fb0ef6684758988c90e975d4a4c3dedd802e4c1febd9b4` |
| Parser excerpt SHA-256 | `bc0cf15368692d4b5d2dca293360a22487ffe0c45b496c56613d49ebd27dd8bf` |

Both v2 JSON files are pre-existing evidence inputs. The test runner reads them and does not regenerate or overwrite them. It writes only the projection and test-results output; REC-014 also writes and removes a separate staging file within the isolated evidence workspace.

`SHA256SUMS.txt` is an integrity inventory, not a signed or authenticated manifest. A hash match detects accidental changes relative to a trusted copy, but it does not authenticate who created the inventory.

## 8. Future real-data recovery runbook — NOT EXECUTED / NOT AUTHORIZED

This procedure is for a future recovery incident only. The synthetic test does not authorize or execute any operation on the actual Beginner GAIS workspace.

### Phase 0 — Freeze and identify

1. Stop all task writes.
2. Close all other GAIS Preview/browser tabs, app windows and sessions that could write to this workspace. Stop any agent or process that could modify it.
3. Confirm a single-writer state manually with the Human Owner. The current application has no demonstrated distributed writer lock; if the operator cannot establish exclusivity, stop.
4. Record the exact GAIS application ID, current C1 source fingerprint, target B2 source fingerprint, incident reason and timestamp.

### Phase 1 — Preserve current data

5. Read the exact raw value of `bvc-task-management:workspace:v2` without changing it.
6. Before copying real data, the Human Owner must select and approve the exact private destination and access controls. Use an Owner-controlled encrypted private location; do not store real task payloads in GitHub, public PRs, public Prompt assets or the synthetic evidence bundle. Record the destination identifier and access owner in restricted operational notes, not the payload itself.
7. Copy the complete raw v2 value byte-for-byte to that location. Compute source and copy SHA-256 and byte length; require exact equality before proceeding.
8. Separately preserve the current raw v1 value. Do not assume the historical v1 key is a current backup.
9. Keep the original v2 key untouched. Never delete it as part of automatic rollback.

### Phase 2 — Validate and project

10. Validate the complete v2 envelope and every task. Reject malformed/unsupported v2, duplicate IDs, invalid titles, invalid status/priority, invalid date-only fields or invalid IANA timezone. A present-but-invalid v2 is a hard stop; never fall back to stale v1.
11. Generate the v1 projection from the preserved v2 copy, not by editing the source payload. Retain the workspace ID and every ordered task ID/title. Construct the exact B2 v1 envelope and empty collections/settings.
12. Run the exact accepted B2 parser against the projection in an isolated harness. Do not test by writing to the live v1 key.
13. Compare workspace ID, task count/order, task IDs and titles. Verify the complete v2 raw copy and all v2-only fields remain available and unchanged.
14. If any check fails, stop. Do not replace v1, delete v2 or claim recovery success.

### Phase 3 — Approval and controlled activation

15. Submit source fingerprints, byte lengths, raw-value hashes (not private payload), parser results, projection comparison and the proposed exact activation steps to the Human Owner and designated Data Privacy/Security Domain Authority.
16. The exact v1-key write method, target origin, browser profile, operator, command/action and read-back method must be written down and reviewed before activation. No generic DevTools command or manual edit is pre-authorized by this report.
17. Obtain a separate explicit Human Owner authorization naming both actions: (a) replace the v1 key with the validated projection and (b) downgrade the app code to the known B2 source. If either action is not explicitly authorized, stop.
18. Only after approval, execute the reviewed method. Preserve the original v1 value separately; write only the exact approved projection to the v1 key; do not delete or mutate v2. Read the v1 key back and verify byte hash plus B2 parser acceptance.
19. Open the downgraded B2 Preview and have the Human Owner verify that expected task IDs/titles appear exactly once. Capture authentic evidence and report actual results. Do not infer Preview success from this synthetic suite.

### Phase 4 — Post-downgrade operating restriction

20. Treat the recovered B2 app as inspection-only until a separate reconciliation plan is approved. B2 code has write capability and does not technically enforce read-only mode. Do not create/edit tasks after downgrade unless a separately approved plan defines how new v1 changes will be reconciled with the preserved v2 checkpoint.
21. This restriction is necessary because Contract #007 directs C1 to use a present valid v2 key and not fall back to v1. If B2 writes new records to v1 while the preserved v2 key remains unchanged, a future C1 launch could select the stale v2 and omit later B2 changes. Re-upgrade/reconciliation is outside this CND-001 test and requires a separate approved plan or Contract.

## 9. DeepSeek findings reconciliation

| DeepSeek finding | Revision 2 treatment |
|---|---|
| F-01 — five-file review lacked source/fixture files | Complete evidence bundle, parser excerpt, three fixtures, two CSVs and full extracted `app.page.tsx` are included in this revision's review materials. The source ZIP itself remains a provenance input and its hash is reported; a reviewer without that ZIP cannot recompute its archive hash. |
| F-02 — parser provenance not independently verifiable from five files | Re-extracted and byte-compared against full source `app/page.tsx` in the local rerun; hashes recorded above. |
| F-03 — preserved copy is regenerated | Corrected: preserved copy is a pre-existing input. The runner does not write either v2 fixture. |
| F-04 — REC-007 overclaims no fallback | Corrected: helper-level unsupported-version rejection only; app-level fallback is explicitly not tested. |
| F-05 — REC-014 interruption test is weak/hard-coded | Corrected: child-process abrupt exit after staging projection write; result includes exit code and dynamically scanned browser storage API call count. It is not represented as a live app or browser crash test. |
| F-06 — exact-parser negative tests missing | Added REC-021–REC-024: malformed JSON, missing task ID, missing task title, missing workspaceId. |
| F-07 — SHA inventory is unauthenticated | Retained as explicit limitation; inventory is not claimed to be signed/authenticated. |
| F-08 — v2 field coverage not independently visible | Included explicit Contract-to-fixture field coverage table and the full synthetic fixture. |

## 10. Scope and limitations

- No live GAIS app or Preview was accessed during this test.
- No real browser Local Storage key was read, written, replaced or deleted.
- No real user's workspace payload was copied.
- No code downgrade was executed against a live app.
- The exact B2 parser was source-extracted and executed in an isolated Node.js VM; actual browser runtime behavior remains unverified.
- The v2 validator is a Contract-derived fixture helper, not an implemented C1 parser.
- The application-level C1 no-fallback invariant is not tested by REC-007; it remains a mandatory CND-004 implementation/acceptance condition.
- The child-process interruption is a controlled harness simulation, not an OS crash or live Local Storage interruption.
- The SHA-256 inventory is not signed.
- The ChatGPT Domain Authority review is AI-assisted internal review, not professional certification or an independent third-party audit. No separately qualified human reviewer is evidenced.

## 11. Current disposition and next gates

`CND-001 = TECHNICAL_TEST_PASS_28_OF_28_PENDING_DEEPSEEK_REVIEW_AND_HUMAN_OWNER_APPROVAL`.

Do not change Project State to CND-001 `PASS` / `CLOSED` until:

1. DeepSeek completes the read-only challenge against the full set of individual review artefacts.
2. ChatGPT reconciles any remaining findings and records the Domain Authority decision.
3. The Human Owner reviews and explicitly approves the recovery procedure, destination-control requirements, controlled activation method and post-downgrade inspection-only restriction.

After CND-001 is formally closed, proceed to W2 / CND-002. Prompt #0006 remains `NOT_ALLOCATED`; no Gemini edit is permitted at this stage.