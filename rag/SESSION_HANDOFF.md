# RAG Project Session Handoff
**Document ID:** BVC-RAG-HANDOFF-001  
**Version:** 1.0.0  
**Status:** Active checkpoint  
**Owner:** Dong Hong · Beyond Vibe Coding  
**Last checkpoint:** 2026-12-30  
**Canonical bootstrap:** [BOOTSTRAP.md](BOOTSTRAP.md)

> This file records the last known handoff state. Always re-fetch GitHub before relying on it.

## 1. Project
- Series: RAG & Agentic RAG Learning Series.
- Brand/author: Dong Hong · Beyond Vibe Coding.
- Repository: https://github.com/donghp/beyond-vibe-coding
- Canonical root: `rag/`
- Branch observed: `main`
- Roadmap: five phases, 24 episodes.

## 2. Verified baseline at checkpoint
- Episode 01 is published on DEV.to (English primary), Viblo (Vietnamese), and LinkedIn (professional distribution).
- Phase I is Active.
- Episode 02 canonical directory exists:
  `episodes/phase-1-understanding-rag/episode-02-prompting-rag-fine-tuning-long-context/`
- Episode 02 canonical files include `README.md` and `episode.yaml`.
- Episode 02 is published on DEV.to: https://dev.to/donghp/prompting-vs-rag-vs-fine-tuning-vs-long-context-how-should-we-extend-an-llms-capabilities-55cl. Its repository manuscript, metadata, and publication record are maintained in its episode directory.
- Episode 03 is published on DEV.to: https://dev.to/donghp/rag-003-parametric-vs-external-knowledge-where-does-an-ai-systems-knowledge-actually-come-from-345. Its README and YAML metadata record the publication and the three Owner-approved figures.
- Episode 04 remains the next planned Phase I episode.
- The Owner supplied the public DEV.to URLs; exact publication dates were not inferred.

## 3. Core project standards already present
- Research method: `research/RESEARCH_METHOD.md`
- Evidence register: `research/EVIDENCE_REGISTER.md`
- Research questions: `research/RESEARCH_QUESTIONS.md`
- RAGEC external review: `research/EXTERNAL_RESEARCH_REVIEW_LAYER6_RAG_ERROR_CLASSIFICATION.md`
- BVC failure diagnosis/evaluation standard: `research/RAG_FAILURE_DIAGNOSIS_AND_EVALUATION_STANDARD_V0.1.md`
- Editorial standard: `governance/EDITORIAL_STANDARD.md`
- Source/citation policy: `governance/SOURCE_AND_CITATION_POLICY.md`
- Copyright policy: `governance/COPYRIGHT.md`
- Episode template: `templates/EPISODE_TEMPLATE.md`
- Episode metadata template: `templates/EPISODE_METADATA_TEMPLATE.yaml`

## 4. Research knowledge system — integrated into main

- **PR #99 was merged into main on 2026-11-30.** Squash merge commit: `19b1bae41070171019d4edef8b55a4a2df78f574` ([PR #99](https://github.com/donghp/beyond-vibe-coding/pull/99)).
- `research/EVIDENCE_REGISTER.md` contains continuous source IDs SRC-001–SRC-036. The main-branch LangChain Deep Agents documentation (SRC-035) and ByteByteGo EP169 (SRC-036) were preserved while SRC-013–SRC-034 were integrated.
- `research/KNOWLEDGE_SOURCE_CATALOG.md` is the curated cross-episode map for primary academic research (including individually evaluated ACL Anthology papers), official implementation documentation (including LangChain), practitioner/system-design explainers (including ByteByteGo), and official indexing-lifecycle references.
- `research/RESEARCH_METHOD.md` defines the mandatory nine-layer research process (Layers 0–8) for each of the 24 episodes, with required research brief, source map, claim ledger, mechanism map, failure/trade-off register, experiment record when relevant, and research exit decision.
- `research/PDF_TO_MARKDOWN_INGESTION_STANDARD.md` governs source manifests, checksum and provenance, page fidelity, figures/tables/equations, OCR review, QA, and rights. Markdown is a derived artifact; original source PDFs remain authoritative.
- `BOOTSTRAP.md` makes the knowledge catalogue, PDF ingestion standard, and multi-layer episode research process part of future session initialization and operating rules. `README.md` links the research knowledge system.
- Source authority remains contextual: academic papers support claims within their actual venue/method scope; LangChain documentation supports LangChain-specific implementation behavior; ByteByteGo is secondary discovery material, not sole support for material technical claims; Microsoft Azure AI Search lifecycle documentation is product-specific.
- Incremental indexing and source lifecycle topics are primarily routed to Episodes 06 and 19, including change detection, upserts, deletions/tombstones, chunk cleanup, ACL propagation, re-indexing, and rollback.
- This update synchronized publication metadata, Phase I episode records, series indexes, and this handoff. The five-phase/24-episode roadmap structure and the RAG-002 manuscript body were preserved. No files were deleted.
## 5. Uploaded reference material used in the prior working window
The following files were uploaded and inspected in the prior session. Their availability in a future conversation is not guaranteed; use repository equivalents or ask for re-upload when exact page-level review is needed.
- `RAG_001(1).pdf` — Rahul Yadav, handwritten RAG study notes (19 parsed pages; scan-based).
- `2026.eacl-long.147_AI_RAG.pdf` — Leung et al., EACL 2026, “Classifying and Addressing the Diversity of Errors in Retrieval-Augmented Generation Systems”.
- `48_RAG Tutorial(2).pdf` — AI Vietnam, AI Course 2025, “Tutorial: RAG” (114 pages).
- `60_Agentic RAG(2).pdf` — AI Vietnam, AI Course 2025, “LLM Series: Agentic RAG” (26 pages).

