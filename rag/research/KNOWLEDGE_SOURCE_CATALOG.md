# BVC RAG Knowledge Source Catalog
**Document ID:** BVC-RAG-KSC-001  
**Version:** 1.0.0  
**Status:** Research catalogue — initial curated baseline  
**Owner:** Dong Hong · Beyond Vibe Coding  
**Last reviewed:** 2026-11-30

> A curated map of knowledge sources for the RAG & Agentic RAG Learning Series. Source discovery is not source validation: every material claim must be checked against the exact source that supports it.

## 1. Purpose

This catalogue maps durable knowledge sources across RAG foundations, retrieval engineering, evaluation, production operations, security, and Agentic RAG. It complements `EVIDENCE_REGISTER.md`, which tracks sources and the claims they can support.

## 2. Source authority levels

| Level | Source class | Appropriate use | Limitation |
|---|---|---|---|
| A | Peer-reviewed papers and original research | Scientific mechanisms, empirical results, methods and limitations | Findings are bounded by their study design |
| A | Standards, protocols and security guidance | Normative requirements and threat models | Only within the standard's stated scope |
| B | Official framework/product documentation and source code | Version-specific implementation behavior and APIs | Does not prove universal superiority |
| B | Reproducible code, datasets and benchmarks | Inspecting and reproducing methods | Requires license, commit and environment verification |
| C | Reputable practitioner explainers | Intuition, architecture overview, research discovery | Not sole evidence for material scientific claims |
| D | Community posts and discussions | Leads and practitioner experience | Must be independently corroborated |

## 3. Primary research and academic sources

