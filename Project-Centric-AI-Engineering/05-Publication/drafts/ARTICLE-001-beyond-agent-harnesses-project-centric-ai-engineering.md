---
article_id: ARTICLE-001
title: "Beyond Agent Harnesses: Why Reliable AI Engineering Must Be Project-Centric"
subtitle: "A Project-Centric Architecture for Context, State, Authority, Change, and Evidence"
author: "Dong Hong"
publication_target: "DEV.to"
document_type: "Technical Research & Architectural Position Paper"
status: "FIRST_RESEARCH_DRAFT"
research_cutoff: "2026-12-27"
canonical_source: "GitHub repository — Project-Centric AI Engineering"
---

# Beyond Agent Harnesses: Why Reliable AI Engineering Must Be Project-Centric

*A Project-Centric Architecture for Context, State, Authority, Change, and Evidence*

**Dong Hong · Beyond Vibe Coding**

---

## Abstract

AI coding agents are becoming capable of planning, editing repositories, running tools, evaluating results, and continuing work across long sessions. Yet the reliability of an engineering project cannot be reduced to the capability of an individual model or the sophistication of its agent harness.

A harness can coordinate execution. It does not automatically become the authority for the project, the definitive record of project knowledge, or the institution that accepts an engineering outcome.

This position paper introduces **Project-Centric AI Engineering** as a proposed way to organize reliable AI-assisted engineering around the project rather than around a conversation or a particular agent. Its working model connects five concerns—**Task, Context, State, Change, and Evidence**—under a cross-cutting principle of **Authority**. The model asks how a project can preserve its decisions and baseline across tasks, authorize bounded work, control modifications, retain traceable evidence, and make acceptance an explicit decision rather than an assumption inferred from an agent's completion message.

The proposal is deliberately conservative about novelty. Existing research already covers many of these building blocks: runtime responsibilities and trace-based evaluation, persistent project state, provenance-aware memory, and harness-level governance. The potential contribution explored here is their project-level relationship across multiple tasks, agents, models, and harness implementations. That contribution remains a hypothesis requiring deeper literature review and evidence from real engineering work.

**The central proposition is simple: an AI agent may execute the work, but the project must own the engineering process.**

## 1. The unit of work is changing

Traditional software engineering already knows how to manage work beyond an individual developer's memory. Requirements, architecture decisions, source control, issue tracking, test suites, release procedures, and review records preserve continuity when people change or work pauses.

AI-assisted development introduces a different execution pattern. A model can plan a task, call tools, edit files, inspect output, run tests, and delegate subtasks. A harness provides the runtime structure around that behavior: context management, tool access, orchestration, memory, permissions, and verification.

This is useful—but it leaves a project-level question:

**What remains authoritative when the agent session ends, the model changes, the harness is replaced, or another task begins?**

A conversation is temporary. An agent is replaceable. A harness is an execution mechanism. An engineering project, however, must retain its identity, decisions, constraints, accepted baseline, and responsibility for change.

If those elements exist only inside an agent's working context, continuity depends on reconstructing the past correctly every time. If they are held in a project-owned knowledge and evidence structure, agents can be treated as replaceable workers operating under project rules.

The distinction is not that agents should have less autonomy in every situation. It is that autonomy must operate within an authority model that belongs to the project.

## 2. What existing harness research already tells us

A project-centric approach should begin by acknowledging what has already been explored.

### 2.1 Harnesses are more than prompts

Zhong and Zhu describe AI harness engineering as a runtime substrate for foundation-model software agents. Their framework identifies responsibilities including task specification, context selection, tool registration, project memory, task state, observability, failure attribution, verification, permission boundaries, entropy auditing, and human intervention logging. They also propose evaluating an execution episode through trace evidence rather than judging only the final patch.

This is an important boundary for the present proposal: the five concerns introduced below are not claimed to be five newly discovered runtime components. Much of their operational content is already visible in harness research.

