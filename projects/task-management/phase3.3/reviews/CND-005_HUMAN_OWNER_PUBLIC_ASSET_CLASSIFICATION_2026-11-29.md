# CND-005 — Human Owner Public Asset Classification Decision

**Project:** BVC Task Management — Phase C1 / My Day  
**Contract:** BVC-TM-TC-007 Revision 1 — APPROVED; unchanged  
**Condition:** CND-005 — Public static Context Pack / Prompt asset classification  
**Decision status:** `CLOSED — OWNER-APPROVED PUBLIC CLASSIFICATION`  
**Recorded:** 2026-11-29  
**Decision authority:** Human Owner / Product Owner  
**Decision source:** Explicit approval in ChatGPT on 2026-11-29: “Tôi đồng ý phê duyệt Phương án A: CND-005 — Human Owner Public Asset Classification.”

---

## 1. Owner decision

The Human Owner approves Option A and classifies the two exact static attachment assets as intentionally public learner-facing material, with distinct authority labels:

1. **Prompt #0005 attachment copy**  
   Classification: `PUBLIC_LEARNER_FACING_CANONICAL_MATERIAL`.  
   The reviewed attachment content matches the canonical Prompt #0005 on GitHub `main`. The canonical repository file remains the source of truth:
   `practical-labs/bvc-task-management/prompts/BVCTM_PROMPT_0005_PHASE_B2_SAVE_YOUR_TASK.md`.

2. **B2 Context Pack attachment copy**  
   Classification: `PUBLIC_HISTORICAL_ATTACHMENT_COPY — NON_AUTHORITATIVE`.  
   The reviewed attachment is a historical copy and is not the current source of truth. The canonical Context Pack on GitHub `main` is:
   `projects/task-management/phase3.3/BVC_TM_P3.3_005_CONTEXT_PACK_V0.1.yaml`.  
   Any public rendering of the attachment copy must not imply that the historical copy supersedes the current canonical Context Pack.

This decision approves the intended visibility of these exact assets. It does not authorize disclosure of additional private, confidential, credential, or user-data material.

## 2. Exact asset inventory

| Asset | Classification | SHA-256 | Original size |
|---|---|---|---:|
| `public/assets/aistudio/BVCTM_PROMPT_0005_PHASE_B2_SAVE_YOUR_TASK_f004d32b.md` | `PUBLIC_LEARNER_FACING_CANONICAL_MATERIAL` | `f004d32b7b66051bfb3ca90e068ca0422c02fa2c4bba96d842cfbf554d173099` | 15,080 bytes |
| `public/assets/aistudio/BVC_TM_P3.3_005_CONTEXT_PACK_V0.1_c77e9347.yaml` | `PUBLIC_HISTORICAL_ATTACHMENT_COPY — NON_AUTHORITATIVE` | `c77e93473e96226eea31e851a9da4d1bcf4ce681fc96b53244b9639409a8e8ae` | 14,117 bytes |

The two files are attachment assets preserved from the 2026-11-25 GAIS export. They are not application source changes under Contract #007.

## 3. Review scope and disclosure assessment

The reviewed copies contain project/task identifiers, application/repository references, contract and governance context, the execution prompt, and related learning/verification instructions.

In the reviewed contents, no live credentials, actual browser Local Storage contents, or real user task records were identified. This is a bounded review of the supplied copies; it is not a comprehensive security audit, penetration test, or third-party certification.

The Human Owner accepts the identified project and governance context as intentional disclosure for the stated public learner-facing purpose.

## 4. Runtime reachability — separate R4-004 status

**Runtime exposure remains `NOT_VERIFIED`.**

This governance decision does not claim that either URL is currently reachable from the active GAIS Preview or a published origin. No current-origin HTTP GET/HEAD verification is recorded in this decision.

The distinction is mandatory:

- CND-005 asks whether the exact content is approved for public visibility. The Human Owner has now approved that classification; CND-005 is therefore closed as a classification control.
- CHATGPT-R4-004 asks whether the active runtime actually serves the static paths. That technical observation remains `NOT_VERIFIED` until the exact current GAIS origin is checked read-only and the HTTP result, response identity and timestamp are recorded.

An HTTP 200 result, if later observed, would establish reachability for the tested origin/path at that time; it would not constitute a security audit. A failed or unavailable request must not be interpreted as proof that the asset is private.

## 5. Handling constraints

- Preserve both attachment files unchanged in this decision; no content edit, deletion, rename, or move is authorized by this classification record.
- Do not modify, move, or delete either file under Contract #007 Revision 1.
- Do not treat the historical Context Pack attachment as authoritative over the canonical Context Pack on GitHub `main`.
- Do not add credentials, private keys, live Local Storage data, actual user task data, or unrelated confidential information to these assets or future public materials.
- Any later decision to change the asset contents, remove them, relocate them, or alter their publication model requires a separately scoped and approved change.
- This decision does not amend Contract #007 Revision 1, its `app/page.tsx)-only boundary, or its 500-total-diff-line ceiling.
- This decision does not close CND-006, change Prompt #0006 allocation status, perform VC-001, or authorize GAIS source editing.

## 6. Gate effect

- **CND-005:** `CLOSED — OWNER-APPROVED PUBLIC CLASSIFICATION`.
- **CHATGPT-R4-004 runtime exposure:** `NOT_VERIFIED`; read-only current-origin verification remains outstanding.
- **CND-001:** remains `CLOSED_WITH_OPERATING_RESTRICTIONS`.
- **CND-002:** remains `CLOSED — OWNER-APPROVED BASELINE`.
- **CND-003 / CND-004:** remain mandatory Prompt #0006 implementation and acceptance controls.
- **CND-006:** remains consolidated post-implementation verification and a pre-acceptance gate.
- **VC-001:** remains pending a fresh read-only check on the exact live GAIS application.
- **Gemini scope acknowledgment:** remains pending.
- **Prompt #0006:** remains `NOT_ALLOCATED`.
- **GAIS C1 implementation:** remains `NOT_STARTED`.

**Owner authority:** This document records the Human Owner's explicit Option A approval and its exact scope. Human Owner review/merge of the synchronization PR is required before this record becomes canonical on `main`.
