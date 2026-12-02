# **Prompting vs. RAG vs. Fine-Tuning vs. Long Context**

## **How Should We Extend an LLM's Capabilities?**

*Dong Hong · Beyond Vibe Coding*

RAG & Agentic RAG Learning Series · Phase I — Understanding RAG

---

## **Core message**

Before deciding how to improve an LLM application, understand which limitation you are trying to solve: insufficient instructions, missing knowledge, unsuitable model behavior, or insufficient context capacity.

## **1. Introduction — The Wrong Question Often Leads to the Wrong Architecture**

When an AI application produces an incorrect answer, a common reaction is to change the model.

Some developers try a more detailed prompt. Others switch to a larger model, fine-tune an existing model, or introduce a Retrieval-Augmented Generation (RAG) pipeline.

Each approach can be useful. But they solve different problems.

Consider an enterprise application that helps employees answer questions about company policies.

An employee asks:

> What is our current annual leave entitlement, and how do I request leave?

The application has several possible challenges:

- The model does not understand how it should answer.
- The model has never seen the company's internal leave policy.
- The policy changes periodically.
- The application must distinguish current policies from archived documents.
- Employees must receive answers in a consistent format.
- The application should provide references to the official policy.

These are not necessarily the same engineering problem.

A better prompt may improve the response structure, but it cannot independently grant access to a private document repository.

Fine-tuning may improve the model's ability to follow a particular response format, but embedding frequently changing policy facts into model parameters creates a difficult update problem.

A long context may allow the application to provide entire policy documents directly, but that does not guarantee the model will identify and correctly use every relevant passage.

RAG can retrieve relevant policy evidence at query time, but the system still depends on source quality, retrieval quality, context construction, and generation.

The first engineering principle is therefore:

**Do not select a technique before identifying the actual limitation.**

This article examines four approaches:

1. Prompting — changing how we instruct the model.
2. RAG — connecting the model to external knowledge.
3. Fine-Tuning — adapting model parameters.
4. Long Context — providing more information within the model's input context.

We will examine their mechanisms, capabilities, limitations, trade-offs, and appropriate use cases.

The goal is not to identify one universal winner. It is to understand how to select and combine them based on system requirements.

## **2. First, Understand What Actually Changes**

Before comparing the four approaches, we need a clear mental model.

A language model application has several important dimensions:

- Instructions define the task and behavioral constraints.
- Model parameters encode capabilities and learned representations.
- Input context contains the information available during a particular inference request.
- External systems provide information that may not be contained in the model's parameters or current input.

The four approaches affect different parts of this system.

| Approach | What changes? | Primary mechanism |
|---|---|---|
| Prompting | Instructions and examples | Input instructions |
| RAG | External information available at query time | Retrieval and context augmentation |
| Fine-Tuning | Model parameters | Training or model adaptation |
| Long Context | Amount of information supplied as input | Larger input context |

This distinction is fundamental.

A prompt is not a knowledge base. A vector database is not a language model. Fine-tuning is not document retrieval. A context window is not a guarantee of reliable information utilization.

### **2.1 The four approaches at a glance**

## **Four different engineering interventions**

**A. Prompting — Instructions**

**Instructions + Examples**

↓

**LLM**

↓

**Response**

Change the instructions without changing model weights.

**B. RAG — External Knowledge**

**External Knowledge**

Documents · Index · Retrieval

↓

**Retrieved Evidence + Prompt**

↓

**LLM**

↓

**Grounded Response**

Retrieve relevant external knowledge and supply it to the model.

**C. Fine-Tuning — Model Adaptation**

**Training Dataset**

↓

**Training / Adaptation**

↓

**Adapted Model**

↓

**Response**

Modify model parameters or a parameter-efficient adaptation layer.

**D. Long Context — More Input Information**

**Documents + History + Instructions**

↓

Large input context

↓

**LLM with Extended Context**

↓

**Response**

Supply more information directly without requiring a retrieval index.

These diagrams show conceptual differences, not a claim that the approaches cannot share components.

For example, a RAG system necessarily uses prompting at its generation stage. A fine-tuned model can also be used inside a RAG system.

That distinction will become important later.

## **3. Prompting — Improve the Instructions, Not the Model's Knowledge Store**

### **3.1 What is prompting?**

Prompting is the process of providing instructions, questions, examples, and relevant input information to guide an LLM toward the desired response.

A prompt can define:

- The role of the model.
- The task it must perform.
- The information it should consider.
- The constraints it must follow.
- The response format.
- The conditions under which it should refuse or request clarification.

A simple example:

```text
You are an enterprise HR assistant.

Answer the user's question clearly and professionally.

Use the information provided in the conversation.
If the required information is unavailable,
state that you do not have enough information.

Respond using:
1. Direct answer
2. Explanation
3. Relevant next steps
```

