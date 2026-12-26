---
note_id: RN-2026-001
source_id: SRC-2026-001
title: "Harness design for long-running application development"
authors:
  - "Prithvi Rajasekaran"
publication_venue: "Anthropic Engineering"
publication_date: "2026-03-24"
source_version: "Official web publication; accessed 2026-12-27"
doi: null
url: "https://www.anthropic.com/research/harness-design-long-running-apps"
access_date: "2026-12-27"
source_status: SOURCE_VERIFIED
research_status: CONTENT_REVIEWED
---

# Research Note: Harness design for long-running application development

**Note status:** Preliminary research note. The official article has been reviewed. Local archival capture, license/terms review and precise page-based evidence extraction are not complete. The source is an engineering/practitioner publication, not represented here as a peer-reviewed paper.

## 1. Bibliographic Information

- Author: Prithvi Rajasekaran.
- Publisher/team: Anthropic Engineering.
- Publication date: 24 March 2026.
- Source type: Official engineering article / practitioner report.
- Canonical URL: https://www.anthropic.com/research/harness-design-long-running-apps
- DOI: Not available.
- Version: Web publication accessed 27 December 2026.
- License: NOT_STATED on the reviewed page; redistribution terms require separate review.
- Local original: Not captured.
- SHA-256: NOT_AVAILABLE.
- Source status: SOURCE_VERIFIED.
- Content status: CONTENT_REVIEWED.

## 2. Research Problem

The article discusses how harness design can help models produce higher-quality frontend designs and build complete applications during long-running autonomous coding sessions.

It identifies two recurring problems:
1. Long task coherence can degrade as context grows; some models exhibit "context anxiety" and prematurely wrap up.
2. Agents can be overly positive when evaluating their own outputs, even when defects remain.

The work explores task decomposition, structured context handoffs, separation of generation and evaluation, and adapting harness complexity to model capabilities.

## 3. Main Concepts and Architecture

### Multi-agent roles
- **Planner:** expands a short prompt into a product specification and plan.
- **Generator:** implements the application.
- **Evaluator:** tests and critiques generated work.

### Context management
The earlier harness used context resets and structured handoff artifacts to preserve task state across sessions. The later harness relied on automatic context compaction as model capabilities improved.

### Sprint contracts
The earlier arrangement used sprint-level contracts negotiated between Generator and Evaluator. These specified deliverables, expected behavior and evaluation criteria.

### Independent evaluation
The Evaluator interacts with the running application using Playwright MCP, checks interface behavior and inspects application state. Findings are returned to the Generator for iteration.

### Adaptive harness complexity
The article describes removing components incrementally and assessing whether they remain useful as the underlying model improves. It argues for the simplest harness that is sufficient for the target model and task.

## 4. Methodology

The article presents practitioner-led engineering experiments and iterative harness development, not a formal controlled academic study.

Described methods include:
- Comparing a single-agent baseline with a multi-agent arrangement.
- Applying the approach to frontend design and full-stack application generation.
- Iteratively generating and evaluating outputs.
- Using explicit design criteria and examples to calibrate an evaluator.
- Removing harness components one at a time to assess their contribution.
- Comparing behavior across model generations/capability levels.

Exact experimental sample sizes, full protocols and independently reproducible datasets are not established in this note.

## 5. Evidence and Findings

| Claim ID | Source-reported claim | Evidence location | Assessment |
|---|---|---|---|
| CLM-ANTH-001 | Context growth can undermine coherence in long tasks; context resets plus structured handoffs helped the earlier harness. | Article section "Why naive implementations fall short" | DIRECT, web section reviewed |
| CLM-ANTH-002 | Separating generation from evaluation can provide more tractable critical feedback than asking a generator to grade itself. | "Why naive implementations fall short" | DIRECT, article-reported observation |
| CLM-ANTH-003 | Design quality can be evaluated against explicit criteria such as design quality, originality, craft and functionality. | "Frontend design: making subjective quality gradable" | DIRECT |
| CLM-ANTH-004 | Planner, Generator and Evaluator roles were used for long-running application development. | "Scaling to full-stack coding" / "The architecture" | DIRECT |
| CLM-ANTH-005 | Harness components should be tested for continuing value and simplified when no longer load-bearing. | "Iterating on the harness" and "What comes next" | DIRECT |
| CLM-ANTH-006 | Evaluator value depends on whether task difficulty exceeds what the current model can reliably handle alone. | "Removing the sprint construct" | DIRECT |