Do not assume those upload binaries automatically transfer to a future conversation. The EACL paper is also recorded in the repository evidence register and external review. Reopen exact PDFs when page-level details are required.

## 6. Episode 02 — current working target

**ID:** RAG-002  
**Title:** Prompting vs. RAG vs. Fine-Tuning vs. Long Context  
**Phase:** I — Understanding RAG  
**Canonical status:** `published`  
**DEV.to:** https://dev.to/donghp/prompting-vs-rag-vs-fine-tuning-vs-long-context-how-should-we-extend-an-llms-capabilities-55cl  
**Version:** 2.0.0  
**Manuscript:** [episode-02.md](episodes/phase-1-understanding-rag/episode-02-prompting-rag-fine-tuning-long-context/episode-02.md)

- The author explicitly approved the RAG-002 content on 2026-12-01.
- The complete English manuscript is maintained in `episode-02.md`; `README.md` is the episode brief.
- The author has instructed that the GitHub manuscript must use text/Markdown diagrams for now. Do not embed images in the manuscript.
- Seven legacy SVG draft assets remain in the separate `figures/` directory, unapproved and unembedded. Do not modify or delete them as part of this text-only change.
- **Future visual workflow:** create one PNG at a time, show it to the author, revise until explicitly approved, and only then convert that approved design into SVG. Do not create SVG first. Do not move to the next PNG until the current one is reviewed.
- The manuscript now presents seven text-based diagrams: four approaches overview; prompting flow; offline/online RAG flow; fine-tuning training/inference; long-context assembly; architecture decision guide; combined application data paths.
- Episode metadata status is `published`; its DEV.to URL is recorded in README.md and episode.yaml. No Viblo, LinkedIn, or Medium publication is claimed.
- Evidence Register contains SRC-037 (Brown et al.), SRC-038 (Wei et al.), and SRC-039 (Anthropic context windows). SRC-016 points to the COLM 2024 RAFT proceedings record.
- The Owner supplied the live DEV.to URL, which is now recorded as the publication record. Do not infer publication on other channels without their URLs.

## 7. Episode 03 — published

**ID:** RAG-003  
**Title:** Parametric vs. External Knowledge: Where Does an AI System's Knowledge Actually Come From?  
**Phase:** I — Understanding RAG  
**Canonical status:** `published`  
**DEV.to:** https://dev.to/donghp/rag-003-parametric-vs-external-knowledge-where-does-an-ai-systems-knowledge-actually-come-from-345  
**Episode directory:** `episodes/phase-1-understanding-rag/episode-03-parametric-vs-external-knowledge/`

- The Owner supplied the published DEV.to URL.
- Episode metadata covers Parametric, In-Context, and External Knowledge; Original RAG vs. Retrieve-and-Prompt; freshness, provenance, authorization, conflict handling, abstention, knowledge editing, and enterprise architecture.
- Three explanatory WebP figures are Owner-approved for the article. Metadata records their titles and approval state; this handoff does not claim that image binaries were uploaded to GitHub.
- Figure 2's one-way retriever-to-generator flow and Figure 3's bounded feedback/no-retrieval routing corrections were accepted by the Owner.

## 8. Important editorial continuity
- Episode 01 remains the foundational article; do not overload it with advanced algorithms.
- Keep five phases / 24 episodes unless the author approves a roadmap change.
- Incremental indexing: primarily Episodes 06 and 19.
- Context stuffing / Lost in the Middle: primarily Episode 10, related to 14 and 17.
- RAG evaluation and evaluator reliability: primarily Episode 16.
- Each article should explain problem, mechanism, architecture, practical example, trade-offs, failure modes, evidence, and engineering decisions.
- Use EDMDS/Mermaid-first when diagrams are required; prefer no more than two important diagrams per episode.
- Follow the exact public article footer and copyright/citation policies.

## 9. Episode 01 publication record
- LinkedIn: https://www.linkedin.com/pulse/rag-explained-how-ai-uses-external-knowledge-answer-dong-hong-vgdkc/
- DEV.to: https://dev.to/donghp/what-is-rag-how-ai-finds-external-knowledge-before-it-answers-3p76
- Viblo: https://viblo.asia/p/bai-01-rag-la-gi-vi-sao-ai-can-tra-cuu-tri-thuc-ben-ngoai-XP4WE9prL7G

## 10. Required next actions
1. Re-fetch the repository and bootstrap at the start of the next conversation.
2. Continue with RAG-004 research and source review; do not infer its publication state from roadmap placement.
3. Keep publication links and episode metadata synchronized when the Owner supplies a new publication URL.
4. Re-fetch and verify files after every material repository update.
5. Update this handoff checkpoint after material state changes.

## 11. Known caveats
- The repository may change after this checkpoint.
- Episode 02's publication status is recorded as published; its repository manuscript remains at the recorded version.
- User-uploaded PDFs may not transfer to future chat windows.
- The bootstrap protocol, not the timestamp in this handoff, governs future initialization.
