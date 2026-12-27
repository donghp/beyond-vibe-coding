# 01 — Source Library

The Source Library preserves original-source identity and provenance. It is not the place for extended analytical notes.

## Per-source directory

`YYYY/<source-id-slug>/`

Recommended contents:
- `metadata.yaml` — canonical bibliographic and provenance record.
- `source.pdf`, `snapshot.html`, or `source.md` — only when capture or redistribution is permitted.
- `capture-notes.md` — optional description of capture method and missing content.

## Source integrity

- Never modify a captured original in place.
- Keep distinct versions in separate versioned records or subdirectories.
- Record SHA-256 only after hashing the actual local file.
- Record the actual license; use NOT_STATED or PENDING_VERIFICATION when appropriate.
- Do not assume public accessibility grants redistribution permission.
- Prefer official publisher/author URLs and DOI records.
- For arXiv, distinguish first-submission date from latest revision date and version.
- A latest revision does not overwrite historical first-submission metadata.

## P0 source set

| Source ID | Source | Current evidence boundary |
|---|---|---|
| SRC-2026-001 | Anthropic harness-design article | Official web article reviewed; no local PDF required or claimed. |
| SRC-2026-002 | AI Harness Engineering | arXiv record and HTML full text reviewed; exact local PDF/hash and reuse-license confirmation remain open. |
| SRC-2026-003 | StateHarness | Content reviewed through an accessible rendering; primary PDF/revision confirmation remains open. |
| SRC-2026-004 | UNU agent-harness governance | Official page and abstract reviewed; full report pending. |
| SRC-2026-005 | MemTrace | arXiv record/full text reviewed; preserve exact revision status and local-file/license limits in metadata. |

## Registers

- [Source Register](source-register.yaml)
- [P0 Reading Queue](p0-reading-queue.csv)

## Related publication

The project’s first public architectural position paper is [ARTICLE-001 on DEV.to](https://dev.to/donghp/beyond-agent-harnesses-why-reliable-ai-engineering-must-be-project-centric-5g38). The article is a research output, not a primary literature source and must not be added to the P0 source set as evidence for its own claims.

References to ITIL, TOGAF, SLSA, and NIST AI RMF in ARTICLE-001 are contextual prior art. Add them to the formal source register only after source screening and a comparison protocol.
