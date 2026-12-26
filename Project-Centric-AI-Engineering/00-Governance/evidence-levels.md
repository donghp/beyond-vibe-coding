# Evidence and Verification Status

## Source verification statuses

These statuses describe source-processing progress. They are not a single cumulative truth label; record each achieved state and do not infer later states from earlier ones.

| Status | Meaning |
|---|---|
| SOURCE_VERIFIED | Bibliographic identity and originating source have been checked |
| PDF_VERIFIED | Exact PDF file/version has been accessed and identified |
| CONTENT_REVIEWED | Relevant source content has been read and reviewed |
| CLAIM_EXTRACTED | One or more source claims have been tied to precise evidence locations |
| PENDING_VERIFICATION | Required source or content verification remains outstanding |
| SUPERSEDED | This source/version has been superseded; retain its historical record |

A source can be SOURCE_VERIFIED without PDF_VERIFIED. A web article may be CONTENT_REVIEWED without a local PDF. SUPERSEDED is a lifecycle marker and should retain the prior version's record.

## Claim evidence strength

Use a separate qualitative assessment for individual claims:

- DIRECT: explicit result, statement, table or artifact in the source.
- INDIRECT: interpretation supported by source material but not directly stated.
- CONTEXTUAL: relevant background or framing, not evidence for the claim itself.
- INFERENCE: our reasoned interpretation.
- UNVERIFIED: insufficient source evidence.

## Research maturity

- DISCOVERED
- SOURCE_VERIFIED
- CONTENT_REVIEWED
- CLAIM_EXTRACTED
- CROSS_SOURCE_REVIEWED
- CASE_STUDY_SUPPORTED
- EMPIRICALLY_VALIDATED
- OWNER_ACCEPTED

Do not conflate source status, claim evidence strength and overall research maturity.