Reported cost examples in the article include approximately $200 for an initial full-harness run and $9 for a single-agent run; an updated harness run is reported at approximately $124.70 and 3 hours 50 minutes. These are specific examples, not general benchmarks. The article also reports an earlier multi-hour development workflow. No generalized cost-effectiveness conclusion is inferred here.

## 6. Limitations

### Limitations of the source/evidence
- Practitioner engineering account; no peer-review status established.
- Examples do not establish generalizable superiority across all tasks, models or environments.
- Evaluator is itself an LLM and can remain lenient or miss defects.
- Harness cost and latency can be substantial.
- The usefulness of individual components varies with model capability and task difficulty.
- The article does not provide a universally applicable decision rule for when to add/remove an evaluator or context reset.

### Limits of this note
- This is a web-content review, not a local PDF review.
- Exact PDF page references are not applicable/available.
- Cost examples are recorded as article-reported, not independently reproduced.
- Full terms/licensing have not been confirmed.

## 7. Relationship to Five Pillars

### Task
Strong relationship: task decomposition, product specifications, sprint-level contracts, deliverables and completion criteria.

### Context
Strong relationship: structured handoff artifacts, context resets and automatic compaction for long-running tasks.

### State
Moderate relationship: handoffs preserve progress and next steps, but the article does not formalize a complete, persistent project-state model with baseline, decision and dependency governance.

### Change
Strong relationship: Generator makes incremental implementation changes and Evaluator inspects resulting behavior.

### Evidence
Strong relationship: browser-based inspection, test observations, explicit grading criteria and feedback. The source describes evaluation practice, not a complete evidence provenance and acceptance governance model.

## 8. Relationship to Cross-cutting Authority

The article includes role separation and sprint-level agreement on completion criteria. It does not fully specify a project-level authority model.

Not established in the source:
- A distinct project Owner authorization contract.
- Formal permission boundaries for agent actions.
- Approval gates for architecture/dependency/security changes.
- An auditable chain from authorization through change to acceptance.
- A clear separation between evaluator recommendation and human Owner acceptance.

These are potential areas for investigation, not proven research gaps.

## 9. Contribution Assessment

### INHERIT
- Task decomposition and specification.
- Structured handoff artifacts.
- Explicit completion criteria.
- Separation of generation and evaluation.
- Runtime inspection and iterative feedback.
- Incremental component ablation/simplification.
- Adapting scaffolding to model capability and task difficulty.

### SYNTHESIZE
Potentially connect these mechanisms into a project-level chain:

Task Contract → Authorization → Controlled Change → Execution Record → Verification Evidence → Acceptance Decision.

This chain is a Dong Hong synthesis proposal; it is not attributed to Anthropic.

### EXTEND
Potential research directions:
1. Formalize project authority independently of agent roles.
2. Link task contracts to persistent project state and change records.
3. Require provenance for material verification evidence.
4. Distinguish evaluator output from authorized Owner acceptance.
5. Define model- and harness-independent governance controls.

These are proposals for investigation, not established novelty claims.

## 10. Potential Novelty Conflict

The source already discusses task decomposition, specialized roles, structured handoffs, sprint contracts, independent evaluation, iterative correction, context management and adaptive harness simplification.

Do not claim these individual mechanisms as novel.

Potential differentiation to investigate: the formal relationship among project-wide authority, persistent project state, controlled changes, evidence provenance and acceptance across multiple tasks and replaceable agents/harnesses.

No novelty or research-gap conclusion is made until comparison with the remaining P0 literature and related governance work is complete.

## 11. Research Assessment

