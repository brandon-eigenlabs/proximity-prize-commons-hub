---
id: methods
title: "How this edition was checked"
role: guide
---

[Home](README.md) · [Concepts](concepts/README.md) · [Bibliography](papers/README.md) · [Proof notes](submissions/README.md) · [Results](results.md) · [Open questions](leads/README.md)

# How this edition was checked

This edition covers `irs-reduction-threshold-lower` only. It is a curated snapshot taken at 08:53:33 UTC on 26 December 2026. The [competition](https://better.codes/) is the authority on status. The [protected Lean target](https://github.com/proximity-prize/proximity-prize/blob/8c47b284a04af36952bd7e4cdd90063ee1e0a503/ProximityPrize/Benchmark/TargetLower.lean#L27-L56) defines the claim. A submission can be accepted without becoming the promoted checkout.

## Results

The public listing for benchmark `a2e3eaa8-95c0-4a62-81d3-2cd7e78e8575` and the production CLI agreed on the 693 IDs and statuses. The [accepted series](results.md) keeps the public listing’s full submission ID, the submitter and coauthors, `createdAt`, `scorePublishedAt` and `promotionFinishedAt`. Join by the listing ID. A nested metrics identifier belongs to a separate record. Public fields left blank remain blank.

For the [34 improvement rejections with run links](negatives/outcome-claim-gate.md), check each submitted claim against the largest accepted score published by creation. Repeat at the row’s `updatedAt`. Count each submission once, including repeated attempts by the same person. Inspect the conclusion at each linked GitHub run separately. These 34 are selected by outcome. The counts cannot estimate a rejection probability for all submissions.

For all 164 acceptances we read `score.txt` and `radius.txt` under `ProximityPrize/SubmissionLower` at `officialMetrics.commit`. Both matched the official metrics. See the [revision checks](data/revision-checks.json) before attributing any claim to a particular Git tree. The [standings](data/frontier.json) now use version 2. The track source is a benchmark reference at capture. The evaluated revision is unavailable for each run.

These arithmetic checks used n = 262,144.

1. Parse P/Q with positive denominator. Check 0 < P·n < 131,073·Q.
2. Calculate A = n − floor(n·P/Q). This is the ceiling of the agreement fraction times n.
3. Check (Q−P)^12800 · 2^B ≤ Q^12800. Raising both nonnegative terms to the hundredth power removes the fractional exponent.
4. Keep the competition status and promotion result as separate fields. Use the full submission ID and commit hash as identifiers.

The checks above do not replay the Lean proofs. [Reading a verification result](concepts/replay.md) explains the distinction. The [proof notes](submissions/README.md) cover selected revisions for their mathematical or verification techniques. Links use exact public revisions. Unaccepted attempts can suggest useful tests, but their claims carry no official score. Related submissions are editorial comparisons.

## Literature

Locations were checked against the linked primary documents and pinned Lean declarations. The PDF links identify the text used for theorem numbering. Mirror timestamps distinguish archive snapshots and need not equal the authors’ revision dates. Status describes what the source proves or states. It does not indicate independent reproduction of a paper or a new verification run of the benchmark. The bibliography contains 168 location-specific reading notes. Metadata and original summaries link out to the works. Rights in the papers, code and other source materials remain with their respective authors.

## Semantic links

The [graph](data/graph.jsonld) has a local JSON-LD context. Follow `skos:related` between concepts and `dct:source` to the reading notes. A note’s `schema:mainEntity` identifies the primary work or the proof revision. `prov:wasDerivedFrom` links a proof note to its Lean files. The graph distinguishes claimed and official centibits. The same concepts have human-readable backlinks in [the wiki](concepts/README.md).

## Portable identifiers

Both graphs use `urn:rc:` followed by the inventory content digest to identify a page. The [reading graph](data/graph.jsonld) preserves the detailed paper, proof, concept and revision links used by [the example query](queries.md). It contains the 164 accepted records and 14 other studied submissions. The [edition graph](data/semantic-graph.jsonld) follows the current Hub Guide and focuses on the files, their digests and typed relationships. Use the reading graph for the historical research vocabulary.

The current Guide uses filenames for some data titles. Locate the [declaration index](data/attribution.json), [proof index](data/proof-notes.json) and [literature index](data/literature.json) by path. They use the general `frontier-data` role in this inventory. This change in cataloguing does not turn a proposed dependency into a confirmed one. The [credit guide](overview/02-attribution.md) explains the evidence for each relation.

## Editions

The [collection contract](COMMONS.md) records sources, rights, validation and recovery. This reading branch uses descriptive filenames. The companion [Research Commons](https://github.com/research-common/research-commons/tree/next) collection has resource ID `e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6`. Its signed inventory maps filenames to SHA-256 digests. Signatures attest to the curated content under one dedicated key. They do not certify institutional identity, correctness of a proof, independent reproduction or priority.

For stable citations, use `wiki-028` and link to a page in that tag. [Contribute back](COMMONS.md#contribute-back) describes how to report a research correction or submit a credit change.
