# RAG & Agentic RAG Learning Series

**Dong Hong · Beyond Vibe Coding**

> Understand the mechanism. Build with evidence. Think like an engineer.

The **RAG & Agentic RAG Learning Series** is an original technical education and research program by **Dong Hong · Beyond Vibe Coding** that explains Retrieval-Augmented Generation from its foundations through retrieval engineering, evaluation, production operations, and agentic architectures.

The program is organized into five phases and 24 episodes. Its purpose is to help readers understand not only how RAG works, but why its components exist, where systems fail, how to measure quality, and when another architecture is more appropriate.

## Official source and publication channels

This GitHub directory is the maintained source repository for this learning series, including research briefs, manuscript source, diagrams, evidence, metadata, and revision history.

The official English publication channel is [DEV.to — @donghp](https://dev.to/donghp). Community and professional channels such as LinkedIn, Medium, X, and Facebook distribute articles, summaries, and adaptations that link back to the maintained source and primary publication.

See [the publication and source-of-truth policy](../docs/PUBLICATION_AND_SOURCE_OF_TRUTH_POLICY.md).

## Learning philosophy

- Understand the problem before selecting a tool.
- Discover the mechanism rather than memorizing framework recipes.
- Verify claims with primary sources, reproducible experiments, and explicit evidence.
- Build intuition without simplifying away important mechanisms.
- Apply engineering judgment to trade-offs, reliability, security, and cost.

## Roadmap

| Phase | Focus | Episodes |
|---|---|---:|
| I | Understanding RAG | 01–04 |
| II | Building Basic RAG | 05–10 |
| III | Improving Retrieval | 11–15 |
| IV | Evaluation and Production | 16–19 |
| V | Agentic RAG | 20–24 |

See [ROADMAP.md](ROADMAP.md) for the complete episode map and [roadmap.yaml](roadmap.yaml) for machine-readable metadata.

## Repository structure

- `episodes/`: episode briefs, planned manuscripts, and publication records.
- `research/`: research standards, evidence register, and technical notes.
- `references/`: curated primary and authoritative references.
- `assets/`: diagrams, figures, and visual source files.
- `schemas/`: JSON Schemas for roadmap and episode metadata.
- `templates/`: reusable Markdown, YAML, and JSON templates.
- `governance/`: editorial policy, source policy, versioning, copyright, and publication workflow.

## Publication status

- Episode 01, **What Is RAG? How AI Finds External Knowledge Before It Answers**, is published on DEV.to (English primary) and Viblo (Vietnamese), and has also been distributed on LinkedIn.
- Episode 02, **Prompting vs. RAG vs. Fine-Tuning vs. Long Context**, is published on DEV.to: [Read RAG-002](https://dev.to/donghp/prompting-vs-rag-vs-fine-tuning-vs-long-context-how-should-we-extend-an-llms-capabilities-55cl).
- Episode 03, **Parametric vs. External Knowledge**, is published on DEV.to: [Read RAG-003](https://dev.to/donghp/rag-003-parametric-vs-external-knowledge-where-does-an-ai-systems-knowledge-actually-come-from-345).
- Episodes not explicitly marked published remain at their recorded roadmap, research, or manuscript status. A roadmap entry is not evidence that a manuscript, implementation, benchmark, or publication is complete.

**Episode 01 publication record**

- LinkedIn (professional article / distribution): https://www.linkedin.com/pulse/rag-explained-how-ai-uses-external-knowledge-answer-dong-hong-vgdkc/
- DEV.to (English primary): https://dev.to/donghp/what-is-rag-how-ai-finds-external-knowledge-before-it-answers-3p76
- Viblo (Vietnamese): https://viblo.asia/p/bai-01-rag-la-gi-vi-sao-ai-can-tra-cuu-tri-thuc-ben-ngoai-XP4WE9prL7G


## Advanced research and engineering standards

- [Layer6 RAGEC external research review](research/EXTERNAL_RESEARCH_REVIEW_LAYER6_RAG_ERROR_CLASSIFICATION.md): source-grounded critical analysis of the 16-type taxonomy, annotation data, diagnostic method, implementation caveats, and transferability.
- [BVC RAG Failure Diagnosis and Evaluation Standard v0.1](research/RAG_FAILURE_DIAGNOSIS_AND_EVALUATION_STANDARD_V0.1.md): proposed BVC diagnostic record, multi-label model, evidence requirements, evaluation protocol, and roadmap integration.

## Research knowledge system

- [Knowledge Source Catalog](research/KNOWLEDGE_SOURCE_CATALOG.md): curated academic, official, implementation, and practitioner sources with scope and caveats.
- [PDF-to-Markdown Ingestion Standard](research/PDF_TO_MARKDOWN_INGESTION_STANDARD.md): document conversion, page fidelity, figure/table handling, provenance, QA, and rights controls.

## Project continuity and ChatGPT handoff

- [BOOTSTRAP.md](BOOTSTRAP.md) is the mandatory single entry point for restoring this project's state in a new ChatGPT conversation.
- [SESSION_HANDOFF.md](SESSION_HANDOFF.md) records the latest known session checkpoint; always verify it against current GitHub state.
- Start a new conversation by attaching `BOOTSTRAP.md` (or asking the assistant to fetch it from this directory) and running the ONE-COMMAND PROJECT INITIALIZATION PROMPT inside it.
- GitHub remains the canonical source of truth. Chat-only drafts are not approved manuscripts and must not be committed without explicit author approval.

## Starting points

1. Read [the roadmap](ROADMAP.md).
2. Review [the research method](research/RESEARCH_METHOD.md).
3. Use [the evidence register](research/EVIDENCE_REGISTER.md) when developing technical claims.
4. Start with [Episode 01](episodes/phase-1-understanding-rag/episode-01-what-is-rag/README.md).

## Copyright and attribution

Copyright © 2026 **Dong Hong · Beyond Vibe Coding**. All rights reserved.

Original prose, diagrams, research briefs, and editorial structure in this directory are copyrighted by Dong Hong unless a file explicitly states otherwise. Third-party materials remain the property of their respective owners and are cited where used. See [COPYRIGHT.md](governance/COPYRIGHT.md).

---

*Dong Hong · Beyond Vibe Coding*

**Learn continuously. Understand deeply. Build thoughtfully. Improve every day.**

**AI is a tool. Engineering is our capability.**

---

*For readers who would like to explore this engineering mindset further, my book* **[Beyond Vibe Coding: A Practical Guide to Building Real-World Software with AI](https://play.google.com/store/books/details?id=geQaEgAAQBAJ)** *is available on Google Play Books.*
