# Beyond Vibe Coding — RAG Research Method

**Document ID:** BVC-RAG-RES-001  
**Version:** 1.0.0  
**Status:** Active editorial standard  
**Owner:** Dong Hong

## 1. Purpose

This method governs research, technical explanation, evidence handling, and writing for the RAG & Agentic RAG Learning Series.

The goal is to help readers understand the computer science and engineering mechanisms behind retrieval-augmented systems—not merely to connect frameworks or reproduce vendor tutorials.

## 2. Research principles

1. **Understand the problem.** State the problem, workload, assumptions, and constraints before proposing an architecture.
2. **Discover the mechanism.** Explain what each component does and why it exists.
3. **Verify the evidence.** Prefer original research, official technical documentation, standards, source code, and reproducible experiments.
4. **Build intuition.** Use examples and diagrams without removing important caveats.
5. **Apply engineering.** Explain trade-offs involving quality, latency, cost, security, complexity, and maintainability.

## 3. Source hierarchy

Use sources in this order, subject to relevance:

1. Peer-reviewed research papers and original technical papers.
2. Official standards and security guidance (for example, OWASP).
3. Official product and framework documentation for implementation-specific behavior.
4. Maintainer-authored technical articles and source repositories.
5. Reputable engineering publications and practitioner case studies.
6. Community discussions as leads, not sole proof of material technical claims.

A vendor document can establish what that vendor's product supports; it does not establish that the approach is universally best.
Research-channel interpretation:
- ACL Anthology is a discovery/library channel for individual academic papers. Cite and evaluate the individual paper, venue, track, version, and methodology; do not use the Anthology homepage as technical evidence.
- LangChain official documentation supports claims about the documented LangChain/Deep Agents implementation and its versioned APIs, not universal claims about RAG or agentic architecture.
- ByteByteGo is a practitioner/system-design explainer useful for intuition, diagrams, and discovery. It is secondary evidence and cannot be the sole support for material scientific, empirical, or normative claims.
- Microsoft Learn indexing-lifecycle documentation supports Azure AI Search-specific behavior. Do not generalize its incremental indexing, deletion, or index-projection semantics to other products without separate evidence.


## 3A. Mandatory multi-layer research process for every episode

Apply this process to every one of the 24 episodes. It is a research workflow, not a requirement to cite a fixed number of sources. Depth is demonstrated by claim coverage, mechanism-level understanding, triangulation, and explicit treatment of uncertainty—not by accumulating links.

### Layer 0 — Decompose the episode question
- State the engineering problem, workload, actors, data, constraints, and intended learning outcome.
- Convert the topic into answerable research questions and a claim inventory.
- Define scope, exclusions, terminology, prerequisites, and episode boundaries.
- Identify what would count as evidence that supports or falsifies each important claim.

### Layer 1 — Academic and primary research
- Search original papers, peer-reviewed proceedings, journal articles, dissertations where appropriate, and technically substantive preprints.
- Use ACL Anthology as a key discovery and access channel for NLP/RAG literature; inspect each paper's exact venue, track, review status, publication record, version, appendices, and cited work.
- Follow backward and forward citations. Read foundational work before relying on later summaries.
- Separate a paper's actual contribution and experimental findings from the authors' interpretation and from BVC's synthesis.

### Layer 2 — Standards, specifications, and security guidance
- Inspect applicable standards, protocol specifications, security guidance, and formal API/protocol definitions.
- Use the source that governs the precise normative claim. Record edition/version and effective date where applicable.
- Distinguish mandatory requirements from recommendations, examples, and vendor-specific behavior.

### Layer 3 — Official implementation documentation and source code
- Inspect official framework/product documentation for implementation-specific behavior, configuration, API contracts, and limitations.
- LangChain Deep Agents RAG documentation is an implementation case study for its documented retrieval, grounding, investigation, and delegation patterns; pin package/API versions before implementation claims.
- For incremental indexing, inspect the relevant official product documentation for change detection, high-water marks, upserts, deletion tracking, chunk projections, ACL changes, reset/re-index behavior, and rollback. Microsoft Azure AI Search sources are Azure-specific; corroborate other platforms independently.
- Where source code matters, inspect the exact repository and pin a commit or release, not an unversioned memory of implementation behavior.

### Layer 4 — Data, benchmarks, and reproducible artifacts
- Inspect datasets, evaluation sets, annotation guidelines, benchmark code, model cards, and experiment configurations.
- Record provenance, licensing, sampling, label quality, data leakage risks, baseline selection, metrics, uncertainty, and reproducibility constraints.
- Reproduce material results when feasible. Otherwise state what could and could not be reproduced and why.

### Layer 5 — Practitioner and system-design perspectives
- Use ByteByteGo and other reputable practitioner explainers to build intuition, discover architecture patterns, and identify questions or diagrams worth investigating.
- Trace material technical claims from explainers back to primary research, standards, official documentation, or source code.
- Label practitioner examples as illustrative unless independently verified; do not repeat fixed parameter recommendations as universal defaults.

### Layer 6 — Counter-evidence, alternatives, and failure analysis
- Search for contrary findings, negative results, boundary conditions, known failure modes, and credible competing explanations.
- Compare RAG with relevant alternatives such as SQL, APIs, deterministic rules, lexical search, long context, fine-tuning, or graph methods.
- Ask when the selected technique is unnecessary, too costly, less reliable, or unsafe.
- Separate the first observed failure, underlying root cause, contributing factors, and downstream symptoms where the system behavior warrants it.

