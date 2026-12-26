# 01 — Source Library

The Source Library preserves original-source identity and provenance. It is not the place for extended analytical notes.

## Per-source directory

`YYYY/<source-id-slug>/`

Recommended contents:
- `metadata.yaml` — canonical bibliographic and provenance record.
- `source.pdf`, `snapshot.html` or `source.md` — only when capture or redistribution is permitted.
- `capture-notes.md` — optional description of capture method and any missing content.

## Source integrity

- Never modify a captured original in place.
- Keep distinct versions in separate versioned records or subdirectories.
- Record SHA-256 only after hashing the actual local file.
- Record license as the actual stated license; use NOT_STATED when none is identified.
- Do not assume public accessibility means permission to redistribute.
- Prefer official publisher/author URLs and DOI records.
- For web pages, preserve canonical URL and access date; local snapshots are optional and subject to terms.

## Naming convention

Use `YYYY.MM-identifier-short-slug.ext` for downloaded papers where the date and stable identifier are known. For arXiv use the arXiv ID and version in metadata; do not overwrite older revisions.

## Registers

- [Source Register](source-register.yaml)
- [P0 Reading Queue](p0-reading-queue.csv)