| ID | Source | Topics | Recommended use / caveat |
|---|---|---|---|
| KSC-A01 | Lewis et al. (2020), [Original RAG](https://arxiv.org/abs/2005.11401) | Parametric/non-parametric memory; original end-to-end RAG | Historical foundation; differs from many modern frozen-LLM RAG systems |
| KSC-A02 | Liu et al. (2024), [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/) | Long-context evidence position and utilization | RAG-002/010; task and model dependent |
| KSC-A03 | Li et al. (2024), [RAG or Long-Context LLMs?](https://aclanthology.org/2024.emnlp-industry.66/) | RAG/long-context comparison and Self-Route | RAG-002/010; results tied to tested settings |
| KSC-A04 | Zhang et al. (2024), [RAFT](https://arxiv.org/abs/2403.10131) | Retrieval-Augmented Fine-Tuning | Distinguish trained method from generic fine-tuning |
| KSC-A05 | Leung et al. (2026), [RAGEC](https://aclanthology.org/2026.eacl-long.147/) | RAG error taxonomy and diagnosis | RAG-011, 016–019; use BVC's critical review |
| KSC-A06 | [ARES](https://arxiv.org/abs/2311.09476) | Automated RAG evaluation | RAG-016; inspect evaluator and experimental assumptions |
| KSC-A07 | [Stanford Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/) | Retrieval, ranking, evaluation fundamentals | RAG-011–016; distinguish classic IR metrics from RAG judge metrics |
| KSC-A08 | Li et al. (2025), [RAG-Reasoning Survey](https://aclanthology.org/2025.findings-emnlp.648/) | Reasoning-enhanced RAG and Agentic RAG | RAG-020–024; follow cited primary work |
| KSC-A09 | Abootorabi et al. (2025), [Multimodal RAG Survey](https://aclanthology.org/2025.findings-acl.861/) | Text/image/audio/video retrieval | Possible future multimodal modules; follow primary papers |
| KSC-A10 | [Retrieved But Not Reliable](https://aclanthology.org/2026.findings-emnlp.1269/) | RAG attacks and defenses | RAG-018; combine with threat modelling and standards |
| KSC-A11 | Deng et al. (2026), [Data-Centric Perspectives on Agentic RAG](https://aclanthology.org/2026.findings-acl.78/) | Data lifecycle, tasks and evaluation for Agentic RAG | RAG-020–024; inspect source datasets |
| KSC-A12 | Yan et al. (2024), [CRAG](https://arxiv.org/abs/2401.15884) | Retrieval evaluator and corrective actions | RAG-011/015/020; results are setup-specific |
| KSC-A13 | Asai et al. (2023), [Self-RAG](https://arxiv.org/abs/2310.11511) | Adaptive retrieval and learned self-reflection | Not equivalent to prompt-only self-critique |
| KSC-A14 | Gao et al. (2022), [HyDE](https://arxiv.org/abs/2212.10496) | Hypothetical document embeddings | Hypothetical text is a retrieval pivot, not evidence |
| KSC-A15 | Edge et al. (2024), [GraphRAG](https://arxiv.org/abs/2404.16130) | Entity graph and local-to-global summarization | One specific GraphRAG approach, not all graph retrieval |

## 4. Official framework, product and standards documentation

| ID | Source | Topics | Recommended use / caveat |
|---|---|---|---|
| KSC-B01 | [LangChain — RAG with Deep Agents](https://docs.langchain.com/oss/python/deepagents/rag) | Skills-guided retrieval, rubric-checked grounding, todo-driven investigation, retrieve–offload–delegate | Implementation-specific, version-sensitive. Read current API docs and pin package versions. Accessed 2026-11-30. |
| KSC-B02 | [LangChain — Deep Agents overview](https://docs.langchain.com/oss/python/deepagents) | Agent runtime, tools and context-management primitives | Official docs; version-sensitive |
| KSC-B03 | [LangGraph documentation](https://docs.langchain.com/oss/python/langgraph/overview) | Stateful graph workflows, persistence and checkpoints | Framework-specific semantics |
| KSC-B04 | [RAGAS documentation](https://docs.ragas.io/) | Evaluation metrics and framework usage | Version changes; validate metric suitability |
| KSC-B05 | [Sentence Transformers Retrieve & Re-Rank](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html) | Bi-encoder and cross-encoder pattern | Implementation example, not neutral benchmark |
| KSC-B06 | [Qdrant documentation](https://qdrant.tech/documentation/) | Vector search, filtering and hybrid retrieval | Product-specific |
| KSC-B07 | [Microsoft Learn — RAG](https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation) | Enterprise RAG architecture | Azure-specific details |
| KSC-B08 | [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | LLM security and prompt injection | Verify edition and item numbering |
| KSC-B09 | [Azure indexer run/reset](https://learn.microsoft.com/en-us/azure/search/search-howto-run-reset-indexers) | Change detection and incremental synchronization | Azure AI Search-specific |
| KSC-B10 | [Azure index projections](https://learn.microsoft.com/en-us/azure/search/search-how-to-define-index-projections) | Parent/child chunk lifecycle | Azure-specific behavior |
| KSC-B11 | [Azure changed/deleted blobs](https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-changed-deleted) | Deletion tracking | Blob Storage-specific |
| KSC-B12 | [Azure AI Search indexer overview](https://learn.microsoft.com/en-us/azure/search/search-indexer-overview) | Indexer processing and change tracking | Azure-specific |
| KSC-B13 | [Azure SharePoint indexer](https://learn.microsoft.com/en-us/azure/search/search-how-to-index-sharepoint-online) | Incremental indexing and ACL ingestion | Check current API/preview limitations |

## 5. Practitioner and system-design explainers

These sources help build intuition and discover questions. They must not be the sole support for important scientific or empirical claims.

| ID | Source | Topics | Recommended use / caveat |
|---|---|---|---|
| KSC-C01 | ByteByteGo, [How RAG Enables AI For Your Data](https://blog.bytebytego.com/p/how-rag-enables-ai-for-your-data) | Enterprise RAG overview | Secondary explainer; verify numeric/default recommendations |
| KSC-C02 | ByteByteGo, [EP169: RAG vs Agentic RAG](https://blog.bytebytego.com/p/ep169-rag-vs-agentic-rag) | Fixed retrieval vs agent-directed retrieval/tool use | High-level comparison; expand with primary sources |
| KSC-C03 | ByteByteGo, [EP202: MCP vs RAG vs AI Agents](https://blog.bytebytego.com/p/ep202-mcp-vs-rag-vs-ai-agents) | Tool protocol vs retrieval vs agent loop | Simplified layered model; RAG can be an agent tool |
| KSC-C04 | ByteByteGo, [How to Shrink a Language Model Without Making it Too Dumb](https://blog.bytebytego.com/p/how-to-shrink-a-language-model-without-295) | Quantization, pruning and distillation | Adjacent model-efficiency material, not a RAG source |
| KSC-C05 | ByteByteGo, [EP169: RAG vs Agentic RAG](https://blog.bytebytego.com/p/ep169-rag-vs-agentic-rag) | Agentic architecture overview and diagram discovery | Duplicate topic retained as an explicit requested source; use KSC-C02 as canonical catalogue entry |

## 6. Episode routing

| Episode | Priority knowledge groups |
|---|---|
| RAG-001–004 | KSC-A01–A04, KSC-B01, KSC-C01–C03 |
| RAG-005–010 | KSC-A02–A03, KSC-A09, KSC-B06–B07, KSC-B09–B13 |
| RAG-011–015 | KSC-A05–A07, KSC-A12, KSC-A14, KSC-B04–B06 |
| RAG-016–019 | KSC-A05–A06, KSC-A10, KSC-B04, KSC-B08–B13 |
| RAG-020–024 | KSC-A08, KSC-A11, KSC-A13, KSC-A15, KSC-B01–B03, KSC-C02–C03 |

A routing entry is a starting point, not completed research. Each episode requires an evidence table tied to exact claims, source sections and limitations.

## 7. Source discovery protocol

1. Search academic literature with precise research questions.
2. Follow citation chains from foundational work.
3. Verify venue, DOI, publication date, versions and corrections.
4. Read official documentation for the implementation being described.
5. Inspect source code and pin commits when implementation details matter.
6. Check dataset, code and asset licenses.
7. Use practitioner explainers as discovery aids, then verify.
8. Search for negative results, counter-evidence and alternative explanations.
9. Add accepted sources to `EVIDENCE_REGISTER.md`.
10. Preserve source scope, limitations, access date and episode relevance.

## 8. Evidence quality requirements

For each material claim record:
- Exact claim.
- Source ID and URL.
- Publication/version/access date.
- Source type and authority.
- Exact section/page/code location.
- What the source directly establishes.
- BVC inference or recommendation, separately labeled.
- Limitations and conflicting evidence.
- Relevant episode.

A catalogue link is not proof that a source supports a claim. Read the source itself.

## 9. Maintenance

- Re-check live documentation when an episode is researched.
- Preserve dated source snapshots rather than overwriting historical versions.
- Move broken/superseded links to a deprecated section with a reason; do not silently erase research history.
- Keep the catalogue curated rather than turning it into an unreviewed link dump.

---

*Dong Hong · Beyond Vibe Coding*

**Learn continuously. Understand deeply. Build thoughtfully. Improve every day.**

**AI is a tool. Engineering is our capability.**

Copyright © 2026 **Dong Hong · Beyond Vibe Coding**. All rights reserved.