Source: [Zhong and Zhu, *AI Harness Engineering: A Runtime Substrate for Foundation-Model Software Agents*](https://arxiv.org/abs/2605.13357).

### 2.2 Long-running work needs evolving project state

StateHarness studies how coding agents can maintain an evolving record of project problems, hypotheses, findings, decisions, repository relationships, and unfinished work. It also examines how state updates can help identify downstream files, tests, and documentation affected by a change.

Its reported results are not uniformly positive: additional state-maintenance work can improve some measures while pass-to-pass regressions may also increase. This matters because persistent state is not automatically correct state. A project must still validate what it records and determine whether the information remains applicable.

Source: [Zou et al., *StateHarness: Maintaining Evolving Project State for Long-Horizon Coding Agents*](https://arxiv.org/abs/2610.17616).

### 2.3 Memory must remain consistent with the current repository

MemTrace addresses a related but distinct problem: historical observations, test results, and decisions may become stale as a repository changes. It binds execution traces to repository entities and uses repository-state relationships to decide whether historical evidence can safely be restored.

The implication is important for any project knowledge system: retaining a record is not the same as retaining a valid record. Evidence must carry provenance and be checked against the state to which it is being applied.

Source: [Xu et al., *MemTrace: State-Consistent Memory for Long-Horizon Coding Agents*](https://arxiv.org/abs/2610.04838).

### 2.4 Harness design must adapt to the model and task

Anthropic's account of long-running application development describes planner, generator, and evaluator roles, structured handoffs, context-management strategies, and iterative evaluation. It also describes removing parts of the harness as model capabilities improve.

The useful lesson is not that every project needs three agents, sprint contracts, or repeated evaluator loops. The article shows why harness structure should be tested against the current model and task. More orchestration is not automatically better; evaluation cycles can plateau, and additional runtime structure can carry meaningful cost.

Source: [Rajasekaran, *Harness design for long-running application development*](https://www.anthropic.com/research/harness-design-long-running-apps).

### 2.5 Governance is already part of the harness discussion

The United Nations University publication *Engineering and Governing the Agent Harness* treats the harness as both a technical runtime layer and a governance object. Its public abstract discusses scoped permissions, approval gates, recoverable actions, resumability, and institutional accountability.

The full report still requires detailed review before its exact overlap with this proposal can be assessed. It would be premature to claim that project-level agent governance is absent from prior work.

Source: [Liu, *Engineering and Governing the Agent Harness: A Technology and Policy Framework for the Runtime Layer of Agentic AI*](https://unu.edu/publication/engineering-and-governing-agent-harness-technology-and-policy-framework-runtime-layer).

Taken together, these works establish that context, state, verification, permissions, memory, and governance are active areas of research and engineering. A project-centric proposal must therefore explain a relationship and operating model—not simply rename known components.

## 3. From agent-centric execution to project-centric engineering

The proposed shift can be expressed through two different questions.

An agent-centric workflow asks:

- What should the agent do next?
- What context should the model receive?
- Which tools can it call?
- Did the agent finish the task?

A project-centric workflow asks additional questions:

- Who or what authorized this task?
- Which project baseline and decisions govern it?
- Which sources are authoritative, and which are merely historical observations?
- What changes are permitted within this task?
- What evidence demonstrates that the requested outcome was achieved?
- Who has the authority to accept the result and update the project baseline?

The second set of questions does not replace the harness. It defines the project-level conditions within which one or more harnesses may operate.

### Working definition

**Project-Centric AI Engineering is a proposed approach to governing AI-driven engineering change through persistent project knowledge, explicit authority, controlled execution, traceable state transitions, and independently verifiable evidence.**

This is a research definition, not a claim that the model has already been validated or shown to be novel.

## 4. A five-pillar project model

The current model organizes project-level engineering around five connected pillars.

### 4.1 Task — define the authorized unit of work

A task is more than a natural-language request. It should establish a bounded objective, the relevant baseline, permitted scope, expected artifacts, acceptance criteria, and stop conditions.

A useful task contract answers:

- What outcome is required?
- Why is the task authorized?
- Which files, systems, or interfaces are in scope?
- What must remain unchanged?
- What evidence will demonstrate completion?
- Which conditions require the worker to stop and ask for a decision?

Task decomposition and explicit contracts already appear in harness practice. The project-level question is how each task contract inherits authority and constraints from the project rather than relying on the latest prompt alone.

### 4.2 Context — provide authoritative and relevant knowledge

Context is not simply everything that can be retrieved. It is the subset of project knowledge that is relevant, trustworthy, current enough for the task, and traceable to its source.

A project may hold:

- Constitution, governance rules, and approved standards.
- Architecture decisions and system specifications.
- Current baseline and accepted implementation state.
- Research sources and interpreted research notes.
- Task history, change records, and verification evidence.

The project must distinguish original sources from summaries, decisions from hypotheses, and current requirements from superseded information. Retrieval should preserve provenance rather than flattening all content into an undifferentiated context window.

### 4.3 State — preserve continuity across tasks

State represents the project's evolving condition: baseline, decisions, completed work, unresolved issues, dependencies, risks, and pending approvals.

A task may end while the project continues. A model may be replaced while the project remains. State therefore belongs to the project and must be updated through traceable transitions.

Persistent memory research provides important mechanisms for this pillar. The project-centric question is how those mechanisms relate to approved decisions, task status, change history, and acceptance across a sequence of tasks.

### 4.4 Change — constrain and trace modifications

Change is the transition from an authorized task to a modification of project artifacts or behavior.

A controlled change should identify:

- The authority and task contract under which it was made.
- The baseline against which it was performed.
- The exact artifacts changed.
- The implementation and verification record.
- Any deviations, unresolved risks, or rollback considerations.

An agent's ability to edit a file is not itself authorization to change the project. Runtime permissions are necessary, but project-level scope and decision rights must also be explicit.

### 4.5 Evidence — establish what can be trusted

Evidence connects requirements to observed outcomes. It may include source references, commit identifiers, test output, reproducible commands, logs, review records, and explicit acceptance decisions.

Evidence should answer not only whether a test once passed, but also:

- Which source or requirement does it support?
- Against which baseline and revision was it produced?
- Can the result be reproduced?
- Has a later change invalidated it?
- Who reviewed the evidence?
- What decision was made from it?

The distinction between an agent-reported result, a source-verified fact, a test-verified outcome, and an Owner-accepted change is essential. These are different evidence states, not interchangeable labels.

## 5. Authority is cross-cutting—not another pillar

Authority is deliberately not presented as a sixth peer component. It governs how the five pillars relate.

Authority determines:

- Who can define and approve project objectives.
- Who can authorize a task and its scope.
- Which sources and decisions are authoritative.
- Which changes a worker may perform.
- Which risks require escalation or explicit approval.
- Who can accept evidence and change the project baseline.

This distinction also helps separate two concepts that are often conflated:

**Runtime permission** determines what a tool or agent is technically able to do.

**Project authority** determines what the project has authorized that actor to do in the current task and under which conditions.

A process may have write access to a repository while still lacking authority to alter an approved architecture. Conversely, a task may be authorized while its worker is technically restricted to a safe subset of operations.

The proposed model requires both layers to be aligned. The project remains accountable for the decision; the agent remains an executor.

## 6. The lifecycle: connect the pillars rather than operate them in isolation

The five pillars become meaningful when connected through a controlled lifecycle.

1. **Authorize:** establish the decision authority, task objective, scope, and acceptance conditions.
2. **Ground:** select authoritative context and record the project baseline.
3. **Execute:** let the agent or harness perform only the permitted work.
4. **Record:** capture the resulting changes, state transitions, and provenance.
5. **Verify:** evaluate the result against the task contract using appropriate independent evidence.
6. **Accept or reject:** an authorized human or designated project authority decides whether the outcome is accepted.
7. **Update:** only accepted changes advance the project baseline and authoritative state.

This lifecycle is a proposed synthesis. Its individual mechanisms are not claimed as new. The research question is whether their project-level linkage can be specified clearly, used across different harnesses, and shown to improve continuity and trust without imposing disproportionate overhead.

A task that fails verification should not silently become accepted project state. It may be revised, rejected, deferred, or escalated. The record should preserve what happened and why.

## 7. What this model does—and does not—claim

The current literature review suggests a disciplined contribution boundary.

| Category | Current position |
|---|---|
| **INHERITED** | Task contracts, context management, persistent state, trace-based evaluation, permission boundaries, evidence provenance, and human oversight. |
| **SYNTHESIZED** | A project-level relationship linking task authorization, authoritative context, state transitions, controlled change, and evidence-based acceptance. |
| **PROPOSED** | A project-owned governance lifecycle and explicit distinction between runtime permission and project decision authority, spanning multiple tasks and replaceable harnesses. |
| **VALIDATED** | No general architecture-level validation is claimed in this first paper. |

The proposal must be compared in detail with the full UNU report and the primary texts of the harness and memory studies. It must also be tested against real project records. If prior work already specifies the same lifecycle and authority relationships, the contribution must be narrowed or reframed.

## 8. Research questions

The work is organized around three questions:

**RQ1 — Project Governance:** What architectural mechanisms enable an engineering project to preserve authority, authoritative knowledge, and baseline state across long-running AI-assisted tasks?

**RQ2 — Trustworthy Change:** How should task authorization, controlled execution, traceable state transitions, and independent verification be linked into an auditable change chain?

**RQ3 — Practical Adaptability:** How can project-level governance scale across different models, agent harnesses, risk levels, and budgets without unnecessary overhead?

These questions lead to measurable evaluation needs. Candidate measures include task completion against acceptance criteria, unauthorized-scope incidents, state-reconstruction accuracy, evidence freshness, regression rate, recovery effort, human intervention frequency, and cost per validated task. The measures and experimental protocol are not yet finalized.

## 9. A practical case: Dong Hong Video Engine

A research architecture should be examined against a real engineering project, not only against diagrams.

Dong Hong Video Engine provides a candidate case because its work involves persistent project constraints, approved reference assets, bounded implementation tasks, algorithmic decisions, runtime limitations, and explicit verification requirements.

For example, a task may be authorized to analyze a motion reference without being authorized to implement retargeting or render a new video. A worker may report that a task is complete, while the project still requires source inspection, test evidence, or Owner acceptance. A previously approved baseline must remain authoritative until a new change is accepted.

These examples illustrate why task authorization, project state, change scope, and evidence should be connected. They are not yet presented as a completed empirical case study. The next research phase must audit actual repository records, task contracts, commits, verification outputs, and approval decisions. Only verified records can support empirical claims.

## 10. The cost question: governance must earn its overhead

Project-centric engineering should not mean adding paperwork to every task.

The right optimization target is not the shortest prompt or the smallest number of files. It is **cost per validated task**.

A low-risk documentation change may need a compact task contract and a deterministic check. A security-sensitive migration may require stronger authority gates, deeper context review, independent verification, and explicit acceptance. The governance depth should scale with risk, reversibility, uncertainty, and impact.

Harness research also cautions against assuming that more agents or more evaluation cycles always improve results. The project should preserve stable governance while allowing the execution mechanism to remain lightweight and adaptable.

A useful architecture is not the one with the most controls. It is the one that provides sufficient control for the risk without creating more cost than the risk justifies.

## 11. What must be demonstrated next

This first position paper establishes a research direction, not a finished theory. Several questions remain open:

1. Does the full UNU framework already define project-level authorization and acceptance relationships equivalent to those proposed here?
2. How does the proposed lifecycle differ precisely from the responsibilities and episode model in AI Harness Engineering?
3. What does StateHarness already provide for project-state transitions, and what remains outside its scope?
4. How does MemTrace's evidence-validity model relate to project-level evidence acceptance?
5. Can real engineering records demonstrate a complete chain from Owner authorization to independently verified and accepted change?
6. What measurable benefit does the model provide, and what governance overhead does it introduce?

The next phase should complete the P0 source verification, formalize the authority and lifecycle contracts, audit the Dong Hong Video Engine case, and define a small evaluation protocol. Until then, the proposed architecture should remain explicitly provisional.

## Conclusion

The growing capability of AI agents changes how engineering work is executed. It does not remove the need for a project to preserve its knowledge, decisions, authority, state, and responsibility.

A harness can make an agent more capable. Persistent memory can help it continue. Trace-based evaluation can make its work more observable. Governance controls can constrain its actions. But the engineering project must still determine what work is authorized, which information is authoritative, what changed, what evidence is sufficient, and whether the result is accepted.

That is the shift proposed by Project-Centric AI Engineering: from treating the agent session as the center of engineering work to treating the governed project as the enduring unit of continuity and accountability.

**An AI Agent may execute the work. The project must own the engineering process.**

---

## References

1. Rajasekaran, P. (2026, March 24). *Harness design for long-running application development*. Anthropic. https://www.anthropic.com/research/harness-design-long-running-apps
2. Zhong, H., & Zhu, S. (2026). *AI Harness Engineering: A Runtime Substrate for Foundation-Model Software Agents*. arXiv:2605.13357. https://arxiv.org/abs/2605.13357
3. Zou, C., Zhou, Y., Luo, X., & Zhang, X. (2026). *StateHarness: Maintaining Evolving Project State for Long-Horizon Coding Agents*. arXiv:2610.17616. https://arxiv.org/abs/2610.17616
4. Liu, J. A. (2026, July 21). *Engineering and Governing the Agent Harness: A Technology and Policy Framework for the Runtime Layer of Agentic AI*. United Nations University. https://unu.edu/publication/engineering-and-governing-agent-harness-technology-and-policy-framework-runtime-layer
5. Xu, H., Zhou, L., Jin, Z., Zhang, X., Tang, B., Li, Z., Zhou, X., & Zhang, J. (2026). *MemTrace: State-Consistent Memory for Long-Horizon Coding Agents*. arXiv:2610.04838. https://arxiv.org/abs/2610.04838

---

**Research status:** First draft for critical review. Not peer-reviewed, not empirically validated as an architecture, and not yet approved for external publication.

**Suggested canonical publication:** DEV.to  
**Research source of truth:** [Dong Hong — Project-Centric AI Engineering](https://github.com/donghp/beyond-vibe-coding/tree/main/Project-Centric-AI-Engineering)