The prompt changes how the model interprets and responds to the task.

It does not automatically update the model's learned parameters or grant access to external enterprise systems.

### **3.2 Zero-shot and few-shot prompting**

Two commonly used approaches are zero-shot and few-shot prompting.

**Zero-shot prompting**

The model receives instructions without explicit examples of the expected output.

```text
Instruction:
Classify the following support request
as Billing, Technical, or General.

Request:
"I cannot access my monthly invoice."

Output:
Category:
Reason:
```

**Few-shot prompting**

The model receives examples that demonstrate the expected behavior.

```text
Instruction:
Classify each support request.

Example 1:
Request: "I cannot reset my password."

Category: Technical

Example 2:
Request: "How much does the subscription cost?"

Category: Billing

Actual request:
"I cannot access my monthly invoice."

Category:
```

Few-shot prompting provides demonstrations within the input context. It does not mean that the model's weights are updated during that inference request.

The GPT-3 paper, *Language Models are Few-Shot Learners* (Brown et al., 2020), is an important early research reference for this paradigm. Its experiments demonstrate task performance using examples in the prompt without gradient updates or fine-tuning at inference time.

### **3.3 When does prompting work well?**

Prompting is especially useful when the problem concerns:

- Instructions.
- Output structure.
- Tone and style.
- Task clarification.
- Response constraints.
- Simple classification or transformation.
- Providing a small amount of relevant information directly.

For example, the HR assistant may need to produce a standard response:

```json
{
  "policy_name": "Annual Leave Policy",
  "entitlement": "15 days",
  "application_method": "HR Portal",
  "source_required": true
}
```

A structured-output instruction can help the application achieve this behavior, subject to the model and API's actual format support.

### **3.4 Limitations of prompting**

Prompting cannot independently solve every limitation.

| Problem | Why prompting alone may not solve it |
|---|---|
| Missing company documents | The model has not received the information |
| Frequently changing facts | Instructions do not automatically update factual knowledge |
| Large document collections | Supplying all documents is impractical or inefficient |
| Complex response requirements | Instructions may not consistently cover every edge case |
| Source traceability | Asking for citations does not prove that sources exist or support claims |
| Authorization | A prompt is not an access-control enforcement mechanism |

A particularly important engineering mistake is asking a model to cite a document that was never provided.

The model may produce something that resembles a citation. That does not establish that the referenced source exists.

**Engineering lesson:** Improve the prompt when the limitation is instructional. Do not mistake prompt quality for knowledge availability or evidence quality.

## **4. RAG — Give the Model Access to External Knowledge**

### **4.1 What is RAG?**

Retrieval-Augmented Generation is an architecture that connects an LLM application to external information sources.

Instead of relying only on information encoded in model parameters, the application retrieves relevant external information and supplies it to the model during generation.

The original formulation was introduced in the 2020 research paper:

*Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* by Patrick Lewis and colleagues.

The original paper combines:

- Parametric memory: knowledge represented in the model parameters.
- Non-parametric memory: an external dense vector index accessed through a neural retriever.

The original implementation fine-tunes the retrieval and generation components as part of its architecture. This is an important historical distinction from the more common modern retrieve-and-prompt pattern.

### **4.2 How modern RAG works**

A modern RAG application generally has three principal stages:

1. Indexing.
2. Retrieval.
3. Generation.

**Modern RAG workflow**

**Offline Indexing**

Documents → Parsing → Chunking → Embeddings → Index

**Online Retrieval**

User Query → Search → Relevant Evidence

**Context Augmentation**

Instructions + Question + Retrieved Passages

**LLM Generation**

Answer grounded in supplied evidence

The indexing process prepares external knowledge before queries arrive.

The retrieval process searches for relevant evidence when a query is submitted.

The generation process combines the query, retrieved evidence, and instructions to produce a response.

This is the modern architectural interpretation of RAG described in the AI Vietnam RAG tutorial provided for this episode, especially its discussion of the transition from original RAG to In-Context RAG and its modern three-stage architecture (PDF pages 4–6).

### **4.3 Why RAG is useful**

RAG is especially useful when an application must work with:

**Private knowledge**

Company policies, contracts, engineering documents, product catalogs, internal procedures, or customer support documentation.

**Frequently changing information**

Pricing, current policies, product specifications, regulatory documents, or operational procedures.

**Traceable evidence**

Users may need to verify which document supports an answer.

**Large external knowledge collections**

The application can retrieve relevant passages instead of supplying the entire collection to the model.

### **4.4 RAG does not guarantee correctness**

This distinction is essential.

RAG introduces additional components, and every component can fail.

The application may retrieve:

- The wrong document.
- An outdated document.
- An incomplete passage.
- A passage that is semantically similar but does not answer the question.
- Evidence that the user is not authorized to access.

