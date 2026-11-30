# PDF-to-Markdown Knowledge Ingestion Standard
**Document ID:** BVC-RAG-PDF-001  
**Version:** 1.0.0  
**Status:** Active research-ingestion procedure  
**Owner:** Dong Hong · Beyond Vibe Coding  
**Applies to:** `rag/research/` and future episode source notes

## 1. Purpose

This standard defines how PDF research papers, course materials, technical tutorials, standards, and other documents are converted into searchable Markdown knowledge without losing source identity, page references, figures, tables, formulas, caveats, or rights information.

The objective is not merely to make files smaller. It is to create reliable, traceable research artifacts that future ChatGPT windows and human reviewers can use without repeatedly processing large PDFs.

**A Markdown conversion is a derived research artifact, not a replacement for the source PDF.**

## 2. Core principles

1. Preserve the original source file unchanged.
2. Keep source metadata and a checksum.
3. Preserve printed page number and PDF physical page number separately.
4. Retain headings, section hierarchy, equations, tables, captions, references, and appendices.
5. Inspect diagrams, screenshots, scanned pages, and complex tables visually; parsed text alone may be incomplete.
6. Mark uncertain or unreadable content instead of guessing.
7. Separate verbatim source text from BVC notes, interpretations, and summaries.
8. Respect copyright and license terms. Conversion for internal research does not grant republication rights.
9. Preserve exact citation targets and section/page locations.
10. Re-run quality checks after OCR, parser, or manual corrections.

## 3. Source record required before conversion

Create a source manifest with:
- Stable source ID (e.g. `PDF-RAG-0001`).
- Exact original filename.
- Full title.
- Authors/organization.
- Publisher, venue, course, or website.
- Publication date and version.
- Source URL or acquisition context.
- Date acquired/accessed.
- PDF page count.
- Printed pagination range, if present.
- Language.
- License/copyright statement and allowed use.
- SHA-256 checksum of the original PDF.
- Conversion tool and version.
- Conversion date.
- Reviewer and review status.

If licensing or reuse rights are unknown, mark them as unknown. Do not infer open licensing from a public download link.

## 4. Recommended storage layout

For each source, use a stable directory:

```text
rag/research/sources/
  PDF-RAG-0001/
    source.yaml
    original/
      original-source.pdf
    markdown/
      source.md
      tables.md
      figures/
        figure-001-description.md
        figure-001.png
    notes/
      research-notes.md
      claim-map.md
    qa/
      conversion-report.md
```

The original PDF may be stored in Git LFS or a permitted external archive if repository size or rights make normal Git storage unsuitable. Do not commit a PDF unless redistribution rights and repository storage policy allow it.

For documents with restrictive licenses, keep only allowed metadata, links, short quotations, and original BVC notes. Store no unauthorized full-text copy or reconstructed figure.

## 5. Markdown structure

The main `source.md` should begin with a metadata block:

```yaml
---
source_id: PDF-RAG-0001
title: "Exact source title"
authors: ["Author One", "Author Two"]
publisher: "Publisher / venue"
publication_date: "YYYY-MM-DD"
version: "1.0"
language: "en"
source_url: "https://..."
original_filename: "exact-file.pdf"
pdf_pages: 0
printed_pages: "x-y"
sha256: "..."
conversion_tool: "tool and version"
converted_at: "YYYY-MM-DD"
license: "exact known license or unknown"
rights_status: "review_required"
content_type: "research_paper"
---
```

Use:
- `#` for source title.
- `##` for major sections.
- `###` and `####` for original subsection structure.
- Explicit page markers, e.g. `<!-- PDF_PAGE: 12 | PRINTED_PAGE: 8 -->`.
- Table captions and figure captions as authored in source.
- Footnote markers and their text.
- Bibliography entries with exact identifiers/URLs.

Do not renumber a source's sections or silently rewrite its terminology.

## 6. Page and location fidelity

Each major section or page block must include source locations. Record both:
- PDF physical page (1-based page in the file).
- Printed page label (may differ due to covers/front matter).

When the PDF has no printed pagination, record `printed_page: null`.

For a claim ledger, cite the narrowest reliable location:
- Paper: section, subsection, page, figure/table number.
- Book/course notes: chapter, section, printed page and PDF page.
- Documentation: heading, URL, version or accessed date.
- Code: repository, commit SHA, path, line range where available.

## 7. Tables, figures, diagrams, and formulas

### Tables
- Preserve row/column relationships and headers.
- Do not flatten a table into prose if its structure matters.
- Include caption, page location, footnotes, units, and notes.
- For very wide tables, preserve as a Markdown table or a dedicated `tables.md` with a link from the main source.

