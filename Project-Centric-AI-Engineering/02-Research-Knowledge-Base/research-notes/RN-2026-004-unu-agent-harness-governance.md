---
note_id: RN-2026-004
source_id: SRC-2026-004
title: "Engineering and Governing the Agent Harness: A Technology and Policy Framework for the Runtime Layer of Agentic AI"
authors: ["Jia An Liu"]
publication_venue: "United Nations University"
publication_date: "2026-07-21"
source_version: "Official publication page and abstract reviewed 2026-12-27; full report pending"
doi: null
url: "https://unu.edu/publication/engineering-and-governing-agent-harness-technology-and-policy-framework-runtime-layer"
access_date: "2026-12-27"
source_status: SOURCE_VERIFIED
research_status: DISCOVERED
license: "NOT_STATED"
local_source: null
sha256: null
---

# Research Note — RN-2026-004

**Status:** Provisional abstract-level note only. The official UNU publication page confirms title, author, date and abstract, but the full report/PDF has not yet been inspected. Do not treat this as a completed literature review.

## 1. Bibliographic Information
- Author: Jia An Liu.
- Title: *Engineering and Governing the Agent Harness: A Technology and Policy Framework for the Runtime Layer of Agentic AI*.
- Publisher: United Nations University.
- Publication date: 21 July 2026.
- Official page: https://unu.edu/publication/engineering-and-governing-agent-harness-technology-and-policy-framework-runtime-layer
- DOI: Not identified on the reviewed page.
- Source type: Institutional research/policy report.
- License: NOT_STATED on the reviewed page; verify report terms.
- Full text/PDF: page advertises a PDF download, but it has not been retrieved and checked in this pass.
- SHA-256: NOT_AVAILABLE.

## 2. Research Problem
The report examines the agent harness as both a technical runtime layer and a governance object. It addresses how long-running tool-using agents maintain context and state, take actions, resume work, obtain approvals and produce external effects—and how institutions can document, evaluate and govern that layer.

## 3. Main Concepts and Architecture
The abstract distinguishes:
- Model: the foundation model producing decisions/actions.
- Harness: runtime software/configuration mediating context, tools, memory, state, approvals, interruption, resumption and recoverable actions.
- Environment: repositories, browsers, shells, databases, APIs and other task-world resources.
- Platform: institutional/commercial delivery channel.

The abstract identifies recurring patterns: bounded iteration, read-only parallelism, controlled writes, two-stage compaction, persistence of large tool outputs, resumable sessions, trajectory retention, scoped tool permissions, lifecycle hooks and provider abstraction.

It also identifies harness-layer risks including prompt injection, excessive tool blast radius, credential mishandling, memory poisoning, procedural drift, audit opacity, sub-agent privilege escalation, supply-chain risk and goal-pursuit drift.

## 4. Methodology
At abstract level, the report says it draws on research literature, public technical documentation, engineering essays, open-source code inspection and available analyses of closed systems, comparing contemporary implementations across coding agents, general assistants, orchestration libraries and research harnesses.

The exact sample, search/screening protocol, case selection, analytical framework and limitations must be extracted from the full report before methodology can be assessed.

## 5. Evidence and Findings
| Claim ID | Abstract-level finding | Evidence location | Boundary |
|---|---|---|---|
| CLM-UNU-001 | Harness should be treated as a distinct runtime object between model and environment/platform. | Official abstract | Full argument requires report review. |
| CLM-UNU-002 | Contemporary implementations show patterns including bounded iteration, controlled writes, resumability, scoped permissions and provider abstraction. | Official abstract | Sample and coding scheme unknown until full text review. |
| CLM-UNU-003 | Harness-layer risks emerge from runtime interactions, including prompt injection, memory poisoning, privilege escalation and goal drift. | Official abstract | Risk taxonomy and supporting cases require full text. |
| CLM-UNU-004 | Institutions should document harness configuration, use least privilege and approval gates, preserve recoverability and evaluate model–harness pairs. | Official abstract | Recommendations; not a validated universal control set. |

## 6. Limitations
- Only the official publication page and abstract have been reviewed.
- No full-text methodology, case inventory, evidence tables or limitations section has been inspected.
- License and PDF version remain unverified.
- Abstract-level descriptions cannot establish the report's exact scope or strength of evidence.

## 7. Relationship to Five Pillars
- **Task — Potentially strong:** bounded iteration and explicit runtime configuration; confirm from full text.
- **Context — Strong at abstract level:** context management, compaction and persistent tool outputs.
- **State — Strong at abstract level:** memory, resumable sessions and trajectory retention.
- **Change — Strong at abstract level:** controlled writes, interruption, recovery and lifecycle hooks.
- **Evidence — Strong at abstract level:** trajectory retention, auditability and system evaluation.

These are provisional mappings, not a completed content assessment.

## 8. Relationship to Cross-cutting Authority
Potentially direct and substantial: scoped permissions, explicit approval gates, least privilege, operator accountability and intervention. This source may create a major novelty conflict for any generic claim that project-level AI-agent governance or permission boundaries are missing from harness literature.

Need inspect full report before deciding whether it formalizes project Owner authority, task-specific authorization, acceptance or cross-task governance.

## 9. Contribution Assessment
### INHERIT
Do not determine finally until the full report is read. Provisional candidates include scoped permissions, approval gates, recoverable actions, resumability, trajectory retention and provider abstraction.

### SYNTHESIZE
Potentially relate runtime controls to the proposed project-level lifecycle, but only after reviewing the report's own framework.

### EXTEND
No extension claim should be made yet. First compare the full report's technology/policy recommendations with the proposed Authority contract and five pillars.

## 10. Potential Novelty Conflict
**Potentially very high**, particularly for Authority, Change and Evidence. The report explicitly treats harness governance as a technical and policy problem and mentions approvals, scoped permissions, recovery and audit records.

Do not claim project governance of autonomous agents, permission boundaries, approval gates or auditability as novel before full-text comparison.

## 11. Research Assessment
- RQ1: likely highly relevant; full report required.
- RQ2: likely highly relevant; full report required.
- RQ3: likely relevant to risk-tiered governance and portability; full report required.
- Evidence quality: NOT_ASSESSED beyond abstract.
- Confidence: low-to-moderate, intentionally provisional.
- Next action: download and inspect official PDF; verify exact report metadata, license, methodology, case studies, recommendations and limitations.

## 12. Evidence References
| Evidence ID | Section / locator | Page | Table/Figure | URL | Claim |
|---|---|---|---|---|---|
| EVD-UNU-001 | Official publication abstract | N/A | N/A | https://unu.edu/publication/engineering-and-governing-agent-harness-technology-and-policy-framework-runtime-layer | CLM-UNU-001 |
| EVD-UNU-002 | Official publication abstract | N/A | N/A | same | CLM-UNU-002 |
| EVD-UNU-003 | Official publication abstract | N/A | N/A | same | CLM-UNU-003 |
| EVD-UNU-004 | Official publication abstract | N/A | N/A | same | CLM-UNU-004 |

No full-report page numbers are asserted.