Even with relevant evidence, the LLM may misunderstand it, omit important details, or introduce unsupported claims.

The AI Vietnam RAG tutorial referenced for this episode explicitly identifies limitations such as stale or incorrect retrieved documents, missed relevant information, and model disregard of supplied context.

The Layer6 EACL 2026 research paper develops this problem further through a 16-type error taxonomy covering chunking, retrieval, reranking, and generation. It is a useful reminder that the final answer alone cannot explain where a RAG failure originated.

**Engineering lesson:** RAG is not simply a way to make an LLM more knowledgeable. It is a system architecture for managing the flow of external evidence into model generation.

## **5. Fine-Tuning — Adapt the Model to a Task or Behavior**

### **5.1 What is fine-tuning?**

Fine-tuning is a model adaptation process in which a pre-trained model is trained further on a task-specific or domain-specific dataset.

Unlike prompting, which changes the input, fine-tuning changes model parameters or trains additional parameter-efficient adaptation components.

The training process uses examples to help the model learn desired patterns.

A simplified workflow:

**Fine-tuning workflow**

**Pre-trained Model**

+

**Training Dataset**

Inputs · Expected outputs · Examples

↓

**Training / Optimization**

Gradient-based parameter updates or adapter training

↓

**Adapted Model**

Common approaches include:

- Full fine-tuning.
- Supervised fine-tuning (SFT).
- Parameter-Efficient Fine-Tuning (PEFT).
- Low-Rank Adaptation (LoRA).

The details differ in which parameters are updated and how training resources are used.

We will not turn this introductory article into a full model-training tutorial. The important point is understanding what fine-tuning changes.

### **5.2 What is fine-tuning good at?**

Fine-tuning can be valuable when the application requires consistent behavior that is difficult to achieve using instructions alone.

Examples include:

**Specialized task execution**

A model must consistently classify engineering reports into predefined categories.

**Domain-specific language**

The model needs to handle terminology and patterns that are poorly represented in its general training experience.

**Consistent output format**

The application needs structured responses, specific writing conventions, or predictable transformations.

**Repeated task patterns**

The application processes many examples that share a stable input-output structure.

### **5.3 Fine-tuning is not the same as updating a knowledge base**

This is one of the most important distinctions in the article.

Suppose an enterprise changes its annual leave policy from 15 days to 18 days.

There are two possible approaches.

**Approach A:** Train or fine-tune a model using the new policy information.

**Approach B:** Update the external knowledge source and make the current version retrievable through RAG.

The second approach is often more appropriate when the information must remain current, traceable, and independently managed.

Why?

- A document can be replaced without retraining the base model.
- The source can have an owner and effective date.
- The application can preserve document provenance.
- Different users can receive different evidence according to access permissions.
- The information can be audited separately from model behavior.

Fine-tuning does not create a reliable document lifecycle or guarantee that a particular factual statement will be recalled accurately.

### **5.4 Fine-tuning and RAG can complement each other**

A more advanced architecture can use both methods.

For example:

- Fine-tune a model to produce consistent enterprise response structures.
- Use RAG to retrieve current company policies.
- Use prompt instructions to control the task.
- Use external authorization logic to determine which evidence is accessible.

Research on Retrieval Augmented Fine-Tuning (RAFT) also demonstrates that retrieval and model adaptation need not be treated as competing alternatives. RAFT trains a model to answer in an open-book domain-specific RAG setting, including learning to distinguish useful retrieved documents from distractors.

**Engineering lesson:** Fine-tuning is a model adaptation strategy. RAG is an external knowledge-access architecture. They can solve different parts of the same system problem.

## **6. Long Context — Give the Model More Information Directly**

### **6.1 What is a context window?**

A context window is the amount of input and conversation context a model can process during an inference request, subject to the specific model's limits.

It may include:

- System instructions.
- User messages.
- Conversation history.
- Examples.
- Documents.
- Retrieved passages.
- Tool outputs.

The context window is measured in tokens rather than simply words or characters.

A larger context window enables applications to supply more information without necessarily building an external retrieval index.

However, a larger context capacity should not be confused with a guarantee of better reasoning or information utilization.

### **6.2 How long-context prompting works**

Consider an application that analyzes a 200-page engineering specification.

One possible approach is to extract the document text and provide as much of it as practical within the model's input context.

The application then asks the model to:

- Identify the equipment specifications.
- Find relevant technical requirements.
- Compare sections.
- Summarize inconsistencies.
- Produce a structured analysis.

Unlike a traditional RAG pipeline, this approach may not require an external vector index or query-time semantic retrieval.

The model receives the document directly.

### **6.3 When long context is useful**

Long context can be appropriate when:

- The input document set is relatively bounded.
- The task requires understanding relationships across a large document.
- The full input is available at request time.
- The model supports the necessary context size.
- The computational cost is acceptable.
- The information can be processed more reliably as a whole than through separate retrieval fragments.

