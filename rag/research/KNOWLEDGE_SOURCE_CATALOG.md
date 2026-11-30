# BVC RAG Knowledge Source Catalog
**Document ID:** BVC-RAG-KSC-001  
**Version:** 1.0.0  
**Status:** Research catalogue — initial curated baseline  
**Owner:** Dong Hong · Beyond Vibe Coding  
**Last reviewed:** 2026-11-30

> A curated map of knowledge sources for the RAG & Agentic RAG Learning Series. Source discovery is not source validation: every material claim must be checked against the exact source that supports it.

## 1. Purpose

This catalogue provides a durable, episode-aware map of high-value knowledge for studying RAG, retrieval engineering, evaluation, production systems, and Agentic RAG.

It has four purposes:
1. Preserve authoritative and useful sources between ChatGPT windows.
2. Distinguish primary research from official implementation documentation and practitioner explainers.
3. Record what each source can and cannot support.
4. Guide future source discovery without treating search results or popularity as proof.

This file complements, but does not replace:
- `EVIDENCE_REGISTER.md`: claim-oriented source records used in articles.
- `RESEARCH_METHOD.md`: research principles and source hierarchy.
- Episode-specific evidence tables: claim-to-source traceability for each manuscript.

## 2. Source authority levels

| Level | Source class | Appropriate use | What it cannot establish by itself |
|---|---|---|---|
| A | Peer-reviewed papers, original research, academic proceedings | Scientific mechanisms, experimental methods, measured results, stated limitations | Universal performance beyond studied settings |
| A | Official standards, protocols, security guidance | Normative requirements, protocol semantics, security controls | Performance claims outside the standard's scope |
| B | Official framework/model/database documentation and source code | Actual product behavior, APIs, version-specific patterns and constraints | Neutral superiority over alternatives |
| B | Reproducible datasets, benchmarks, code and artifacts | Inspecting or reproducing a method under pinned conditions | Validity without dataset, license, commit and setup verification |
| C | Reputable engineering explainers and system-design publications | Intuition, architecture overviews, design questions, diagram inspiration | Material scientific claims without primary corroboration |
| D | Community posts, discussions, personal blogs | Discovering edge cases, practitioner experience, leads for further investigation | Sole evidence for material technical claims |

A source can be authoritative for one claim and weak for another. Always classify the claim, not just the publisher.

## 3. Curated academic and primary research sources