### Figures and diagrams
- Preserve figure number, exact caption, page location, and visual asset only when license/rights permit.
- Write an original textual description of the figure's components, direction, labels, and intended message.
- If a source diagram cannot be redistributed, do not copy it into BVC public articles. Link/cite the source and create an original BVC diagram if needed.
- Note OCR gaps and text embedded in the figure.

### Equations
- Preserve mathematical notation using LaTeX.
- Define every symbol when the source does.
- Do not simplify or transform equations without labeling the transformation as a BVC note.

## 8. Scanned PDFs and OCR

When the PDF is image-based:
1. Inspect representative pages before selecting OCR.
2. Use one controlled OCR pass with a recorded engine/version and language where possible.
3. Manually verify equations, unusual symbols, names, numerical results, and table cells.
4. Compare OCR output to the rendered page images.
5. Mark unreadable regions explicitly, e.g. `[unreadable in source image]`.
6. Never fill unreadable text from context or an external summary without recording that it is an editorial reconstruction.

For mixed PDFs, combine embedded text extraction and page-image review.

## 9. Conversion quality assurance

Every conversion must have a `conversion-report.md` containing:

| Check | Pass condition |
|---|---|
| Page coverage | Every PDF page is represented or explicitly marked blank/omitted with reason |
| Heading fidelity | Major and minor source headings preserved |
| Pagination | PDF and printed page mapping verified |
| Tables | All material tables preserved and visually checked |
| Figures | Captions, numbers, and useful descriptions preserved |
| Equations | Material formulas checked against page image |
| References | Bibliography and persistent identifiers retained |
| Text encoding | No obvious mojibake, dropped glyphs, or broken Unicode |
| OCR confidence | Low-confidence segments flagged and reviewed |
| Copyright | Storage and reuse rights recorded |
| Integrity | Original PDF checksum recorded |
| Citation traceability | Page/section markers usable by future research |

Assign one state:
- `verified`: checks complete and reviewer confirms fidelity.
- `verified_with_gaps`: usable but known gaps are documented.
- `needs_review`: material content not yet checked.
- `blocked_by_rights`: conversion or storage cannot proceed under known rights.
- `failed`: unsuitable or corrupted conversion.

Do not cite a `needs_review` extraction as exact evidence for a material technical claim without checking the original page.

## 10. Research notes versus source transcription

Never mix original source content and BVC interpretation without labels.

Recommended structure in `research-notes.md`:
- Source summary (original BVC wording).
- Key mechanisms.
- Claims supported by the source.
- Claims not supported by the source.
- Limitations and assumptions.
- Conflicts with other sources.
- Relevance to episodes.
- Open research questions.
- BVC engineering implications (clearly marked as synthesis).

## 11. PDF-to-Markdown workflow

1. Register source metadata.
2. Check license and permitted internal/public use.
3. Compute original PDF checksum.
4. Extract text while preserving page boundaries.
5. Inspect figures, tables, and scanned sections as images.
6. Convert structure into Markdown.
7. Preserve exact citations and source page mappings.
8. Create figure/table descriptions or separate assets where permitted.
9. Run quality-assurance checklist.
10. Have a human review important material before marking verified.
11. Add the source to `KNOWLEDGE_SOURCE_CATALOG.md` and relevant references to `EVIDENCE_REGISTER.md`.
12. Map relevant claims and pages to one or more episodes.
13. Re-fetch/verify all GitHub artifacts after commit.

## 12. Usage in ChatGPT sessions

When a new ChatGPT window needs source knowledge:
- Read the source manifest and conversion report first.
- Use Markdown for broad search and navigation.
- Open exact relevant sections/pages for material claims.
- Inspect original PDF page images whenever a table, formula, diagram, or scan is ambiguous.
- Treat extracted text as a derivative representation; the source PDF remains authoritative for exact wording and visual content.
- Do not assume locally uploaded PDF binaries transfer between conversations. GitHub source references, permitted Markdown derivatives, and source URLs should make the knowledge discoverable.

## 13. Copyright and public release

Internal source notes and public manuscripts are different artifacts.

Before placing converted text or images in a public repository/article:
- Check the source license and any publisher restrictions.
- Avoid reproducing a substantial portion of copyrighted text.
- Prefer original summaries, analysis, short attributed quotations, and links.
- Do not redistribute third-party datasets or figures without permission.
- Keep the original author's citation and attribution intact.
- Record restrictions in the source manifest.

A public GitHub repository does not automatically grant permission to redistribute third-party PDFs or their full extracted text.

---

*Dong Hong · Beyond Vibe Coding*

**Learn continuously. Understand deeply. Build thoughtfully. Improve every day.**

**AI is a tool. Engineering is our capability.**

Copyright © 2026 **Dong Hong · Beyond Vibe Coding**. All rights reserved.