Examples:

- Summarizing a complete contract.
- Comparing two lengthy specifications.
- Analyzing a long conversation.
- Reviewing a limited set of research papers.
- Processing a complete project document package.

### **6.4 The Lost in the Middle problem**

A larger input does not mean that every piece of information receives equal attention.

The study *Lost in the Middle: How Language Models Use Long Contexts* by Nelson F. Liu and colleagues (2024) investigates how language models use information at different positions within long input sequences.

The authors evaluate multi-document question answering and key-value retrieval.

Their results show that performance can degrade when relevant information appears in the middle of a long input context. Performance was often stronger when relevant information appeared near the beginning or end.

**Illustrative long-context layout**

Beginning

↓

Evidence

↓

Many intervening passages

↓

Evidence

↓

End

Conceptual illustration of evidence positions; not a quantitative performance chart.

This finding is especially relevant to RAG because retrieved evidence is eventually placed inside the LLM's context.

Even if the retriever returns the correct passage, the model still needs to use that passage appropriately.

There are therefore two separate problems:

1. Retrieve the right information.
2. Enable the model to use the information effectively.

Long context can help with the second problem in certain workloads, but it does not automatically eliminate it.

### **6.5 Long Context versus RAG: What does research tell us?**

Three research perspectives help explain this comparison.

**Study A — Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach**

Zhuowan Li and colleagues, EMNLP 2024 Industry Track.

The authors compare RAG and long-context models and report that long-context models perform better on average in their tested settings when sufficiently resourced, while RAG has a substantially lower computational cost.

They also propose Self-Route, a method combining RAG and long-context processing.

**Study B — Long Context vs. RAG for LLMs: An Evaluation and Revisits**

Xinze Li, Yixin Cao, Yubo Ma, and Aixin Sun, arXiv 2024 (arXiv:2501.01880).

This study revisits previous comparisons by filtering questions answerable without external context, identifying retrieval methods, and expanding evaluation datasets.

The authors report that long context generally outperforms RAG on the question-answering benchmarks they studied, especially Wikipedia-based questions. Summarization-based retrieval performs comparably to long context, while chunk-based retrieval lags behind. RAG shows advantages on dialogue-based and general-query settings.

**Study C — Lost in the Middle**

Nelson F. Liu and colleagues, TACL 2024.

This work evaluates how relevant information position within long inputs affects model use of context. It provides evidence that context capacity alone does not guarantee uniform information utilization.

These findings must not be simplified into the statement that long context always outperforms RAG or that RAG is always cheaper under every deployment configuration.

The outcome depends on:

- The model.
- The dataset.
- The retrieval strategy.
- The amount of supplied context.
- The quality of evidence.
- The workload.
- The infrastructure and pricing assumptions.
- The evaluation methodology.

**Engineering lesson:** Context capacity is a model capability. Effective information utilization is a separate property that must be evaluated.

## **7. A Technical Comparison — Four Approaches, Four Different Responsibilities**

### **7.1 Comparison matrix**

| Dimension | Prompting | RAG | Fine-Tuning | Long Context |
|---|---|---|---|---|
| Primary purpose | Guide behavior | Access external knowledge | Adapt model behavior/task | Supply more information |
| Changes model weights | No | Usually no in modern RAG | Yes or trains adapters | No |
| Requires training data | No | No model training required | Yes | No |
| External data retrieval | Not inherently | Yes | Not inherently | Not inherently |
| Knowledge updates | Change supplied input | Update external index | May require further training | Change supplied context |
| Source traceability | Depends on supplied sources | Can be designed into pipeline | Not inherently provided | Depends on supplied sources |
| Private knowledge | Only if supplied | Yes, subject to access controls | Possible through training, with additional governance | Yes, if supplied |
| Large collection support | Limited by input | Retrieval-oriented | Not a retrieval mechanism | Limited by context capacity |
| Output consistency | Instruction-dependent | Prompt plus retrieved evidence | Can improve learned patterns | Instruction-dependent |
| Main maintenance | Prompt and regression tests | Sources, indexes, retrievers, prompts | Dataset, training, versions | Context preparation and budget |
| Evaluation | Task/output quality | Retrieval and end-to-end quality | Model/task quality | Context utilization and task quality |

The table compares typical architectural patterns, not every possible implementation.

### **7.2 The most important distinctions**

There are four distinctions that engineers should remember.

**Prompting changes instructions.**

It tells the model what to do, how to respond, and which constraints to follow.

**RAG changes the information-access path.**

It allows the application to retrieve relevant external evidence at query time.

**Fine-tuning changes the model.**

It adapts model parameters or trainable components to improve task-specific behavior.

**Long context changes how much information is supplied.**

It allows more material to be included in an inference request without necessarily retrieving individual passages through a separate search pipeline.