### Layer 7 — Evidence triangulation and claim ledger
- Map every material claim to its strongest exact source and location (paper section/page, table/figure, documentation heading/version, or code path/commit).
- Use at least two independent evidence paths for high-impact or disputed claims where feasible; independence matters more than raw source count.
- Mark each claim as established concept, implementation-specific, empirical result, design recommendation, or open question.
- Record source authority, scope, date/version, limitations, conflicts, and confidence. Never conceal unresolved disagreement.
- Do not use a catalogue entry as proof. Re-open and verify the exact source passage before drafting.

### Layer 8 — Engineering synthesis and research exit gate
- Explain the mechanism from input to output, including data structures, transformations, control flow, trust boundaries, and state transitions where relevant.
- Produce a practical architecture/mechanism model, a failure/trade-off register, and an episode outline grounded in the evidence.
- Identify what is demonstrated, what is inferred, what is recommended by BVC, and what remains unknown.
- Do not begin the final manuscript until the research brief, evidence map, important-claim coverage, counter-evidence review, and open questions are sufficiently complete for the episode's scope.

### Required per-episode research artifacts
1. Research brief: scope, workload, questions, assumptions, exclusions, and expected learning outcomes.
2. Source map: academic, standards, official implementation, code/data, and practitioner sources with roles and versions.
3. Claim ledger: claim ID, exact statement, source ID and location, evidence class, limitations, counter-evidence, and confidence.
4. Mechanism/architecture map: stages, data structures, state, dependencies, trust boundaries, and control flow.
5. Failure and trade-off register: failure mode, trigger, observable symptom, likely cause, impact, detection, mitigation, and residual risk.
6. Experiment/reproducibility record: required whenever empirical comparisons or benchmarks are made.
7. Open-question list and research exit decision: unresolved issues, evidence gaps, and explicit rationale for proceeding.

Quality gate: no invented citations, numbers, experiments, deployments, or quotations; no material empirical claim supported only by a practitioner explainer; no vendor-specific behavior described as universal; no uncertainty silently converted into certainty.
## 4. Claim classification

Every important technical claim should be classifiable as one of:

- **Established concept:** supported by stable, well-known mechanisms or primary literature.
- **Implementation-specific:** true for a named tool, API, model, or version.
- **Empirical result:** measured under stated dataset, workload, configuration, and method.
- **Design recommendation:** an engineering judgment with explicit assumptions and trade-offs.
- **Open question:** unsettled or context-dependent; uncertainty must be stated.

Do not present an implementation-specific behavior as a universal RAG property.

## 5. Evidence and citations

For every material claim:
- Keep a source URL, title, publisher/author, publication or access date, and claim supported.
- Prefer the original paper over summaries when discussing research results.
- Cite exact versions and dates for changing APIs or product capabilities.
- Distinguish measured results from illustrative examples.
- Never fabricate a benchmark, customer case study, quotation, or source.
- Keep a claim-to-source relationship in the episode evidence notes.

## 6. Experiments and benchmarks

A benchmark must document:
- Research question and hypothesis.
- Dataset origin, size, licensing, and preparation.
- Query set and ground-truth construction.
- Models, embedding models, rerankers, indexes, and versions.
- Chunking, retrieval, Top-K, filters, and prompt configuration.
- Hardware, deployment, concurrency, and measurement conditions.
- Metrics, repeated runs, aggregation, and uncertainty.
- Cost and latency scope.
- Limitations and threats to validity.

Never generalize one small experiment into a universal ranking of RAG techniques.

## 7. Technical depth

Where relevant, explain:
- Data structures and transformations.
- Query and document representations.
- Ranking and scoring mechanisms.
- Retrieval candidates versus final evidence.
- Context construction and token budget.
- Evaluation design.
- Security boundaries and trust assumptions.
- Lifecycle operations: update, deletion, re-indexing, and rollback.

## 8. Architecture neutrality

Do not assume RAG is the right answer to every knowledge problem.

Compare with alternatives where relevant:
- SQL and structured queries.
- APIs and application services.
- Search engines and lexical retrieval.
- Rules engines and deterministic workflows.
- Long-context prompting.
- Fine-tuning.
- Graph databases and graph analytics.

Choose the simplest approach that meets demonstrated requirements.

## 9. Writing standards

- Write in clear, precise international English for the English edition.
- Define a term on first use when it may be unfamiliar.
- Distinguish similar terms; do not use terminology as decoration.
- Use examples consistently and label illustrative data.
- State failure modes and limitations.
- Include code only when it teaches a concrete, runnable mechanism.
- Use diagrams to explain processes, boundaries, or trade-offs.
- Keep beginner episodes focused; link forward to deep dives instead of overloading them.

## 10. Standard footer

Every public-facing Markdown article in this series should end with the approved author, brand, and book footer. The repository's internal governance files may omit the sales paragraph when it would be inappropriate.

---

*Dong Hong · Beyond Vibe Coding*

**Learn continuously. Understand deeply. Build thoughtfully. Improve every day.**

**AI is a tool. Engineering is our capability.**

---

*For readers who would like to explore this engineering mindset further, my book* **[Beyond Vibe Coding: A Practical Guide to Building Real-World Software with AI](https://play.google.com/store/books/details?id=geQaEgAAQBAJ)** *is available on Google Play Books.*

Copyright © 2026 **Dong Hong · Beyond Vibe Coding**. All rights reserved.
