# CND-002 — B2 v1 Validation Baseline and Migration Test Matrix

**Project:** BVC Task Management — Phase C1 / My Day  
**Contract:** BVC-TM-TC-007 Revision 1 — APPROVED; unchanged  
**Condition:** CND-002 — Exact accepted B2 v1 validation baseline  
**Decision status:** `CLOSED — OWNER-APPROVED BASELINE`  
**Recorded:** 2026-11-29  
**Technical baseline authority:** ChatGPT, Human Owner-designated R4 Domain Authority / Prompt Architect  
**Decision authority:** Human Owner / Product Owner  
**Implementation executor:** Gemini in Google AI Studio, only after VC-001 and read-only scope acknowledgment pass

---

## 1. Purpose

This document freezes the exact accepted B2 v1 Local Storage envelope and parser behavior to be consumed by Contract #007 Revision 1 migration. Its purpose is to prevent C1 from rejecting valid historical B2 data, silently relaxing B2 validation, or mutating the only accepted v1 workspace during migration.

This is a source-derived compatibility baseline and expected-outcome test matrix. It is not a new implementation, not a live Local Storage inspection, and not a claim that every matrix case below has been newly executed.

## 2. Source provenance and evidence reused

The baseline is derived from the exact B2 `parseWorkspace` function extracted from the Human Owner-supplied GAIS source export dated 2026-11-25, and reconciled with the accepted B2 Context Pack and Prompt #0005.

| Source / evidence | Provenance |
|---|---|
| GAIS source export | `BVC_GAIS_Source_Export_2026-11-25.zip`; SHA-256 `0c12a7a4a835947b3cf67eb300a49bc8ab58e3861f9863d130cf09a8751378f7` |
| B2 `app/page.tsx` | 10,960 bytes; SHA-256 `4f926f8c9836c94505f71651871283f4299182fe181ecb432110d06c462ace5e` |
| Extracted parser/constants excerpt | SHA-256 `bc0cf15368692d4b5d2dca293360a22487ffe0c45b496c56613d49ebd27dd8bf` |
| Accepted B2 Context Pack | `projects/task-management/phase3.3/BVC_TM_P3.3_005_CONTEXT_PACK_V0.1.yaml` |
| Accepted B2 Prompt | `practical-labs/bvc-task-management/prompts/BVCTM_PROMPT_0005_PHASE_B2_SAVE_YOUR_TASK.md` |
| Existing R2 technical evidence | `projects/task-management/phase3.3/reviews/CND-001_RECOVERY_PROCEDURE_AND_TEST_REPORT_2026-11-27_R2.md` and `CND-001_CHATGPT_TECHNICAL_REVIEW_2026-11-27.md` |

The R2 report documents 28/28 PASS / 0 FAIL in an isolated Node.js filesystem/VM harness. The harness executed the source-extracted B2 parser; the review records that the source ZIP, `app/page.tsx` and parser excerpt hashes matched. The tests also exercised acceptance of a v1 projection containing a non-UUID historical task ID and rejection of tested malformed variants.

**Reuse boundary:** CND-002 reuses this source provenance and existing parser evidence. No separate DeepSeek R2 challenge or duplicate 28-test rerun was requested or performed for CND-002. The test matrix in §5 specifies expected outcomes; it must not be represented as a newly executed test report.

## 3. Exact v1 storage identity

- Browser storage provider: `localStorage`
- Exact key: `bvc-task-management:workspace:v1`
- Exact top-level key set: `format`, `formatVersion`, `sourceMode`, `workspaceId`, `data`
- Exact data key set: `projects`, `tasks`, `checklistItems`, `settings`, `appliedStarterKits`

### 3.1 Top-level envelope constraints

| Field | Accepted B2 v1 rule |
|---|---|
| `format` | Exact string `bvc-task-management-workspace` |
| `formatVersion` | Exact numeric value `1` |
| `sourceMode` | Exact string `browser` |
| `workspaceId` | String that matches the UUID regular expression used by the actual B2 parser |
| `data` | Object containing exactly the five keys listed above |

The key set is exact: missing or additional top-level keys are not accepted. Values must retain their JSON types; a string `"1"` is not the numeric version `1`.

### 3.2 Data collection constraints

