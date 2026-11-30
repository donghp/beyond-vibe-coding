# RAG-002 — Prompting vs. RAG vs. Fine-Tuning vs. Long Context

### How Should We Extend an LLM’s Capabilities?

**Series:** RAG & Agentic RAG Learning Series  
**Author:** Dong Hong  
**Brand:** Beyond Vibe Coding  
**Phase:** I — Understanding RAG  
**Episode:** 02 of 24  
**Reading level:** Beginner-friendly, with engineering depth

---

An AI assistant gives an outdated answer. What should we change?

Should we write a better prompt? Add a vector database? Fine-tune the model? Give it a much larger context window?

These options are often discussed as if they were competing ways to solve the same problem. They are not.

They change different parts of an AI application:

- **Prompting** changes the instructions and examples given to the model.
- **Retrieval-Augmented Generation (RAG)** changes how the application finds external evidence at answer time.
- **Fine-tuning** changes the model’s learned parameters through training.
- **Long-context inference** changes how much information can be supplied in one model request.

The engineering question is not “Which technique is best?”

It is:

> **What exactly needs to change: the instructions, the knowledge available, the model’s learned behavior, or the amount of information it can consider at once?**

### The four approaches at a glance

## Four different engineering interventions

**A. Prompting — Instructions**

**Instructions + Examples + Task Input**  
↓  
**LLM (same model weights)**  
↓  
**Response**

Change the instructions and examples without changing model weights.

**B. RAG — External Knowledge**

**Offline knowledge preparation**

Source Documents  
↓  
Parse · Clean · Chunk · Add Metadata  
↓  
Embedding / Search Index

**At answer time**

User Question  
↓  
Retrieve Candidate Passages  
↓  
Filter and Rank Evidence  
↓  
**Selected Evidence + Prompt**  
↓  
**LLM**  
↓  
**Grounded Response**

Retrieve relevant external knowledge and supply selected evidence to the model.

**C. Fine-Tuning — Model Adaptation**

**Training Dataset**  
↓  
**Training / Adaptation**  
↓  
Evaluate and Version  
↓  
**Adapted Model / Checkpoint**

**At answer time**

Task Request  
↓  
**Adapted Model**  
↓  
**Response**

Modify model parameters or a parameter-efficient adaptation layer through training.

**D. Long Context — More Input Information**

**Documents + Conversation History + Instructions + User Question**  
↓  
Select · Order · Assemble within the token budget  
↓  
**Large Input Context**  
↓  
**LLM with Extended Context**  
↓  
**Response**

Supply more information directly in the request without requiring a separate retrieval index.

These diagrams show conceptual differences, not a claim that the approaches cannot share components.

## 1. Start with the problem, not the technology

Imagine an employee asks an AI assistant:

> “Which leave policy applies today, and what should I do next?”

The application has several possible problems:

- The model understands the question but needs clearer instructions about how to answer.
- The latest policy is stored in an external document that the model cannot access.
- The application must consistently follow a specialized response format or task procedure.
- The answer requires examining several related documents together.

Each problem points toward a different engineering change.

A useful mental model is to separate four layers:

| Layer | What it controls |
|---|---|
| Instructions | How the model should interpret and respond to the request |
| Knowledge access | Which external information the application can retrieve |
| Model parameters | Patterns and behavior learned during training |
| Input context | The information included in the current model request |

This distinction prevents a common design mistake: adding infrastructure when a better instruction would work, or trying to solve a live-data problem by changing model weights.

## 2. Prompting: change the request, not the model

Prompting is the most direct way to guide a language model.

A prompt can contain:

- Instructions about the task and the model’s role.
- Constraints, rules, and definitions.
- Examples of desired inputs and outputs.
- The user’s question and any information already available.
- A required output structure, such as JSON or a fixed report format.

For example:

> “Answer using only the policy text supplied below. State the policy date. If the text does not contain the answer, say that the information is unavailable. Return the result in three sections: Answer, Evidence, and Next Step.”

The model receives this instruction as part of its input. The application has not retrained the model or changed its weights.

### What prompting is good at

Prompting is usually the right first experiment when the problem is about:

- Clarifying task instructions.
- Making output more consistent.
- Adding examples or a response schema.
- Setting tone, scope, and constraints.
- Testing whether a task can be solved without additional infrastructure.