- RQ1 Project Governance: relevant, but project-wide authority/state is not fully formalized.
- RQ2 Trustworthy Change: strong support for task contracts and evaluation loop; partial support for end-to-end traceability.
- RQ3 Practical Adaptability: directly relevant through component ablation and model-capability adaptation.
- Evidence type: practitioner engineering experiments and reported examples.
- Confidence: preliminary; source-specific findings are clear, generalizability is limited.
- Recommended next action: compare with AI Harness Engineering, StateHarness, UNU and MemTrace before formalizing architectural claims.

## 12. Evidence References

| Evidence ID | Section | Page | Figure/Table | URL | Claim |
|---|---|---|---|---|---|
| EVD-ANTH-001 | Why naive implementations fall short | N/A (web article) | N/A | https://www.anthropic.com/research/harness-design-long-running-apps | CLM-ANTH-001 |
| EVD-ANTH-002 | Why naive implementations fall short | N/A (web article) | N/A | same canonical URL | CLM-ANTH-002 |
| EVD-ANTH-003 | Frontend design: making subjective quality gradable | N/A (web article) | N/A | same canonical URL | CLM-ANTH-003 |
| EVD-ANTH-004 | Scaling to full-stack coding / The architecture | N/A (web article) | N/A | same canonical URL | CLM-ANTH-004 |
| EVD-ANTH-005 | Iterating on the harness / What comes next | N/A (web article) | N/A | same canonical URL | CLM-ANTH-005 |
| EVD-ANTH-006 | Removing the sprint construct | N/A (web article) | N/A | same canonical URL | CLM-ANTH-006 |

All evidence references above are section-level web references. No PDF page, table or figure number has been invented.


## Review Addendum — 27 December 2026

This addendum records a second-pass source check against the current official Anthropic article. It refines the earlier note without changing its overall assessment.

### A. Important model/version distinction

The article describes more than one harness configuration:
- Earlier Sonnet 4.5 workflow: context resets plus structured handoffs were used because compaction alone did not address the observed context-anxiety behavior.
- Later Opus 4.5 workflow: the author reports dropping resets and using automatic compaction.
- Opus 4.6 iteration: the author removed the sprint construct and moved evaluation to a final pass; evaluator value depended on task difficulty relative to reliable solo capability.

Therefore, RN-2026-001 must not be summarized as advocating context resets, sprint contracts or three agents as permanent requirements. Its more durable lesson is empirical harness adaptation to the model/task boundary.

### B. More precise evidence interpretation

The reported frontend evaluation loop used 5–15 iterations per generation. The article reports improvement followed by plateau, non-monotonic quality, and cases where the author preferred a middle iteration to the final iteration. This is evidence against assuming that more evaluator cycles always improve output.

The reported cost examples are separate:
- Initial retro game-maker comparison: solo approximately $9/20 minutes; full harness approximately $200/6 hours.
- Updated DAW run: approximately $124.70 and 3h50m.
These are case-specific figures and are not directly comparable as a controlled cost series. No generalized cost ratio or return-on-investment claim should be inferred.

### C. Refined contribution boundary

The article already demonstrates:
- Task decomposition and deliverable contracts.
- Context handoffs and context-reset/compaction choices.
- Specialized generation and evaluation roles.
- Iterative changes driven by evaluator feedback.
- Runtime inspection of generated software.
- Model-dependent removal of scaffolding.

Accordingly, these are INHERIT items, not novelty claims. A possible project-level contribution must concern the formal governance relationship across multiple tasks—particularly who authorizes a task/change, how the project baseline and state are controlled, how change records retain provenance, and who has authority to accept the outcome. This distinction remains a research hypothesis and must be tested against RN-2026-002 and RN-2026-004.

### D. Source verification status

The official article page confirms author, date and article content. The reviewed page did not state an open redistribution license. NOT_STATED remains the correct metadata value until legal terms are checked separately. No local source file or checksum is claimed.

### E. Status decision

RN-2026-001 is now CLAIM_EXTRACTED for section-level web evidence. It is not PDF_VERIFIED (no PDF applies), and it is not OWNER_ACCEPTED. The remaining provenance action is review of applicable website reuse terms if a local archival snapshot is contemplated.