| Field | Required type / value |
|---|---|
| `projects` | Array; must be empty in accepted B2 v1 |
| `tasks` | Array; may contain zero or more accepted task records |
| `checklistItems` | Array; must be empty in accepted B2 v1 |
| `settings` | Object; must be empty in accepted B2 v1 |
| `appliedStarterKits` | Array; must be empty in accepted B2 v1 |

The data object must contain exactly these five keys. Do not invent additional collections or fields.

### 3.3 Exact task constraints

Each task object must contain exactly two fields:

```json
{
  "id": "existing-task-id",
  "title": "Prepare weekly work plan"
}
```

- `id` must be a non-empty string and unique within the workspace.
- **Historical task IDs are not required to be UUIDs.** A non-empty unique string that is not UUID-shaped remains valid under the accepted B2 parser.
- `title` must be a non-empty string and already trimmed: it cannot begin or end with whitespace.
- The task object must not contain additional fields under the exact B2 v1 parser.
- Preserve every accepted task ID and title exactly. Do not regenerate IDs, normalize titles, trim stored titles, change case, or reorder the historical records during migration.

### 3.4 Explicit resolution of the workspace/task ID distinction

The UUID requirement applies to `workspaceId`, not to historical task IDs. New IDs generated by the application may use `crypto.randomUUID()`; that does not retrospectively impose a UUID-only rule on existing task IDs. C1 must preserve compatibility with historical non-UUID IDs accepted by the source-derived B2 parser.

The B2 Context Pack, Prompt #0005, source-extracted parser and R2 source review are used together. Where a broad prose note in an earlier B2 Contract summary says only “non-empty string” for `workspaceId`, the parser's actual UUID validation is the runtime behavior being frozen here. This baseline does not amend Contract #005 or Contract #007.

## 4. Read and failure behavior relevant to migration

1. If the v1 key is absent, the application may start with an empty in-memory workspace. It must not write an empty default workspace merely because the page mounted.
2. If the v1 key is present and valid, parse it against every constraint in §3 before migration.
3. If the v1 key is present but malformed, unsupported, or invalid, preserve its stored value exactly and stop writes. Do not silently clear, repair, replace, or treat it as an empty workspace.
4. A parser rejection is not permission to discard data or to create a replacement workspace.
5. The accepted B2 parser is the compatibility authority; Gemini must not introduce extra requirements such as UUID-only historical task IDs.

## 5. Migration validation matrix — expected outcomes

This matrix is a specification for Prompt #0006 and post-implementation verification. “Reject / STOP” means preserve the original v1 value, do not activate a migrated workspace, and do not claim success.

| Case | Input / condition | Expected B2 v1 result | Required C1 behavior |
|---|---|---|---|
| V1-001 | Exact envelope, correct types, all unused collections empty, no tasks | Accept | Start from an empty v1 workspace only if this valid value exists; migrate without inventing tasks |
| V1-002 | One task with a normal UUID ID and trimmed title | Accept | Preserve ID/title exactly |
| V1-003 | One task with a non-UUID but non-empty unique historical ID and trimmed title | Accept | Preserve the non-UUID ID exactly; do not impose UUID-only validation |
| V1-004 | Multiple valid tasks with unique IDs | Accept | Preserve count, IDs, titles and order |
| V1-005 | Missing v1 key | Not a parse attempt | Start empty in memory; no empty-key write on mount |
| V1-006 | Malformed JSON | Reject / STOP | Preserve raw v1 value; no repair, clear or fallback |
| V1-007 | Missing or additional top-level key | Reject / STOP | Preserve v1; no migration |
| V1-008 | Wrong `format`, `formatVersion`, or `sourceMode` | Reject / STOP | Treat unsupported format/version as a hard stop |
| V1-009 | `workspaceId` missing, wrong type, or not matching B2 UUID regex | Reject / STOP | Preserve v1; do not generate a replacement workspace identity |
| V1-010 | `data` missing, wrong type, or missing/additional data key | Reject / STOP | Preserve v1; do not project partial data |
| V1-011 | Required collection has wrong type | Reject / STOP | Preserve v1; no coercion |
| V1-012 | `projects`, `checklistItems`, or `appliedStarterKits` is non-empty | Reject / STOP | Preserve v1; no silent discard |
| V1-013 | `settings` is not an object or is non-empty | Reject / STOP | Preserve v1; do not drop settings |
| V1-014 | `tasks` is not an array | Reject / STOP | Preserve v1; no migration |
| V1-015 | Task missing `id` or `title`, has wrong field type, or has additional field | Reject / STOP | Preserve v1; no field stripping |
| V1-016 | Task ID is empty or duplicated | Reject / STOP | Preserve v1; no regeneration or deduplication |
| V1-017 | Task ID is non-empty, unique, and not UUID-shaped | Accept | Retain exact historical ID |
| V1-018 | Task title is empty, whitespace-only, or has leading/trailing whitespace | Reject / STOP | Preserve v1; do not trim/normalize stored content |
| V1-019 | Storage read throws or is inaccessible | Read failure / STOP | Do not interpret as an absent key; block writes and show truthful error |
| V1-020 | v1 is valid and v2 is absent | Accept v1 for migration | Map each legacy task to v2 with `status: todo`, `priority: normal`; omit `due_date` and `focus_date` |
| V1-021 | v2 key already exists and validates | Not a v1 migration case | Validate and use v2 as required by Contract #007 |
| V1-022 | v2 key exists but is malformed/unsupported | Not a v1 migration case | Hard stop; never fall back to an older v1 snapshot |