These are four different engineering interventions, and none should be selected simply because it is popular.

## **8. A Practical Enterprise Scenario — Designing an AI Assistant for Company Policies**

Let's apply the four approaches to the same problem.

Imagine an enterprise with:

- 50,000 internal documents.
- Multiple departments.
- Policies updated periodically.
- Different access permissions.
- Employees who need answers with source references.
- A requirement for consistent response formatting.

The application receives this question:

> What is the current annual leave entitlement, and what approval process must I follow?

We will evaluate each approach separately.

### **8.1 Scenario A — Prompting Only**

The application sends an instruction:

```text
You are an HR assistant.

Answer questions about company leave policies.

Use a professional tone.
Always provide a structured answer.

If information is unavailable,
state that you do not know.
```

**What this achieves**

The model has clearer instructions and a defined response style.

**What remains unresolved**

The model still has no automatic access to the company's 50,000 documents.

The instructions cannot establish the current leave entitlement.

*Insufficient by itself.*

### **8.2 Scenario B — Long Context**

The application loads a large collection of HR documents and supplies their text directly to the model.

**What this achieves**

The model may have enough information to compare policies and examine multiple documents in one request.

**What remains unresolved**

- The entire document collection may exceed the available context.
- Large inputs can increase processing cost and latency.
- The model may fail to use important passages.
- Access permissions must still be enforced.
- The application must manage document freshness and source identity.

*Possible for bounded document sets.*

### **8.3 Scenario C — Fine-Tuning**

The application fine-tunes a model using HR questions, answers, and examples of preferred response structures.

**What this achieves**

The adapted model may become more consistent in its HR response behavior and terminology.

**What remains unresolved**

- A new policy version does not automatically update the model.
- Model training does not replace document provenance.
- Fine-tuning cannot be treated as a reliable substitute for retrieving the current authoritative policy.

*Useful for stable behavior, not sufficient for live policy retrieval.*

### **8.4 Scenario D — RAG**

The application maintains an indexed HR knowledge base.

At query time:

1. It identifies the authenticated employee.
2. It applies the appropriate access restrictions.
3. It retrieves the relevant current policy.
4. It assembles the supporting passages.
5. It sends the question and evidence to the LLM.
6. It validates the generated response and its citations.

**What this achieves**

The answer can be based on current, authorized, traceable company information, provided the source and indexing processes are correctly maintained.

**What remains unresolved**

RAG still requires reliable document ingestion, retrieval, ranking, context construction, and output evaluation.

*Strong architectural candidate.*

### **8.5 Scenario E — A Hybrid Architecture**

For the enterprise described above, a combination can be more suitable:

## **Enterprise Policy Assistant**

**Employee**

Authenticated user and question

↓

**Application and Authorization Layer**

Identity · Access policy · Query handling

↓

**RAG**

Current approved policy evidence

+

**Fine-Tuned Model**

Consistent response behavior

↓

**Prompt and Context Construction**

Instructions + Evidence + Output Contract

↓

**LLM Generation and Verification**

Grounding · Citation validation · Abstention

↓

**Verified Enterprise Response**

Notice the responsibilities:

- Authorization is enforced by the application, not by asking the LLM to obey a prompt.
- RAG supplies current knowledge.
- Fine-tuning, when justified, improves task behavior.
- Prompting defines the response contract.
- The model receives only the evidence that the application is permitted to supply.

Long context can also be used within this architecture when a query requires examining a bounded collection of complete documents.

This is an example architecture, not a claim that every enterprise requires fine-tuning or all four approaches.

## **9. When RAG Is Not the Right Architecture**

An important consequence of this comparison is that RAG should not become the default solution to every knowledge problem.

Consider three examples.

### **9.1 Structured data — Use SQL**

Question:

> What was the total revenue for the Energy division during Q3?

If the information is stored in a structured relational database and the calculation is deterministic, a SQL query may be the more appropriate solution.

```sql
SELECT SUM(revenue)
FROM financial_records
WHERE division = 'Energy'
  AND fiscal_quarter = 'Q3';
```

Using semantic retrieval to find text passages containing revenue figures would introduce unnecessary uncertainty when the task is fundamentally a structured aggregation.

### **9.2 Operational data — Use APIs**

Question:

> What is the current state of BESS unit 03?

If the authoritative information is held in a live monitoring system, an API or SCADA integration may provide the required state.

Searching static documentation is not a substitute for querying the operational source.

### **9.3 Deterministic decisions — Use Business Rules**

Question:

> Is this employee eligible to submit the leave request?

If eligibility is governed by explicit business rules, the application should evaluate those rules deterministically.

The LLM may explain the result, but it should not independently become the authority that applies the rule.

### **9.4 Architecture selection**

