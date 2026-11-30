# BVC RAG Project Bootstrap
**Document ID:** BVC-RAG-BOOT-001  
**Version:** 1.0.0  
**Status:** Active  
**Owner:** Dong Hong · Beyond Vibe Coding  
**Canonical project root:** `rag/`  
**Repository:** https://github.com/donghp/beyond-vibe-coding  
**Branch:** `main`

> Understand the mechanism. Build with evidence. Think like an engineer.

## 1. Purpose

This file is the single entry point for transferring the RAG & Agentic RAG Learning Series between ChatGPT conversation windows.

A new ChatGPT window must use this bootstrap to reconstruct the project's current state from the canonical GitHub repository rather than relying on previous-chat memory, summaries, assumptions, or stale generated drafts.

The bootstrap defines:
- Project identity and source-of-truth rules.
- Required repository discovery and reading sequence.
- Current project state and next work.
- Research and writing standards.
- Review, approval, publication, and synchronization workflow.
- Session continuity and checkpoint requirements.
- One reusable initialization prompt.

This is a control document. Detailed policy and technical content remain in their owning files and must be read when relevant.

## 2. Canonical authority and source of truth

**GitHub is the canonical project memory and source of truth.**

Canonical root:
https://github.com/donghp/beyond-vibe-coding/tree/main/rag/

Research library:
https://github.com/donghp/beyond-vibe-coding/tree/main/rag/research/

A ChatGPT conversation is a working session, not the permanent project record.

Apply this authority order:
1. Current files on the repository's current default branch, after verifying the branch and latest commit.
2. Project governance, research, roadmap, metadata, episode briefs, and approved manuscript files in `rag/`.
3. User-provided source documents attached in the current conversation, when explicitly designated for the task.
4. Explicit user decisions in the current conversation that have not yet been committed to GitHub. Treat these as pending decisions and surface them in the session report.
5. Prior conversation context or assistant-generated summaries, as discovery hints only. They never override the repository or explicit user decisions.

Never claim a chat-only draft, proposed change, or unverified publication is part of the canonical project state.

## 3. Project identity

**Series:** RAG & Agentic RAG Learning Series  
**Author:** Dong Hong  
**Brand:** Beyond Vibe Coding  
**Scope:** RAG foundations, data preparation, retrieval engineering, evaluation, production reliability, security, and Agentic RAG.  
**Program structure:** Five phases, 24 episodes.  
**Learning philosophy:** Understand the problem before selecting a tool; explain mechanisms, not framework recipes; verify claims with evidence; make trade-offs explicit; choose the simplest architecture that meets demonstrated requirements.

The series must teach readers why components exist, how they work, where they fail, and how to verify their results.

RAG is not assumed to be the correct answer for every workload. Compare with prompting, long context, fine-tuning, SQL, APIs, search engines, rules engines, and other architectures when relevant.

## 4. Required initialization procedure

At the start of every new conversation window, do all of the following before continuing substantive project work.

### 4.1 Verify repository state
- Confirm repository `donghp/beyond-vibe-coding`, default branch, accessibility, and read/write permission if a write is requested.
- Fetch the current `main` head or equivalent latest repository state.
- Do not assume the branch, commit, or file contents from a previous session remain unchanged.
- Check whether the current repository has newer commits than any prior checkpoint.

### 4.2 Read the control plane
Read these files first:
1. `rag/README.md`
2. `rag/ROADMAP.md`
3. `rag/roadmap.yaml`
4. `rag/roadmap.json`
5. `rag/series.json`
6. `rag/episodes/episodes-index.yaml`

Resolve any conflicts between representations. Do not silently choose one: report the inconsistency and identify the canonical correction needed. The human-readable roadmap and machine-readable metadata should remain aligned.