## 6. Required v1-to-v2 mapping

For each accepted historical B2 task:

| v1 field | v2 field / treatment |
|---|---|
| `workspaceId` | Preserve exactly |
| `tasks[].id` | Preserve exactly, including non-UUID historical IDs |
| `tasks[].title` | Preserve exactly |
| `tasks[].status` | Set `todo` |
| `tasks[].priority` | Set `normal` |
| `tasks[].due_date` | Omit; do not invent a date |
| `tasks[].focus_date` | Omit; do not invent a Focus date |
| Task ordering | Preserve accepted B2 order |

The migration must construct and validate the complete v2 envelope in memory, write the v2 key once, read it back, parse and validate the read-back before activating it, and leave the original v1 key unchanged. A present-but-invalid v2 key is a hard recovery state; do not fall back to v1. Any failure stops mutations and must not be represented as successful migration.

## 7. Non-goals and constraints

- This baseline does not authorize live migration, real Local Storage writes, code downgrade, v1-key replacement, or recovery operations.
- This baseline does not change Contract #007 Revision 1.
- CND-003 remains mandatory: distinguish loading, storage-error, empty and data-present UI states; storage error must not look like an ordinary empty workspace; include safe beginner guidance.
- CND-004 remains mandatory: no fallback from present invalid v2, no automatic v2 deletion, no v1 overwrite, no false success, and stop mutations on migration/read-back failure.
- CND-005 remains `HOLD`; do not edit, move, delete, or newly distribute the two public Context Pack / Prompt assets.
- CND-006 remains mandatory post-implementation verification and pre-acceptance evidence. The checks may be collected in one consolidated evidence package, but no unrun check may be marked PASS.

## 8. CND-002 closure

The Human Owner approved this exact baseline and the Fast-track execution path on 2026-11-29. ChatGPT confirms the source-derived rules and matrix are internally consistent with the reviewed B2 parser evidence. The separate DeepSeek R2 challenge for CND-002 was explicitly waived by the Human Owner; DeepSeek review is not claimed.

**Gate result:** `CND-002 = CLOSED — OWNER-APPROVED BASELINE`.

**Remaining pre-execution conditions:** fresh read-only VC-001 on the exact live GAIS application, followed by Gemini's read-only scope acknowledgment. Only after both pass may W3/W4 be combined, Prompt #0006 be allocated/issued, and source editing begin.

---

## Sources

- [B2 Prompt #0005](../../../../practical-labs/bvc-task-management/prompts/BVCTM_PROMPT_0005_PHASE_B2_SAVE_YOUR_TASK.md)
- [B2 Context Pack](../BVC_TM_P3.3_005_CONTEXT_PACK_V0.1.yaml)
- [CND-001 R2 recovery report](CND-001_RECOVERY_PROCEDURE_AND_TEST_REPORT_2026-11-27_R2.md)
- [CND-001 ChatGPT technical review](CND-001_CHATGPT_TECHNICAL_REVIEW_2026-11-27.md)
- [Approved Contract #007 Revision 1](../task-contracts/BVC-TM-P3.3-007_TASK_CONTRACT_V0.1.yaml)