The distinction between prompting and fine-tuning was already central to early large-language-model research. Brown et al. demonstrated zero-shot and few-shot task behavior through text instructions and examples, without gradient updates to the model ([SRC-037](https://proceedings.neurips.cc/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html)).

### Where prompting reaches its limit

A prompt can tell a model to use the latest policy. It cannot, by itself, retrieve a policy document that the application has not supplied or made accessible.

A longer instruction is not a substitute for missing evidence.

**Engineering lesson:** improve the prompt first when the information is already available and the main issue is how the model is being asked to use it.

### Prompt construction at inference time

**Instructions + Examples + Task Input**  
↓  
**Assembled Prompt / Request**  
↓  
**LLM (unchanged model weights)**  
↓  
**Response**

The application changes what it asks and how it frames the task. It does not retrain the model.

## 3. RAG: retrieve external evidence when the answer is needed

RAG adds a knowledge-retrieval path to an LLM application.

Instead of expecting the model to answer entirely from what it learned during training, the application searches an external knowledge source and supplies selected evidence to the model at inference time.

A common modern RAG flow looks like this:

1. Prepare source documents for search.
2. Receive a user question.
3. Retrieve candidate passages relevant to the question.
4. Apply appropriate filters, such as version, effective date, or access permissions.
5. Assemble the selected evidence into the model’s context.
6. Generate an answer, ideally with traceable source references.

The important change is not that the model has suddenly learned the entire document collection. The application gives it access to selected external information for the current request.

### A useful historical distinction

The original RAG architecture introduced by Lewis et al. (2020) was more specific than many systems called “RAG” today. It combined a pre-trained sequence-to-sequence generator as parametric memory with a neural retriever and a dense vector index of Wikipedia as non-parametric memory. The researchers fine-tuned the RAG models and studied variants that used retrieved passages at sequence level or token level ([SRC-001](https://arxiv.org/abs/2005.11401)).

Many contemporary applications use a simpler pattern: a largely pre-trained or frozen LLM receives passages retrieved by a separate search pipeline. This is a practical retrieve-then-generate architecture, but it should not be confused with every detail of the original jointly fine-tuned RAG model.

### What RAG is good at

RAG is a strong candidate when an application needs to use:

- Frequently changing documents.
- Private or organization-specific knowledge.
- A large collection that should not be sent in full with every request.
- Evidence that can be inspected, versioned, filtered, and cited.
- A knowledge source that can be updated independently of the model.

For the leave-policy example, the application can retrieve the currently approved policy and its effective date, rather than relying on the model’s training-time knowledge.

### What RAG does not guarantee

RAG does not automatically make answers correct.

The retriever may miss the relevant passage. A document may be outdated. A chunk may omit a necessary condition. Permissions may be applied incorrectly. The model may misinterpret the retrieved evidence or produce a claim that the evidence does not support.

Retrieval quality and answer quality must therefore be evaluated separately. A retrieved passage is a candidate source of evidence, not proof that the final answer is correct.

### RAG has two distinct operating stages

**Stage 1 — Offline knowledge preparation**

**Source Documents**  
↓  
**Parse and Clean**  
↓  
**Chunk + Metadata**  
↓  
**Embed / Build Search Index**

This stage prepares external knowledge before a user asks a question.

**Stage 2 — Online retrieval and generation**

**User Question**  
↓  
**Retrieve Candidate Passages**  
↓  
**Filter / Rank**  
(version · effective date · permissions · relevance)  
↓  
**Selected Evidence + User Question + Instructions**  
↓  
**LLM**  
↓  
**Answer with Traceable Sources**

The index is prepared separately; retrieval selects evidence for each request. Retrieval is not itself a guarantee that the final answer is correct.

## 4. Fine-tuning: change what the model has learned

Fine-tuning is a training process that updates a model’s parameters using additional examples.

A simplified workflow is:

1. Prepare a dataset of representative tasks and desired responses.
2. Train or adapt the base model on those examples.
3. Evaluate the resulting model.
4. Version and deploy the adapted checkpoint.

Instruction tuning is one important form of fine-tuning. Wei et al. showed that training a model on tasks expressed as natural-language instructions can improve its ability to follow instructions and generalize to unseen tasks in the settings they studied ([SRC-038](https://research.google/pubs/finetuned-language-models-are-zero-shot-learners/)).

### What fine-tuning is good at

Fine-tuning can be useful when an application repeatedly needs a specialized behavior, such as:

- A consistent domain-specific response pattern.
- A stable classification or extraction task.
- A particular output structure or style.
- Specialized task behavior that is difficult to achieve reliably through prompting alone.
- Better use of domain-specific examples or terminology.

The key is that the training data should represent the behavior the model is expected to learn. More training data is not automatically better; data quality, coverage, label consistency, and evaluation matter.

### What fine-tuning is not

Fine-tuning should not be treated as a live, editable database.

Suppose a leave policy changes next month. Updating a document in the organization’s document system does not automatically update the fine-tuned model’s parameters.

The application would need an appropriate training and deployment process to change what is encoded in the model. Even then, model weights are not a transparent, versioned source-of-truth repository from which the application can reliably retrieve and cite the exact current policy.

For frequently changing facts, keep the authoritative information in a governed data source and retrieve it when needed.

### Fine-tuning can also work with RAG

The two approaches are not mutually exclusive. RAFT (Retrieval-Augmented Fine-Tuning), for example, trains a model to use relevant retrieved passages and ignore distractor documents in a domain-specific RAG setting ([SRC-016](https://proceedings.colm.cc/paper_files/paper/2024/hash/f23750c16a2b5e7e4992db4702a0c366-Abstract-Conference.html)).

This is an example of adapting model behavior to work better with retrieved evidence—not replacing the need for the evidence source itself.

### Fine-tuning separates training from inference

**Training time**

**Curated Training Dataset**  
↓  
**Training / Adaptation**  
↓  
**Evaluation**  
↓  
**Versioned Adapted Model or Adapter**

**Inference time**

**Task Request + Prompt**  
↓  
**Fine-Tuned Model**  
↓  
**Response**

Training updates model parameters or an adaptation layer. The deployed checkpoint must be versioned and evaluated; it does not automatically synchronize with changing external documents.

## 5. Long context: give the model more information in one request

A context window is the amount of information a model can reference while generating a response. Depending on the provider and model, it can include instructions, conversation history, tool results, supplied documents, and the response itself.

Long-context inference lets an application provide a larger body of information directly to the model, without necessarily building a separate retrieval index.

For example, a reviewer may want an AI assistant to compare several related contracts, reports, or policy documents in one request. If the document set is bounded and fits the available context, supplying the documents together can be a reasonable design.

Long context is not separate from prompting in the strict sense: the documents are still supplied as model input. It is treated separately here because the design question is about input capacity and document assembly, while prompting focuses on the instructions and examples that guide the model.

### More context is not automatically better

There are two separate questions:

1. Can the model accept this much input?
2. Can the model reliably find and use the important information inside it?

A larger context window addresses the first question. It does not automatically solve the second.

Liu et al. (2024) studied multi-document question answering and key-value retrieval. In the models and tasks they evaluated, performance could decline when relevant information appeared in the middle of a long input, compared with information near the beginning or end. This is commonly discussed as the “Lost in the Middle” effect ([SRC-014](https://aclanthology.org/2024.tacl-1.9/)).

This is not a claim that every current model behaves identically. It is evidence that context capacity and reliable evidence use are different properties, and that systems should test how their target model handles the context they provide.

Anthropic’s current context-window documentation also cautions that more context is not automatically better and discusses context management for its platform ([SRC-039](https://platform.claude.com/docs/en/build-with-claude/context-windows)). The exact limits and behavior remain provider- and model-specific.

### RAG or long context?

Li et al. (2024) compared RAG and long-context LLM approaches across public datasets and three models. In their evaluated settings, long-context systems achieved higher average performance when sufficiently resourced, while RAG retained a computational-cost advantage. They also proposed Self-Route, a hybrid approach for routing between the two ([SRC-015](https://aclanthology.org/2024.emnlp-industry.66/)).

The result is useful, but it is not a universal ranking. Model generations, datasets, task types, context sizes, retrieval settings, and resource budgets all affect the comparison.

**Engineering lesson:** use long context when the input set is bounded and the task benefits from considering those documents together. Use retrieval when the application must select from a much larger or changing collection. Measure both when the trade-off is important.

### Long-context input assembly

**Documents + Conversation History + Instructions + User Question**  
↓  
**Select and Order Material**  
↓  
**Assemble within the Token Budget**  
↓  
**One Larger Context Window**  
↓  
**LLM**  
↓  
**Response**

The documents are still supplied as model input. Long context changes the amount and arrangement of information in that input; it does not guarantee that every passage will be used equally well.

**Capacity is not the same as reliable evidence use.**

## 6. Compare the four approaches

| Dimension | Prompting | RAG | Fine-tuning | Long context |
|---|---|---|---|---|
| What changes? | Instructions and examples | External knowledge access | Model parameters | Input size and content |
| Main activity | Inference | Retrieval + inference | Training + inference | Inference |
| How new facts arrive | Add them to the prompt | Update the source/index | Training and deployment cycle | Include them in the request |
| Separate knowledge index required? | No | Usually yes | No retrieval index required by fine-tuning itself | No |
| Best starting point | Improve task guidance | Need current or external evidence | Need recurring task adaptation | Need to reason over a bounded document set |
| Main engineering risk | Ambiguous or fragile instructions | Missed, stale, irrelevant, or unauthorized evidence | Poor training data, overfitting, update burden | Context limits, cost, and uneven evidence use |

The table is a mechanism comparison, not a universal performance or price ranking.

Cost depends on the model, input length, request volume, retrieval infrastructure, training method, hosting, caching, and operational requirements. A short prompt may be inexpensive to test; a retrieval system adds indexing and maintenance; fine-tuning adds data and training operations; long inputs consume more context. The right comparison must use the workload you actually expect to run.

## 7. How should you choose?

Start with the requirement that is missing.

### A text-based architecture decision guide

**Start — Identify the missing capability**

- **Need clearer instructions, examples, or output structure?**  
  → Start with **Prompting**.

- **Need current or external information from a large or changing collection?**  
  → Consider **RAG**. If the information is structured or authoritative in an application system, consider an **API or SQL query** instead.

- **Need the model to learn a recurring task behavior or domain-specific response pattern?**  
  → Evaluate **Fine-Tuning**, using a prompting baseline and representative training data.

- **Need to consider a bounded set of large documents together in one request?**  
  → Consider **Long Context**, while testing evidence use and token-budget constraints.

- **Need exact records, calculations, or deterministic business rules?**  
  → Prefer the relevant **system of record, API, SQL query, or rules engine**.

These are alternative starting points based on the missing capability, not steps in one sequential workflow. Validate the choice against the actual workload.

A few examples make the choice clearer:

| Situation | Reasonable starting point | Why |
|---|---|---|
| The model gives inconsistent output for a clearly defined task | Prompting | Clarify instructions and show examples first |
| The assistant needs the latest approved policy from a changing document collection | RAG | Retrieve the authoritative version at answer time |
| A model must repeatedly produce a specialized format or follow a stable domain task pattern | Fine-tuning may be appropriate | Adapt the model using representative examples |
| A reviewer must compare a small, known set of large documents together | Long context | Supply the bounded document set in one request |
| The answer requires an exact order status, account balance, or deterministic calculation | API, SQL, or rules engine | Query the system of record or execute explicit logic |

The last row matters. Not every knowledge problem needs RAG, and not every task needs a more capable model. If a system of record or deterministic service can return the exact answer, use that boundary and let the LLM explain the result when appropriate.

## 8. The approaches can be combined

A production architecture may use several of these mechanisms together:

- Prompting defines the task, constraints, and output format.
- A fine-tuned model provides specialized task behavior.
- RAG retrieves current, permission-checked evidence.
- Long context carries the selected evidence and other bounded material into the request.
- APIs, SQL, or rules engines provide exact structured records and deterministic operations.

The goal is not to use all four. It is to introduce each component only when the workload justifies it.

### A combined architecture — distinct responsibilities, explicit data paths

**Offline preparation**

**Training Examples**  
↓  
Fine-Tuning / Adaptation  
↓  
**Versioned Adapted Model**

**Knowledge Sources**  
↓  
Parse · Chunk · Index  
↓  
**Searchable Knowledge Store**

**Runtime request**

**User Question**  
↓  
**Prompt Builder**  
(instructions · task · constraints · output format)

The question can also be sent to the retrieval or application-data path:

**User Question**  
↓  
**Retriever / API / SQL**  
↓  
**Permission-Checked Evidence or Structured Result**

**Context Assembly**

Prompt + User Question + Selected Evidence + Bounded Supporting Documents  
↓  
**Context Window**

**Model Selection**

Base Model **or** Versioned Fine-Tuned Model  
↓  
**Generated Response**  
↓  
Validation / Citation Checks, when required

The adapted model is a model choice at inference time; it is not a separate evidence source. RAG and APIs supply information, while the prompt and context assembly determine what the model receives. Combine only the components justified by the workload.

## 9. Five questions to ask before building

Before selecting an approach, answer these questions:

1. **Is the problem about instructions or missing information?** If the information is already present, improve the prompt before adding infrastructure.
2. **Does the information change often?** If yes, keep it in a source of truth that can be updated and retrieved independently of model training.
3. **Must the model learn a repeatable behavior?** If so, establish a prompting baseline and evaluate whether fine-tuning provides a meaningful improvement.
4. **How much material must be considered together?** A bounded set may fit a long-context request; a large changing collection usually needs a selection mechanism.
5. **Does the task require exact records or deterministic rules?** Prefer a database, API, or rules engine when that is the correct system boundary.

Then measure the result. Evaluate task success, evidence quality, answer correctness, latency, cost, privacy, and maintenance burden under the workload that matters.

## Conclusion: choose what needs to change

Prompting, RAG, fine-tuning, and long context are not four names for the same capability.

- Prompting changes **how the model is asked**.
- RAG changes **what external evidence the application can access**.
- Fine-tuning changes **what the model has learned through training**.
- Long context changes **how much information can be supplied in one request**.

A strong AI system begins by diagnosing the real limitation. It does not begin by adding the newest framework or the largest context window.

**Understand the mechanism. Choose the smallest architecture that meets the requirement. Validate it with evidence.**

In the next episode, we will go one level deeper and examine **Parametric vs. External Knowledge**—where an LLM’s learned knowledge resides, how external knowledge is represented, and why the distinction matters when designing reliable AI applications.

---

## References

- **[SRC-037]** Brown et al. (2020), [Language Models are Few-Shot Learners](https://proceedings.neurips.cc/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html), NeurIPS 2020.
- **[SRC-001]** Lewis et al. (2020), [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401), NeurIPS 2020.
- **[SRC-038]** Wei et al. (2022), [Finetuned Language Models are Zero-Shot Learners](https://research.google/pubs/finetuned-language-models-are-zero-shot-learners/), ICLR 2022.
- **[SRC-014]** Liu et al. (2024), [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/), TACL 2024.
- **[SRC-015]** Li et al. (2024), [Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach](https://aclanthology.org/2024.emnlp-industry.66/), EMNLP 2024 Industry Track.
- **[SRC-016]** Zhang et al. (2024), [RAFT: Adapting Language Model to Domain Specific RAG](https://proceedings.colm.cc/paper_files/paper/2024/hash/f23750c16a2b5e7e4992db4702a0c366-Abstract-Conference.html), COLM 2024.
- **[SRC-039]** Anthropic, [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows), official platform documentation (accessed 2026-12-01).

See the [BVC RAG Evidence Register](../../../research/EVIDENCE_REGISTER.md) for source types, appropriate uses, and caveats. Research findings should be interpreted within the models, datasets, tasks, and experimental settings studied by the original authors.

---

*Dong Hong · Beyond Vibe Coding*

**Learn continuously. Understand deeply. Build thoughtfully. Improve every day.**

**AI is a tool. Engineering is our capability.**

---

*For readers who would like to explore this engineering mindset further, my book* **[Beyond Vibe Coding: A Practical Guide to Building Real-World Software with AI](https://play.google.com/store/books/details?id=geQaEgAAQBAJ)** *is available on Google Play Books.*

Copyright © 2026 **Dong Hong · Beyond Vibe Coding**. All rights reserved.
