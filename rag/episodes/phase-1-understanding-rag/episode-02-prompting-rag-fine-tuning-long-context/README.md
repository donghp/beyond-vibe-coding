# RAG-002 — Prompting vs. RAG vs. Fine-Tuning vs. Long Context

**Phase:** I — Understanding RAG  
**Status:** Published on DEV.to  
**Version:** 2.0.0  
**Author:** Dong Hong · Beyond Vibe Coding

## Manuscript

The approved English article is maintained in [episode-02.md](episode-02.md).

**Subtitle:** How Should We Extend an LLM’s Capabilities?

## Central question

When an AI application needs different behavior, more information, or access to external knowledge, should the design change instructions, retrieve external evidence, adapt model weights, or provide a larger context?

## Learning objectives

- Distinguish prompt engineering, retrieval augmentation, fine-tuning, and long-context inference.
- Explain what each method changes and what it leaves unchanged.
- Understand that these approaches can be complementary rather than mutually exclusive.
- Select an approach based on data freshness, privacy, task behavior, context size, latency, cost, and evaluation.

## Key conceptual model

| Approach | What it changes |
|---|---|
| Prompting | Instructions and examples supplied to the model |
| RAG | Access to external evidence at answer time |
| Fine-tuning | Model parameters through training |
| Long context | Amount of information supplied in one request |

## Core research questions

1. What problems are solved by better instructions alone?
2. When does retrieval provide a better external knowledge boundary?
3. What kinds of behavior or task adaptation justify fine-tuning?
4. When is long-context prompting sufficient without a retrieval index?
5. How do these methods combine in real system designs?
6. Which task requirements make SQL, APIs, or rules engines more appropriate than all four?

## Guardrails

- Do not claim that fine-tuning is a reliable way to keep frequently changing factual knowledge current.
- Do not claim that long context guarantees the model will use every supplied passage correctly.
- Do not position RAG as universally superior.
- Clearly distinguish the original 2020 RAG architecture from common modern retrieve-then-generate application patterns.
- Avoid unsupported comparative cost or performance numbers.
- Treat the employee leave-policy scenario as illustrative, not an actual company policy.
- Treat the RAG-versus-long-context findings as bounded by the models, datasets, and experimental settings in the cited study.

## Figures and text diagrams

The manuscript currently uses **text-based conceptual diagrams** directly in Markdown. This keeps the engineering flows reviewable, accessible, easy to revise, and independent of image-rendering issues.

The seven text-based diagram sections in the manuscript cover:
1. Four approaches at a glance.
2. Prompt construction at inference time.
3. Offline RAG preparation and online retrieval.
4. Fine-tuning: training and inference stages.
5. Long-context input assembly.
6. Architecture selection by missing capability.
7. A combined architecture with explicit data paths.

Previously generated SVG files remain in the separate `figures/` directory as unapproved draft assets. They are **not embedded in the manuscript** and are not the current source of the article's diagrams. No new PNG/SVG assets should be created or embedded until the author reviews and explicitly approves the corresponding PNG. Only an approved PNG may subsequently be converted into SVG.

## Evidence

See the article’s references and [EVIDENCE_REGISTER.md](../../../research/EVIDENCE_REGISTER.md). Principal sources include Lewis et al. (2020), Brown et al. (2020), Wei et al. (2022), Liu et al. (2024), Li et al. (2024), Zhang et al. (2024), and current Anthropic context-window documentation.

## Publication record

| Channel | URL | Status | Date |
|---|---|---|---|
| DEV.to (English primary) | https://dev.to/donghp/prompting-vs-rag-vs-fine-tuning-vs-long-context-how-should-we-extend-an-llms-capabilities-55cl | Published | Not recorded |
| Viblo | | Not published | |
| LinkedIn | | Not published | |
| Medium | | Not published | |

## Change log

- 0.1.0 — Initial episode brief and research questions.
- 1.0.0 — Approved English manuscript prepared; research references reconciled with the Evidence Register.
- 1.0.1 — Replaced embedded image references with text-based Markdown diagrams. Legacy SVG drafts remain unapproved and unembedded.
- 2.0.0 — Adopted the author-supplied canonical 16-section manuscript, with expanded enterprise cases, architecture alternatives, cost and lifecycle analysis, evaluation methodology, engineering mistakes, and an expanded reference list.