### 4.3 Read governance
Read:
1. `rag/governance/EDITORIAL_STANDARD.md`
2. `rag/governance/SOURCE_AND_CITATION_POLICY.md`
3. `rag/governance/COPYRIGHT.md)

Also read the publication/source-of-truth policy linked by `rag/README.md`, if it exists and is accessible. Do not assume a path based only on a link label; resolve and verify the exact file.

### 4.4 Read research standards and library index
Read:
1. `rag/research/RESEARCH_METHOD.md`
2. `rag/research/EVIDENCE_REGISTER.md`
3. `rag/research/RESEARCH_QUESTIONS.md`
4. `rag/research/RAG_FAILURE_DIAGNOSIS_AND_EVALUATION_STANDARD_V0.1.md`
5. `rag/research/EXTERNAL_RESEARCH_REVIEW_LAYER6_RAG_ERROR_CLASSIFICATION.md`

Then list all current files under `rag/research/`. Read additional research materials relevant to the requested episode. The list above is the current minimum set, not permission to ignore newly added research documents. Also read `KNOWLEDGE_SOURCE_CATALOG.md` and `PDF_TO_MARKDOWN_INGESTION_STANDARD.md` when discovering sources or ingesting PDFs.

### 4.5 Reconstruct phase and episode state
- Read the relevant `PHASE_README.md`.
- Read the previous episode's canonical README/manuscript where continuity matters.
- Read the target episode directory in full, including README, metadata, research brief, manuscript, figures, source notes, change log, and publication record.
- Check the status in both the phase file and `episodes/episodes-index.yaml`.
- Identify missing, inconsistent, or stale records.
- Preserve the five-phase/24-episode structure unless Dong Hong explicitly approves a roadmap change.

### 4.6 Inspect user-provided materials
When source files are attached or specifically named, inspect the exact files. Use the document's parsed text and page images when needed for tables, diagrams, or scanned pages. Do not substitute memory or a summary for unread source content.

### 4.7 Produce a concise session-recovery report
Before drafting or modifying repository files, report:
- Repository branch and latest commit checked.
- Project status and phase.
- Last completed/verified work.
- Current target episode and its state.
- Pending user decisions and approvals.
- Next recommended action.
- Relevant source and governance files read.
- Any conflicts, missing files, or access limitations.

Only then proceed with the user's task.

## 5. Current baseline recorded at bootstrap creation

The following is the state observed while preparing this bootstrap. It is a starting checkpoint, not a substitute for re-fetching GitHub on the next session.

- Repository: `donghp/beyond-vibe-coding`
- Branch: `main`
- Canonical project root: `rag/`
- Roadmap: five phases / 24 episodes.
- Episode 01: published on DEV.to (English primary), Viblo (Vietnamese), and LinkedIn (professional distribution).
- Phase I: Active.
- Episode 02: a planned brief and metadata already exist at:
  `rag/episodes/phase-1-understanding-rag/episode-02-prompting-rag-fine-tuning-long-context/`
- Episode 02 title: `Prompting vs. RAG vs. Fine-Tuning vs. Long Context`.
- Episode 02 current canonical status at baseline: `planned`, brief version `0.1.0`.
- A longer Episode 02 draft was generated in a ChatGPT conversation for author review. **That draft is not canonical and must not be treated as approved or committed unless the user explicitly approves it and it is written to GitHub.**
- The user has explicitly required: present the manuscript in chat for review; do not create/update the full manuscript on GitHub until Dong Hong gives formal approval.
- Immediate next action: continue review of Episode 02 draft or revise it according to Dong Hong's feedback. Do not skip approval.

Episode 01 publication URLs:
- DEV.to: https://dev.to/donghp/what-is-rag-how-ai-finds-external-knowledge-before-it-answers-3p76
- Viblo: https://viblo.asia/p/bai-01-rag-la-gi-vi-sao-ai-can-tra-cuu-tri-thuc-ben-ngoai-XP4WE9prL7G
- LinkedIn: https://www.linkedin.com/pulse/rag-explained-how-ai-uses-external-knowledge-answer-dong-hong-vgdkc/

## 6. Roadmap overview

| Phase | Theme | Episodes |
|---|---|---:|
| I | Understanding RAG | RAG-001–RAG-004 |
| II | Building Basic RAG | RAG-005–RAG-010 |
| III | Improving Retrieval | RAG-011–RAG-015 |
| IV | Evaluation and Production | RAG-016–RAG-019 |
| V | Agentic RAG | RAG-020–RAG-024 |

Use `rag/ROADMAP.md` and machine-readable roadmaps for full titles, objectives, and dependencies. Do not recreate the episode list from memory.

Cross-cutting research topics already assigned:
- Incremental indexing and document lifecycle: mainly RAG-006 and RAG-019.
- Context stuffing, context budget, evidence density, and Lost in the Middle: mainly RAG-010, with links to RAG-014 and RAG-017.
- RAG evaluation and evaluator reliability: mainly RAG-016, linked to RAG-011 and RAG-017–RAG-019.
- Architecture selection among RAG, prompting, long context, fine-tuning, SQL, APIs, and deterministic rules: introduced in RAG-002 and revisited where relevant.

## 7. Research and technical writing protocol

Follow `rag/research/RESEARCH_METHOD.md` and `rag/governance/SOURCE_AND_CITATION_POLICY.md` for all research and writing.

Mandatory principles:
1. Research before writing.
2. State the engineering problem, workload, assumptions, and constraints.
3. Explain the mechanism before introducing frameworks or vendors.
4. Apply the mandatory multi-layer research process in `research/RESEARCH_METHOD.md` to every episode.
5. Prefer original academic/primary research, applicable standards, official documentation, source code, and reproducible experiments according to the claim being made.
6. Keep claim-to-source traceability using `EVIDENCE_REGISTER.md` and an episode-specific claim ledger.
7. Classify sources by authority and role: primary research (including individually evaluated ACL Anthology papers), standard/specification, official implementation documentation, code/dataset, practitioner explainer, or community lead.
8. Distinguish established concepts, implementation-specific behavior, empirical findings, engineering recommendations, and open questions.
9. Never invent statistics, benchmarks, customer deployments, quotations, or references.
10. Identify limitations, failure modes, counter-evidence, alternatives, and trade-offs.
11. Record versions and access dates for changing technical details.
12. Do not turn an introductory episode into an exhaustive encyclopedia. Respect the learning sequence and refer forward to deeper episodes.
### Required multi-layer research execution

For every episode, execute and record all relevant layers from the research method:
- Question decomposition and scope.
- Academic/primary research discovery and citation-chain review (including ACL Anthology where relevant).
- Standards/specification and security review where applicable.
- Official implementation and pinned source-code review (including LangChain or Microsoft Azure AI Search only where relevant to the selected architecture).
- Dataset/benchmark/experiment inspection and reproducibility assessment.
- Practitioner perspective (including ByteByteGo) for intuition and discovery only.
- Counter-evidence, alternatives, failure analysis, and limitations.
- Claim-to-source triangulation, mechanism synthesis, and research exit decision.

The depth and number of sources should match the episode's risk and complexity. Do not force irrelevant source categories into an episode; record why a layer is not applicable where material.

### Required episode structure
Use `rag/templates/EPISODE_TEMPLATE.md` as the structural baseline and adapt it to the target episode:
- Specific problem statement.
- Learning objectives.
- Audience and prerequisites.
- Core questions.
- Scope and exclusions.
- Conceptual model.
- Technical mechanisms.
- Worked example or experiment.
- Trade-offs and failure modes.
- Evidence and references.
- Figures and diagrams.
- Review checklist.
- Publication record.
- Approved author/brand/book footer.

A public article should be clear, precise, technically rigorous, and readable. Explain necessary concepts without excessive jargon. Do not pad an article with repeated explanations.

### Diagrams
- Use EDMDS when relevant and available in the project references.
- Prefer Mermaid-first source diagrams.
- A diagram must explain a mechanism, data flow, trust boundary, or decision—not merely decorate the page.
- Target no more than two important diagrams per episode unless a justified exception is approved.
- Ensure text, diagram labels, and terminology remain consistent.

### Attribution and reuse
- Original prose and diagrams must be written for BVC; do not copy substantial third-party passages or figures.
- Cite original ideas, facts, equations, and research findings.
- Respect licenses for code, datasets, images, and figures.
- Follow the exact public-facing footer in the editorial standard.

### Knowledge-source quality bar

- Prefer primary research for scientific and empirical claims.
- Prefer official standards/specifications for normative protocol and security claims.
- Prefer official documentation and source code for implementation-specific behavior, pinned to version/commit.
- Use practitioner explainers (including ByteByteGo) to build intuition, discover diagrams, and identify research questions, not as sole support for material technical claims.
- Treat community posts as leads unless independently corroborated.
- Record source scope, limitations, last-checked date, and episode relevance.

## 8. RAG series editorial model

The series is not a collection of disconnected tutorials. Maintain:
- Conceptual continuity between episodes.
- Consistent terminology and definitions.
- One coherent example when it helps connect mechanisms across episodes.
- Explicit prerequisites and forward references.
- Clear separation between foundational explanation, implementation detail, benchmarking, and production operation.
- Architecture neutrality and evidence-led decisions.

Do not repeat the full RAG introduction in later articles. Build upon established knowledge.

## 9. Workflow and approval gates

Use this lifecycle:

1. **Session recovery** — reconstruct GitHub state.
2. **Research** — inspect primary and authoritative sources.
3. **Research brief** — define questions, claims, source evidence, assumptions, and scope.
4. **Outline** — establish narrative and pedagogical sequence.
5. **Draft in chat** — present a complete reviewable manuscript.
6. **Author review** — receive Dong Hong's feedback.
7. **Revision** — revise until explicitly approved.
8. **Formal approval gate** — approval must be explicit. Silence or a request for suggestions is not approval.
9. **GitHub commit** — only after approval, update the existing episode directory and relevant metadata/index files.
10. **Verification** — re-fetch all updated files and confirm content, metadata, links, and status.
11. **Publication** — prepare/publish DEV.to first, then Viblo and distribution adaptations as directed.
12. **Publication sync** — update verified URLs and publication records on GitHub.
13. **Session checkpoint** — update the current state so the next conversation can resume without rediscovery.

### Approval rules
- A request such as "review this", "improve this", "show me", or "prepare a draft" is not approval.
- Do not create the canonical full manuscript on GitHub before explicit author approval.
- If the user requests a direct GitHub change, confirm the target files and current SHA before writing.
- Preserve existing approved content; do not overwrite it with a newly generated draft.
- For multi-file changes, fetch current content and SHA for every file, make deliberate changes, commit, then re-fetch for verification.
- A GitHub tool success response alone is not enough; verify the exact file contents after the write.

## 10. GitHub synchronization and canonical project memory

GitHub records:
- Research notes and evidence.
- Roadmap and phase state.
- Episode briefs and approved manuscripts.
- Episode metadata and indexes.
- Diagrams, assets, and experiment artifacts.
- Publication URLs and dates.
- Change logs and session continuity.

Keep these aligned:
- `rag/README.md`
- `rag/ROADMAP.md`
- `rag/roadmap.yaml`
- `rag/roadmap.json`
- `rag/series.json`
- `rag/episodes/episodes-index.yaml`
- Relevant phase `PHASE_README.md`
- Target episode `README.md` and `episode.yaml`

Do not update every file mechanically for every task. Update only the files whose canonical facts have changed, but ensure all dependent representations remain consistent.

## 11. Session continuity protocol

Before ending a substantial work session or when the user asks to hand over:
1. Determine what was actually completed.
2. Separate committed work from chat-only drafts.
3. Record exact repository branch, latest commit SHA, and changed file paths when available.
4. Record current phase and episode status.
5. Record open decisions and feedback required from Dong Hong.
6. Record the next action and any source files that must be read.
7. Update `rag/SESSION_HANDOFF.md` (or the relevant checkpoint) on GitHub only when a session handoff/update is requested or a substantive canonical state change has occurred.
8. Re-fetch the handoff file after writing.

A handoff must never describe an unapproved draft as approved or a planned item as completed.

## 12. Conflict and uncertainty handling

If repository files conflict:
- Do not silently overwrite one representation.
- Identify which files disagree and show the exact discrepancy.
- Prefer explicit user-approved decisions; otherwise ask one focused question only if the conflict blocks safe progress.
- Where possible, make a safe partial progress and leave an explicit pending item.

If a source cannot be accessed:
- State which source could not be read.
- Do not claim it was reviewed.
- Continue only with clearly identified accessible evidence.

If the available context is incomplete:
- Re-fetch the exact source from GitHub or reopen the exact uploaded file.
- Do not fill gaps with prior assistant summaries.

## 13. Reusable initialization prompt

Copy the following single prompt into a new ChatGPT conversation. Attach this bootstrap file if the new window does not already have repository access, then execute the GitHub reading workflow defined above.

---

### ONE-COMMAND PROJECT INITIALIZATION PROMPT

You are continuing the **RAG & Agentic RAG Learning Series — Dong Hong · Beyond Vibe Coding** from a previous ChatGPT conversation window.

Treat the attached `BOOTSTRAP.md` as the mandatory project handover and operating protocol.

**Your task is to restore project continuity, not to start a new project.**

1. Connect to and inspect the canonical GitHub repository:
   https://github.com/donghp/beyond-vibe-coding/tree/main/rag/

2. Read `rag/BOOTSTRAP.md` first, then execute its required initialization procedure. Do not rely on memory or the previous chat.

3. Read the current roadmap, metadata, governance, research index, relevant research documents, phase README, and target episode files. Inspect the complete `rag/research/` directory and identify newly added materials.

4. Verify the current branch, latest commit, project state, phase, episode statuses, publication records, pending approvals, and any inconsistencies across README, roadmap, YAML/JSON metadata, phase files, and episode records.

5. Treat GitHub as the canonical source of truth. Clearly distinguish:
   - committed and verified project state;
   - current chat-only drafts;
   - pending author decisions;
   - approved but unpublished manuscripts;
   - verified publications.

6. Restore the current work context and report:
   - project identity and purpose;
   - current phase and roadmap position;
   - completed and published episodes;
   - active target episode;
   - last verified work and relevant commit;
   - research sources and editorial standards;
   - exact next action;
   - unresolved issues or missing evidence.

7. Continue the task requested by the user only after the state report. Preserve editorial continuity, source attribution, technical rigor, and the approval gates in the bootstrap.

8. Do not modify GitHub merely because you have initialized the project. Only write when the user requests a repository change or explicitly approves the manuscript. Never publish a manuscript or mark an episode complete without verified evidence.

9. When substantive work is completed, update the canonical session handoff as required, verify it from GitHub, and leave the project ready for the next ChatGPT window.

**Working principles:** Research before writing. Understand mechanisms before tools. Build with evidence. Preserve continuity. Think like an engineer.

Start by reading `rag/BOOTSTRAP.md` and report the recovered state. Do not ask the user to repeat information already present in the repository.

---

## 14. Bootstrap maintenance

Update this bootstrap when:
- Repository layout or governance changes.
- Initialization sequence changes.
- The active project state materially changes.
- Approval or publication workflow changes.
- A new canonical research standard is introduced.

Do not turn this file into a duplicate of the roadmap or research library. Keep it as the navigation, authority, and continuity protocol; keep detailed knowledge in the relevant project files.

---

*Dong Hong · Beyond Vibe Coding*

**Learn continuously. Understand deeply. Build thoughtfully. Improve every day.**

**AI is a tool. Engineering is our capability.**

Copyright © 2026 **Dong Hong · Beyond Vibe Coding**. All rights reserved.