| Workload | Potentially suitable approach |
|---|---|
| Change response tone or format | Prompting |
| Follow stable domain-specific task patterns | Fine-tuning |
| Answer from a large, changing document collection | RAG |
| Analyze a bounded, large document package | Long context |
| Calculate structured financial data | SQL |
| Retrieve current operational status | APIs |
| Apply deterministic eligibility conditions | Business rules |

The key is to identify the nature of the workload, not automatically introduce an LLM-based retrieval layer.

## **10. How to Choose — An Engineering Decision Framework**

We can now convert the discussion into a practical decision process.

### **10.1 Start with the problem, not the technology**

**Step 1 — What is actually missing?**

Is the model behaving incorrectly or failing to follow instructions?

→ Evaluate Prompting first.

Does the model need a consistent, learned task behavior?

→ Evaluate Fine-Tuning.

Does the application need external, changing, or source-traceable knowledge?

→ Evaluate RAG.

Is the information bounded and can it fit into the context window?

→ Evaluate Long Context.

Is the task structured, operational, or governed by deterministic rules?

→ Evaluate SQL, APIs, or Business Rules.

These are initial routing questions, not mutually exclusive branches. A real application may satisfy several at once.

### **10.2 Evaluate architecture constraints**

After identifying the problem, assess the following dimensions.

| Requirement | Questions to ask |
|---|---|
| Knowledge freshness | How frequently does the information change? |
| Source traceability | Must answers cite authoritative documents? |
| Access control | Do different users have different data permissions? |
| Task behavior | Does the model need a specialized or consistent behavior? |
| Context capacity | Can the necessary input fit within a practical context budget? |
| Latency | What is the response-time requirement? |
| Cost | What is the budget per task or query? |
| Reliability | What happens when evidence is unavailable or contradictory? |
| Maintenance | Who updates, validates, and governs the information? |
| Evaluation | How will we measure correctness and verify improvements? |

The output should be a documented architecture decision, not merely a preference for a particular technology.

## **11. Cost, Latency, and Maintenance — The Trade-Offs Behind the Decision**

A technically possible architecture is not automatically an economically appropriate one.

We need to consider the full system lifecycle.

### **11.1 Prompting**

Typical costs:

- Prompt tokens.
- Input and output inference.
- Prompt testing and maintenance.

Its implementation is usually relatively straightforward, but prompt complexity can grow when many edge cases are added.

### **11.2 RAG**

Typical costs:

- Data extraction and parsing.
- Embedding generation.
- Index storage.
- Retrieval infrastructure.
- Query embeddings.
- Reranking, where used.
- LLM inference.
- Index updates and operational monitoring.

RAG can reduce the amount of information sent to the generator, but it introduces a retrieval and data-management pipeline.

### **11.3 Fine-Tuning**

Typical costs:

- Dataset preparation.
- Training computation.
- Experimentation.
- Model evaluation.
- Version management.
- Model deployment and inference.

Fine-tuning may reduce repeated prompt requirements or allow smaller models to perform specialized tasks more effectively. Whether it reduces total cost must be demonstrated through measurement.

### **11.4 Long Context**

Typical costs:

- Large input-token consumption.
- Context processing.
- Potentially greater latency.
- Infrastructure and model-tier requirements.

A larger context window may simplify data preparation for certain workloads, but the application still needs to ensure that the model can effectively use the information.

### **11.5 A lifecycle-based comparison**

| Cost area | Prompting | RAG | Fine-Tuning | Long Context |
|---|---|---|---|---|
| Initial preparation | Low–moderate | Moderate–high | High | Low–moderate |
| Runtime input size | Variable | Often selective | Variable | Potentially large |
| Index infrastructure | No inherent need | Usually required | No inherent need | No inherent need |
| Training infrastructure | No | Not required for standard modern RAG | Required for training | No |
| Data updates | Update prompt/input | Update external knowledge | May need retraining | Refresh input |
| Operational complexity | Usually lower | Higher | Higher | Model/workload-dependent |

These are qualitative tendencies, not universal cost rankings.

The relevant question is:

**What is the total cost of delivering an acceptable answer under the workload's accuracy, latency, security, and maintenance requirements?**

A system that is inexpensive per inference but requires expensive and unreliable data maintenance may not be economical.

Likewise, a system that provides excellent benchmark accuracy at an unacceptable operating cost may not be the correct production choice.

## **12. Evaluation — How Do We Know the Chosen Approach Is Better?**

One of the most common engineering mistakes is evaluating an architecture by observing a few impressive answers.

That is not sufficient.

We need a consistent evaluation method.

### **12.1 Establish a baseline**

Start with the simplest plausible implementation.

For example:

- Base LLM with zero-shot prompting.
- Same base model with improved instructions.
- RAG with a controlled retrieval configuration.
- Fine-tuned model with a defined training dataset.
- Long-context version with the same evidence corpus.

