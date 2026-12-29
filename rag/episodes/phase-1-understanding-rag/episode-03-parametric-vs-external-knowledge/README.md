# RAG-003 — Parametric vs. External Knowledge

**Subtitle:** Where Does an AI System's Knowledge Actually Come From?  
**Phase:** I — Understanding RAG  
**Status:** Published on DEV.to  
**Author:** Dong Hong · Beyond Vibe Coding  
**Primary publication:** [Read RAG-003 on DEV.to](https://dev.to/donghp/rag-003-parametric-vs-external-knowledge-where-does-an-ai-systems-knowledge-actually-come-from-345)

## Central question

Where does an AI system's usable knowledge come from, how is it represented, and how can it be updated, governed, and controlled?

## Learning objectives

- Explain parametric knowledge represented in learned model parameters.
- Explain in-context knowledge supplied at inference time, including prompts, conversation history, retrieved passages, and tool outputs.
- Explain external knowledge stored outside model parameters in documents, databases, indexes, APIs, and other systems.
- Distinguish pretraining, fine-tuning, retrieval, tool access, and knowledge editing.
- Understand freshness, provenance, authorization, source precedence, conflict handling, and abstention.
- Distinguish the original end-to-end RAG formulation from modern retrieve-and-prompt application patterns.
- Understand how these boundaries inform a conceptual enterprise RAG architecture.

## Article coverage

The published article develops the topic through:

1. Parametric knowledge and the limits of treating model weights as a database.
2. In-context knowledge and the inference-time context boundary.
3. External knowledge sources and retrieval/tool access.
4. Original RAG: parametric and non-parametric memory.
5. Pretraining, fine-tuning, retrieval, tool access, and knowledge editing.
6. Knowledge freshness and document lifecycle.
7. Provenance, source authority, conflict resolution, and abstention.
8. Authorization and access-control boundaries.
9. Knowledge editing and its limitations.
10. A conceptual production-aware enterprise RAG architecture.
11. Common misconceptions, engineering checklist, and key takeaways.

## Key conceptual distinctions

| Knowledge form | Where it resides or enters | Main engineering concern |
|---|---|---|
| Parametric | Learned model parameters | Knowledge limits, update behavior, and lack of native source-level provenance |
| In-context | Runtime prompt and context window | Trust boundaries, context limits, conflicts, and prompt injection |
| External | Documents, databases, indexes, APIs, and other governed sources | Freshness, authority, provenance, authorization, and lifecycle |

These categories describe different roles in an AI system. In-context information is not a persistent knowledge store, and external knowledge is not limited to vector databases.

## Visual assets used in the published article

The article uses three branded conceptual figures:

- **Figure 1 — Three Forms of Knowledge:** parametric, in-context, and external knowledge.
- **Figure 2 — Original RAG vs. Retrieve-and-Prompt:** original end-to-end RAG compared with a common modern application pattern.
- **Figure 3 — Enterprise RAG Architecture:** seven conceptual stages, access control, optional no-external-retrieval routing, application boundary, and bounded feedback to routing/retrieval.

The figures are explanatory conceptual diagrams, not universal implementation blueprints. The enterprise architecture is one possible organization of responsibilities; real systems may combine, separate, or reorder components.

## Publication record

| Channel | URL | Status | Date |
|---|---|---|---|
| DEV.to (English primary) | https://dev.to/donghp/rag-003-parametric-vs-external-knowledge-where-does-an-ai-systems-knowledge-actually-come-from-345 | Published | Not recorded |
| Viblo | — | Not recorded | — |
| Medium | — | Not recorded | — |
| LinkedIn | — | Not recorded | — |

## Relationship to adjacent episodes

- **Previous:** [RAG-002 — Prompting vs. RAG vs. Fine-Tuning vs. Long Context](https://dev.to/donghp/prompting-vs-rag-vs-fine-tuning-vs-long-context-how-should-we-extend-an-llms-capabilities-55cl)
- **Next:** RAG-004 — How a Question Flows Through RAG

RAG-002 compares ways to extend an LLM application. RAG-003 then examines where knowledge resides and how it enters an AI system. RAG-004 will trace the query-time path through a RAG application.

## Further reading and source governance

The article's technical claims should be read with the scope and limitations of their cited sources. The repository-wide [Research Method](../../../research/RESEARCH_METHOD.md) and [Evidence Register](../../../research/EVIDENCE_REGISTER.md) remain the governing references for claim provenance and source evaluation.

## Brand and book

*Dong Hong · Beyond Vibe Coding*

**Learn continuously. Understand deeply. Build thoughtfully. Improve every day.**

**AI is a tool. Engineering is our capability.**

[Beyond Vibe Coding — Google Play Books](https://play.google.com/store/books/details?id=geQaEgAAQBAJ)

Copyright © 2026 **Dong Hong · Beyond Vibe Coding**. All rights reserved.