| ID | Source | Main topics | Recommended use / caveat |
|---|---|---|---|
| KSC-A01 | Lewis et al. (2020), [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) | Original RAG formulation; parametric/non-parametric memory; latent retrieved documents; end-to-end fine-tuning | Essential historical foundation. Do not equate this architecture with every modern frozen-LLM retrieve-and-prompt implementation. |
| KSC-A02 | Liu et al. (2024), [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/) | Evidence position, long-context utilization, multi-document QA, key-value retrieval | RAG-010 and RAG-002. Results are task/model/context dependent, not a universal fixed penalty. |
| KSC-A03 | Li et al. (2024), [Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach](https://aclanthology.org/2024.emnlp-industry.66/) | RAG vs long context, cost/quality comparison, Self-Route | RAG-002 and RAG-010. Report conclusions only with the paper's dataset/model/budget context. |
| KSC-A04 | Zhang et al. (2024), [RAFT: Adapting Language Model to Domain Specific RAG](https://arxiv.org/abs/2403.10131) | Retrieval-Augmented Fine-Tuning; distractor documents; domain-specific open-book QA | RAG-002, RAG-003, later retrieval/generation discussions. Verify publication/version status and experimental scope before final citation. |
| KSC-A05 | Leung et al. (2026), [Classifying and Addressing the Diversity of Errors in RAG Systems](https://aclanthology.org/2026.eacl-long.147/) | RAGEC taxonomy; labeled error data; stage attribution; auto-evaluation | RAG-011, RAG-016–019. BVC's detailed source-grounded review is in `EXTERNAL_RESEARCH_REVIEW_LAYER6_RAG_ERROR_CLASSIFICATION.md`. |
| KSC-A06 | [ARES: An Automated Evaluation Framework for RAG Systems](https://arxiv.org/abs/2311.09476) | RAG evaluation framework and evaluation dimensions | RAG-016. Read the paper's evaluator training and experimental setup; do not collapse its metrics into generic retrieval metrics. |
| KSC-A07 | [Introduction to Information Retrieval — Stanford](https://nlp.stanford.edu/IR-book/) | Inverted indexes, ranking, evaluation, precision/recall, relevance | RAG-011–016. Foundational IR reference; distinguish IR metrics from RAG-specific judge metrics. |



## 3A. Additional primary research and surveys discovered (2026-11-30)

| ID | Source | Main topics | Recommended use / caveat |
|---|---|---|---|
| KSC-A08 | Li et al. (2025), [A Survey of RAG-Reasoning Systems in Large Language Models](https://aclanthology.org/2025.findings-emnlp.648/) | Reasoning-enhanced RAG; RAG-enhanced reasoning; synergized RAG–reasoning; agentic search/thought interleaving | RAG-015 and RAG-020–024. Survey taxonomy; use its cited primary papers for detailed mechanism claims. |
| KSC-A09 | Abootorabi et al. (2025), [Ask in Any Modality: A Comprehensive Survey on Multimodal RAG](https://aclanthology.org/2025.findings-acl.861/) | Multimodal RAG across text, images, audio, video; cross-modal alignment; data, metrics, evaluation, fusion and generation | Future multimodal expansion and RAG-005–010. Survey, not a substitute for individual model/system papers. |
| KSC-A10 | [Retrieved But Not Reliable: A Survey on Attacks, and Defenses in RAG](https://aclanthology.org/2026.findings-emnlp.1269/) | Corpus poisoning, backdoors, privacy leakage, fairness, pipeline-aware attack/defense | RAG-018. Use exact threat models and defense assumptions; complement with applicable security standards and system-specific threat modelling. |
| KSC-A11 | Deng et al. (2026), [Data-Centric Perspectives on Agentic RAG: A Survey](https://aclanthology.org/2026.findings-acl.78/) | Agentic RAG data lifecycle, task construction, evaluation data, training data and benchmarks | RAG-020–024. Survey focus is data-centric; inspect the cited task datasets and benchmarks before adopting conclusions. |
| KSC-A12 | Yan et al. (2024), [Corrective Retrieval Augmented Generation](https://arxiv.org/abs/2401.15884) | Retrieval-quality evaluator; confidence-triggered corrective actions; web-search fallback; decompose/recompose | RAG-011, RAG-015, RAG-020. Preprint/paper; do not treat its reported experiments as universal gains. |
| KSC-A13 | Asai et al. (2023), [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511) | Adaptive retrieval, reflection tokens, critique of retrieved passages and generated outputs | RAG-020/021 and links to RAG-016/017. A trained framework, not merely a prompt pattern. |
| KSC-A14 | Gao et al. (2022), [Precise Zero-Shot Dense Retrieval without Relevance Labels (HyDE)](https://arxiv.org/abs/2212.10496) | Hypothetical Document Embeddings; generated hypothetical document as retrieval pivot | RAG-015. Hypothetical text is not evidence; it is encoded to locate real corpus documents. |
| KSC-A15 | Edge et al. (2024), [From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130) | Entity graph construction, community summaries, local and global corpus-level questions | RAG-023. Distinguish Microsoft's GraphRAG implementation/pipeline from graph retrieval as a broad concept. |

## ACL Anthology — academic research source family

[ACL Anthology](https://aclanthology.org/) is a bibliographic and full-text discovery library for computational linguistics and natural language processing research. Use it as a research-discovery and primary-paper access channel, not as a substitute for evaluating each paper's venue, track, review model, publication status, version, and limitations.

For this series, relevant ACL Anthology records include:
- Leung et al. (2026), EACL 2026 — RAG error classification and diagnosis (SRC-011).
- Liu et al. (2024), TACL — long-context evidence-position effects (SRC-014).
- Li et al. (2024), EMNLP Industry Track — RAG versus long-context systems (SRC-015).
- Li et al. (2025), Findings of EMNLP — RAG-reasoning systems survey (SRC-022).
- Abootorabi et al. (2025), Findings of ACL — multimodal RAG survey (SRC-023).
- *Retrieved But Not Reliable* (2026), Findings of EMNLP — attacks and defenses in RAG (SRC-024).
- Deng et al. (2026), Findings of ACL — data-centric Agentic RAG survey (SRC-025).

**Research rule:** cite the individual paper and its exact proceedings/track record. Do not cite the ACL Anthology homepage as evidence for a technical claim. Use the paper itself, its appendices, datasets, code, and cited primary studies as appropriate. A paper's presence in the Anthology does not remove the need to inspect its review track, version, methodology, or scope.
## 4. Official documentation and implementation sources

| ID | Source | Main topics | Recommended use / caveat |
|---|---|---|---|
| KSC-B01 | [LangChain Docs — RAG with Deep Agents](https://docs.langchain.com/oss/python/deepagents/rag) | Skills-guided retrieval; rubric-checked grounding; todo-driven investigation; retrieve–offload–delegate | RAG-020–024 and implementation comparisons. Version-sensitive official docs, not a universal architecture standard. Accessed 2026-11-30. |
| KSC-B02 | [LangChain Docs — Deep Agents overview](https://docs.langchain.com/oss/python/deepagents) | Agent runtime primitives, context management, subagents, tools | RAG-020–024. Verify exact release/version and API stability. |
| KSC-B03 | [LangGraph documentation](https://docs.langchain.com/oss/python/langgraph/overview) | Stateful graph orchestration, nodes, edges, persistence, workflows | RAG-022. Framework-specific semantics and versions must be pinned. |
| KSC-B04 | [RAGAS documentation](https://docs.ragas.io/) | RAG evaluation metrics and framework usage | RAG-016. Definitions and APIs evolve; verify exact version and evaluate metric validity. |
| KSC-B05 | [Sentence Transformers — Retrieve & Re-Rank](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html) | Bi-encoder retrieval and cross-encoder reranking | RAG-014. Official project pattern, not a neutral benchmark. |
| KSC-B06 | [Qdrant documentation](https://qdrant.tech/documentation/) | Vector search, filtering, hybrid retrieval, indexing | RAG-009, RAG-013, RAG-019. Product-specific behavior. |
| KSC-B07 | [Microsoft Learn — RAG](https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation) | Enterprise RAG architecture and implementation | RAG-001, RAG-004, RAG-019. Platform-specific; check current product naming and API details. |
| KSC-B08 | [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | Prompt injection, sensitive information, LLM application threats | RAG-018 and security across all phases. Verify applicable edition and item names. |

## 5. Practitioner and system-design explainers

These sources are valuable for building intuition, locating architecture patterns, discovering visual explanations, and identifying questions. They are secondary sources. Verify technical details with research papers, standards, official documentation, or source code.

| ID | Source | Main topics | Recommended use / caveat |
|---|---|---|---|
| KSC-C01 | ByteByteGo, [How RAG Enables AI For Your Data](https://blog.bytebytego.com/p/how-rag-enables-ai-for-your-data) (2025-09-23) | Enterprise motivation; offline preparation and online query processing; embeddings; architecture selection | Introductory orientation for RAG-001/004 and future explainers. Treat fixed chunk-size/Top-K suggestions as examples, not defaults for all corpora. |
| KSC-C02 | ByteByteGo, [EP169: RAG vs Agentic RAG](https://blog.bytebytego.com/p/ep169-rag-vs-agentic-rag) (2025-06-28) | Fixed retrieval flow vs agent-directed tool/retrieval strategy | RAG-020/021. High-level system-design explanation; expand and qualify distinctions with primary sources and working implementations. |
| KSC-C03 | ByteByteGo, [EP202: MCP vs RAG vs AI Agents](https://blog.bytebytego.com/p/ep202-mcp-vs-rag-vs-ai-agents) (2026-02-14) | Tool interface/protocol vs runtime knowledge retrieval vs agent action loop | RAG-020–024. Helpful layered mental model; the claim that RAG never participates in action workflows is simplified because an agent can invoke RAG as a tool. |
| KSC-C04 | ByteByteGo, [How to Shrink a Language Model Without Making it Too Dumb](https://blog.bytebytego.com/p/how-to-shrink-a-language-model-without-295) (2026-09-01) | Quantization, pruning, knowledge distillation | Adjacent reference for model efficiency, not a RAG source. Verify numerical and technical simplifications against original papers before reuse. |


## 5A. Additional official implementation references — indexing lifecycle

| ID | Source | Main topics | Recommended use / caveat |
|---|---|---|---|
| KSC-B09 | Microsoft Learn, [Run or Reset Indexers](https://learn.microsoft.com/en-us/azure/search/search-howto-run-reset-indexers) | High-water marks, incremental change detection, reset/reprocessing | RAG-006 and RAG-019. Azure AI Search-specific behavior; deletion handling must be checked separately. Accessed 2026-11-30. |
| KSC-B10 | Microsoft Learn, [Index Projections — Content Lifecycle](https://learn.microsoft.com/en-us/azure/search/search-how-to-define-index-projections) | Parent/child projected chunks, updates, deletions and propagation | RAG-006 and RAG-019. Azure implementation specifics; note index push/manual update behavior. Accessed 2026-11-30. |
| KSC-B11 | Microsoft Learn, [Changed and Deleted Blobs](https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-changed-deleted) | Soft delete, deletion detection and orphan-index prevention | RAG-019. Blob Storage-specific; deletion tracking must be deliberately configured and tested. Accessed 2026-11-30. |
| KSC-B12 | Microsoft Learn, [Azure AI Search Indexer Overview](https://learn.microsoft.com/en-us/azure/search/search-indexer-overview) | Indexing stages, data source change detection, document cracking | RAG-005, RAG-006, RAG-019. Azure-specific architecture and supported data-source behavior. Accessed 2026-11-30. |
| KSC-B13 | Microsoft Learn, [SharePoint Online Indexer](https://learn.microsoft.com/en-us/azure/search/search-how-to-index-sharepoint-online) | Incremental SharePoint indexing, deletion detection, ACL ingestion | RAG-006, RAG-018, RAG-019. Some capabilities described are preview/version-specific; check API version and limitations. Accessed 2026-11-30. |

## 6. Episode-to-source routing map

| Episode | Priority source groups | Questions to investigate |
|---|---|---|
| RAG-001 | KSC-A01, KSC-B07, KSC-C01 | What is the problem; original vs modern RAG; indexing/retrieval/generation boundaries |
| RAG-002 | KSC-A01–A04, KSC-C04 | Prompting vs retrieval vs parameter adaptation vs context size; combinations and alternatives |
| RAG-003 | KSC-A01, KSC-A04 | Parametric and non-parametric memory; where knowledge resides and how it changes |
| RAG-004 | KSC-A01, KSC-B07, KSC-C01 | Offline ingestion vs online query path; trust and authorization boundaries |
| RAG-005–006 | KSC-B07, KSC-B06, primary data engineering sources to be added | Source connectors, parsing, metadata, provenance, version and access lifecycle |
| RAG-007 | KSC-A05, KSC-A07, code/dataset studies to be added | Chunk boundary failure, tokenizer units, structural preservation |
| RAG-008–009 | KSC-A07, KSC-B06, embedding-model papers/docs to be added | Representation, similarity, index algorithms, sparse/dense trade-offs |
| RAG-010 | KSC-A02–A03, KSC-B01 | Context budget, evidence position, long-context routing, offloading, compression |
| RAG-011 | KSC-A05, BVC RAGEC review, BVC diagnosis standard | Stage-specific diagnosis and root-cause evidence |
| RAG-012–015 | KSC-A07, KSC-B05–B06, additional primary IR papers to be added | Retrieval, BM25, fusion, reranking, diversity and query transformation |
| RAG-016 | KSC-A05–A07, KSC-B04 | Evaluation design, judge reliability, gold sets, metrics and uncertainty |
| RAG-017 | KSC-A05, KSC-B07–B08 | Freshness, provenance, claim support, citations, abstention |
| RAG-018 | KSC-B08 and applicable security standards | Authorization, tenant isolation, indirect prompt injection, data exposure |
| RAG-019 | KSC-A05, KSC-B01, KSC-B03, product docs | Index lifecycle, observability, versioning, rollback and operations |
| RAG-020–024 | KSC-A05, KSC-B01–B03, KSC-C02–C03 | Agentic retrieval, tool selection, state, orchestration, graph retrieval, control |

This routing map is a starting point. A target episode still requires fresh research and an episode-specific evidence table.

## 7. Source discovery protocol

For each new episode:
1. Search the academic literature using exact technical questions and terminology.
2. Follow citation chains from foundational papers to later work.
3. Check proceedings metadata, DOI, publication status, errata, and version.
4. Inspect official documentation for the implementation behavior being discussed.
5. When code is important, inspect the implementation and pin a commit or release.
6. Record dataset and artifact licenses before use.
7. Use practitioner explainers to discover useful questions and diagrams, not to substitute for primary evidence.
8. Search for counter-evidence, negative results, limitations, and alternative explanations.
9. Add accepted sources to `EVIDENCE_REGISTER.md` with source scope and caveat.
10. Update this catalogue only when the source has durable value across episodes.

## 8. Evidence quality record

For every material claim, record:
- Claim ID and exact statement.
- Evidence source ID and exact URL.
- Source version/publication date/access date.
- Source type and authority level.
- What the source directly establishes.
- What is inferred or recommended by BVC.
- Limitations, conflicts, and generalization boundary.
- Relevant episode(s).

A link in this catalogue is not itself evidence that the source supports a particular claim. Read the exact cited section or paper before using it.

## 9. Maintenance

- Re-check live documentation when an episode is researched.
- Keep dated snapshots or converted source notes separate from original content.
- Do not overwrite an earlier source snapshot when the source changes; preserve version and access date.
- Move broken or superseded references to a deprecated section with explanation rather than silently deleting their research history.
- Keep the catalogue curated; do not turn it into an unreviewed link dump.

---

*Dong Hong · Beyond Vibe Coding*

**Learn continuously. Understand deeply. Build thoughtfully. Improve every day.**

**AI is a tool. Engineering is our capability.**

Copyright © 2026 **Dong Hong · Beyond Vibe Coding**. All rights reserved.