The comparison must use the same underlying question set where the approaches are being evaluated against the same task.

### **12.2 Measure the correct outcome**

| Evaluation dimension | What to measure |
|---|---|
| Answer quality | Correctness, completeness, relevance |
| Evidence quality | Whether required supporting information is present |
| Grounding | Whether claims are supported by supplied evidence |
| Source quality | Whether cited documents are authoritative |
| Access compliance | Whether restricted information is protected |
| Latency | End-to-end response time |
| Cost | Cost per accepted task |
| Stability | Performance across repeated and varied queries |
| Maintenance | Effort required to keep the system current |

RAG will later receive a much deeper evaluation treatment in Episode 016. Here, the point is to establish that architecture selection must be evidence-led.

### **12.3 Compare using controlled experiments**

A practical initial evaluation might contain:

- A set of factual questions.
- A set of questions involving multiple documents.
- Questions that require current information.
- Questions with conflicting or outdated sources.
- Questions requiring a specific response format.
- Unanswerable questions.
- Questions involving restricted information.

Use the same ground-truth evidence and documented assumptions wherever the comparison is applicable.

An illustrative evaluation dataset may contain 100 questions, but the sample size should be selected based on the workload and the precision of the conclusions required.

No performance numbers should be invented to declare one architecture superior.

The purpose is to determine which approach meets the requirements with an acceptable cost and operational profile.

## **13. Common Engineering Mistakes**

Before choosing an approach, engineers should recognize several recurring mistakes.

| Mistake | Why it is problematic | Better engineering practice |
|---|---|---|
| Adding a longer prompt to solve missing knowledge | Instructions cannot create unavailable evidence | Connect an authoritative information source |
| Fine-tuning frequently changing facts | Model updates are not a reliable document lifecycle | Maintain external knowledge and retrieval |
| Assuming long context means perfect recall | Models may not use every passage effectively | Evaluate context utilization |
| Assuming RAG eliminates hallucinations | Retrieval and generation can both fail | Validate evidence and outputs |
| Adding RAG to structured calculations | Introduces unnecessary retrieval uncertainty | Use SQL or deterministic computation |
| Using fine-tuning before establishing a baseline | Cannot identify whether behavior adaptation is needed | Evaluate prompting and task requirements first |
| Combining every approach immediately | Increases complexity without demonstrated benefit | Add components when requirements justify them |
| Trusting citations generated by the model | A citation may be absent or unsupported | Validate source identity and claim-to-source relationships |

The central point is that greater architectural complexity should have a measurable justification.

## **14. The Engineering Principle — Choose the Simplest Architecture That Meets the Requirements**

We have examined four ways of improving an LLM application.

The important conclusion is not that one technique replaces all the others.

Instead, each technique should be applied to the problem it is designed to address.

## **Architecture selection principles**

**Prompting**

Change instructions when the problem concerns how the model should perform a task.

**RAG**

Retrieve external evidence when the application needs knowledge that is not reliably available in its model parameters or current input.

**Fine-Tuning**

Adapt the model when the required behavior or task performance cannot be achieved adequately through simpler methods.

**Long Context**

Provide more information directly when the workload benefits from examining a bounded, larger body of input.

The best architecture may be one approach or a combination of several.

It may also be SQL, APIs, or deterministic business logic instead of an LLM-based retrieval system.

An engineer should be able to explain:

- What problem each component solves.
- Why the component is necessary.
- What assumptions it depends on.
- What failure modes it introduces.
- How its effectiveness will be measured.
- What simpler alternatives were considered.

That is the difference between assembling AI components and designing an AI system.

## **15. Key Takeaways**

1. Prompting changes instructions, not the model's underlying knowledge store.
2. RAG provides access to external evidence through retrieval and context augmentation.
3. Fine-tuning adapts model parameters or trainable components to improve task-specific behavior.
4. Long context allows more information to be supplied, but does not guarantee that the model will use it effectively.
5. RAG and fine-tuning are not mutually exclusive.
6. Long context and RAG can complement each other.
7. SQL, APIs, and business rules may be more appropriate for certain workloads.
8. Architecture selection must consider accuracy, evidence, freshness, security, latency, cost, and maintenance.
9. Every architectural decision needs an evaluation method.

**Remember:**

> Do not ask which technology is more powerful before understanding which problem needs to be solved.

## **16. Looking Ahead — From Architecture Selection to Knowledge Representation**

In this episode, we have examined four approaches to extending an LLM application.

We have learned that the choice depends on the type of problem:

- Prompting addresses instructions.
- Fine-tuning addresses model adaptation.
- Long context addresses input capacity.
- RAG addresses external knowledge access.

But this comparison leads to a deeper question:

**Where does the model's knowledge actually come from, and how is that knowledge represented?**

A model can answer using patterns encoded in its parameters, information provided in its current context, and evidence retrieved from an external source.

