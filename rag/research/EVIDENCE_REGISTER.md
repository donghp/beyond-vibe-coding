# RAG Series — Evidence Register

**Purpose:** Track authoritative sources and the claims they can support. This is a curated starting register, not a claim that every episode has completed research.

| ID | Source | Type | Appropriate use | Caveat |
|---|---|---|---|---|
| SRC-001 | Lewis et al. (2020), [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) | Original research paper | Original RAG formulation; parametric and non-parametric memory; original experimental setup | Do not assume every modern retrieve-and-prompt product uses the original training architecture. |
| SRC-002 | [RAGAS Documentation](https://docs.ragas.io/) | Evaluation framework documentation | Metric definitions and framework implementation | Metrics and APIs evolve; use version-specific docs and validate metric suitability. |
| SRC-003 | [ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems](https://arxiv.org/abs/2311.09476) | Research paper | RAG evaluation dimensions and evaluation methodology | Research results depend on experimental setup and should not be generalized blindly. |
| SRC-004 | [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | Security guidance | Prompt injection and LLM application threat modeling | Verify the applicable edition and item numbering when writing. |
| SRC-005 | [Sentence Transformers: Retrieve & Re-Rank](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html) | Official project documentation | Bi-Encoder retrieval and Cross-Encoder reranking pattern | Implementation examples are framework-specific. |
| SRC-006 | [Qdrant Documentation](https://qdrant.tech/documentation/) | Official product documentation | Vector search, filtering, hybrid retrieval, indexing operations | Product-specific behavior; compare other systems where necessary. |
| SRC-007 | [Azure AI Search Documentation](https://learn.microsoft.com/en-us/azure/search/) | Official product documentation | Hybrid search, semantic ranking, index lifecycle | Azure implementation is not a universal architecture standard. |
| SRC-008 | [Weaviate Documentation](https://weaviate.io/developers/weaviate) | Official product documentation | Hybrid search and vector database concepts | Product-specific behavior. |
| SRC-009 | [Microsoft Learn: Retrieval-Augmented Generation](https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation) | Official technical documentation | RAG architecture and implementation concepts | Platform-specific details should be identified as such. |
| SRC-010 | [Google Cloud: Retrieval-Augmented Generation](https://cloud.google.com/use-cases/retrieval-augmented-generation) | Official technical overview | RAG concepts and application patterns | Vendor overview, not a neutral benchmark. |

| SRC-011 | Leung et al. (2026), [Classifying and Addressing the Diversity of Errors in Retrieval-Augmented Generation Systems](https://aclanthology.org/2026.eacl-long.147/) | Peer-reviewed research paper (EACL 2026) | RAG failure taxonomy, stage-oriented diagnosis, human annotations, reference pipeline, and diagnostic limitations | RAGEC reports 57.8% stage agreement and 40.3% error-type accuracy against human labels; distributions depend on dataset and pipeline. Review the [companion source repository](https://github.com/layer6ai-labs/rag-error-classification) and pin the exact commit/configuration before reproduction. |
| SRC-012 | [Layer6 AI Labs — RAG Error Classification source repository](https://github.com/layer6ai-labs/rag-error-classification) | Research code and annotated data | Inspect taxonomy implementation, stage prompts, classification logic, configurations, and released human-annotated examples | The public main branch is an implementation snapshot, not automatically the exact experimental commit. Check source/dataset licenses and reconcile paper parameters with code before reproducing results. |


| SRC-013 | Lewis et al. (2020), [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) | Original research paper (NeurIPS 2020) | Original RAG formulation; parametric/non-parametric memory; latent-document variants; original training setup | Specific jointly fine-tuned architecture; do not conflate with every modern frozen-LLM retrieve-and-prompt implementation. |
| SRC-014 | Liu et al. (2024), [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/) | Peer-reviewed research paper (TACL 2024) | Position sensitivity in long-context use; multi-document QA and key-value retrieval | Effects depend on model, task, context length, and evidence placement. |
| SRC-015 | Li et al. (2024), [Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach](https://aclanthology.org/2024.emnlp-industry.66/) | Peer-reviewed research paper (EMNLP 2024 Industry Track) | Comparative RAG/long-context evaluation and Self-Route hybrid approach | Conclusions are tied to selected datasets, models, budgets, and experimental settings. |
| SRC-016 | Zhang et al. (2024), [RAFT: Adapting Language Model to Domain Specific RAG](https://arxiv.org/abs/2403.10131) | Research paper / preprint | Retrieval-Augmented Fine-Tuning; training models to use relevant retrieved documents and ignore distractors | Verify publication/version status and experimental scope before final citation. |
| SRC-017 | [LangChain Docs — RAG with Deep Agents](https://docs.langchain.com/oss/python/deepagents/rag) | Official framework documentation | Skills-guided retrieval; rubric-checked grounding; todo-driven investigation; retrieve–offload–delegate | Version-sensitive implementation documentation, not neutral evidence of architectural superiority. Accessed 2026-11-30. |
| SRC-018 | ByteByteGo, [How RAG Enables AI For Your Data](https://blog.bytebytego.com/p/how-rag-enables-ai-for-your-data) | Practitioner engineering explainer | Enterprise RAG motivation; preparation and query-time stages; embeddings; architecture selection | Secondary source. Verify mechanisms and numeric recommendations against primary evidence. Published 2025-09-23. |
| SRC-019 | ByteByteGo, [EP169: RAG vs Agentic RAG](https://blog.bytebytego.com/p/ep169-rag-vs-agentic-rag) | Practitioner system-design explainer | High-level comparison of fixed retrieval flow and agent-directed retrieval/tool selection | Simplified overview, not a complete taxonomy or benchmark. Published 2025-06-28. |
| SRC-020 | ByteByteGo, [EP202: MCP vs RAG vs AI Agents](https://blog.bytebytego.com/p/ep202-mcp-vs-rag-vs-ai-agents) | Practitioner system-design explainer | High-level distinction between tool-interface protocol, runtime knowledge retrieval, and agent action loop | Useful layered model; RAG can also be composed as an agent tool. Published 2026-02-14. |
| SRC-021 | ByteByteGo, [How to Shrink a Language Model Without Making it Too Dumb](https://blog.bytebytego.com/p/how-to-shrink-a-language-model-without-295) | Practitioner engineering explainer | Quantization, pruning, knowledge distillation | Adjacent model-efficiency source, not a RAG source. Verify simplifications against original papers. Published 2026-09-01. |

## Evidence requirements

For each episode, add an episode-specific evidence table. Record:
- Claim or research question.
- Source ID and exact URL.
- Source version/date.
- What the source actually establishes.
- Limitations or conflicting evidence.
- Whether the claim is established, implementation-specific, empirical, or a recommendation.

Do not use this register as a substitute for reading the cited source. Re-check changing documentation when an episode is researched.