These mechanisms have different properties, update paths, and reliability boundaries.

In the next episode, we will examine this distinction in greater depth.

**Next: RAG-003 — Parametric vs. External Knowledge**

We will investigate:

- Parametric memory.
- Non-parametric memory.
- Model weights and external knowledge stores.
- Knowledge representation and retrieval.
- Knowledge freshness and update mechanisms.
- Provenance and source traceability.
- The relationship between model knowledge and enterprise knowledge systems.

The objective is to understand not simply how an LLM obtains information, but how an AI system should govern the information it uses.

## **References and Further Reading**

The following sources support the article's principal technical arguments. They are grouped by the concepts they establish rather than by vendor preference.

### **A. Foundational research**

**[1] Lewis et al. (2020)**

*Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.*

NeurIPS 2020.

[https://arxiv.org/abs/2005.11401](https://arxiv.org/abs/2005.11401)

Contribution: The original RAG formulation, parametric and non-parametric memory, neural retrieval, and retrieval-augmented generation through fine-tuned models.

**[2] Brown et al. (2020)**

*Language Models are Few-Shot Learners.*

NeurIPS 2020.

[https://arxiv.org/abs/2005.14165](https://arxiv.org/abs/2005.14165)

Contribution: In-context learning and few-shot prompting without gradient updates at inference time.

### **B. Long context and RAG comparison**

**[3] Liu et al. (2024)**

*Lost in the Middle: How Language Models Use Long Contexts.*

Transactions of the Association for Computational Linguistics, 12, 157–173.

[https://aclanthology.org/2024.tacl-1.9/](https://aclanthology.org/2024.tacl-1.9/)

DOI: [https://doi.org/10.1162/tacl_a_00638](https://doi.org/10.1162/tacl_a_00638)

Contribution: Empirical analysis of information position within long contexts and the limitations of long-context utilization.

**[4] Li et al. (2024)**

*Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach.*

EMNLP 2024 Industry Track, pages 881–893.

[https://aclanthology.org/2024.emnlp-industry.66/](https://aclanthology.org/2024.emnlp-industry.66/)

DOI: [https://doi.org/10.18653/v1/2024.emnlp-industry.66](https://doi.org/10.18653/v1/2024.emnlp-industry.66)

Contribution: Empirical comparison of RAG and long-context approaches, including the Self-Route hybrid strategy.

**[5] Li et al. (2024)**

*Long Context vs. RAG for LLMs: An Evaluation and Revisits.*

[https://arxiv.org/abs/2501.01880](https://arxiv.org/abs/2501.01880)

Contribution: A further evaluation of the differences between long-context and retrieval-based approaches across different query and dataset types.

### **C. Fine-tuning and hybrid approaches**

**[6] Zhang et al. (2024)**

*RAFT: Adapting Language Model to Domain Specific RAG.*

[https://arxiv.org/abs/2403.10131](https://arxiv.org/abs/2403.10131)

Contribution: Retrieval Augmented Fine-Tuning, demonstrating that model adaptation and retrieval can work together.

### **D. Engineering and implementation references**

**[7] Microsoft Learn**

*Retrieval-Augmented Generation.*

[https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation](https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation)

Contribution: Modern retrieve–augment–generate architecture and practical distinctions between RAG, fine-tuning, and model behavior.

**[8] Microsoft Learn**

*RAG Prompt Engineering.*

[https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-prompt-engineering](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-prompt-engineering)

Contribution: The relationship between retrieved evidence, prompt construction, grounding, context management, and generation.

**[9] Google Cloud**

*Develop a Generative AI Application.*

[https://docs.cloud.google.com/docs/ai-ml/generative-ai/develop-generative-ai-application](https://docs.cloud.google.com/docs/ai-ml/generative-ai/develop-generative-ai-application)

Contribution: Grounding and model tuning as complementary techniques for improving LLM applications.

### **E. BVC research material**

**[10] Beyond Vibe Coding — RAG Research Collection**

[https://github.com/donghp/beyond-vibe-coding/tree/main/rag/research](https://github.com/donghp/beyond-vibe-coding/tree/main/rag/research)

Particularly relevant:

- `EVIDENCE_REGISTER.md`
- `RESEARCH_METHOD.md`
- `RESEARCH_QUESTIONS.md`
- `RAG_FAILURE_DIAGNOSIS_AND_EVALUATION_STANDARD_V0.1.md`

These establish the source hierarchy, evidence requirements, technical review discipline, and distinction between empirical results and engineering recommendations.

---

*Dong Hong · Beyond Vibe Coding*

**Learn continuously. Understand deeply. Build thoughtfully. Improve every day.**

**AI is a tool. Engineering is our capability.**

Copyright © 2026 **Dong Hong · Beyond Vibe Coding**. All rights reserved.
