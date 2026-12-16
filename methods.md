[Home](README.md) · [Concepts](concepts/README.md) · [Bibliography](papers/README.md) · [Proof notes](submissions/README.md) · [Results](results.md) · [Open questions](leads/README.md)

# How this edition was checked

This edition covers `irs-reduction-threshold-lower` only. It is a curated snapshot at 2026-12-16 01:02 UTC. The [competition](https://better.codes/) is the authority on status. The [protected Lean target](https://github.com/proximity-prize/proximity-prize/blob/8c47b284a04af36952bd7e4cdd90063ee1e0a503/ProximityPrize/Benchmark/TargetLower.lean#L27-L56) defines the claim. A submission can be accepted without becoming the promoted checkout.

## Results

The competition listing contained 633 entries. The [accepted series](results.md) preserves every accepted record in that snapshot. For each, the public source revision supplied `score.txt` and `radius.txt`. The official score in centibits matched the integer in the source. These checks used exact arithmetic with n = 262,144.

1. Parse P/Q with positive denominator. Check 0 < P·n < 131,073·Q.
2. Calculate A = n − floor(n·P/Q). This is the ceiling of the agreement fraction times n.
3. Check (Q−P)^12800 · 2^B ≤ Q^12800. Raising both nonnegative terms to the hundredth power removes the fractional exponent.
4. Keep the competition status and promotion result as separate fields. Use the full submission ID and commit hash as identifiers.

The checks above do not replay the Lean proofs. [Reading a verification result](concepts/replay.md) explains the distinction. The [proof notes](submissions/README.md) cover selected revisions for their mathematical or verification techniques. Links use exact public revisions. Unaccepted attempts can suggest useful tests, but their claims carry no official score. Related submissions are editorial comparisons.

## Literature

Locations were checked against the linked primary documents and pinned Lean declarations. The PDF links identify the text used for theorem numbering. Mirror timestamps distinguish archive snapshots and need not equal the authors’ revision dates. Status describes what the source proves or states. It does not indicate independent reproduction of a paper or a new verification run of the benchmark. The bibliography contains 151 location-specific reading notes. Metadata and original summaries link out to the works. Rights in the papers, code and other source materials remain with their respective authors.

## Semantic links

The [graph](data/graph.jsonld) has a local JSON-LD context. Follow `skos:related` between concepts and `dct:source` to the reading notes. A note’s `schema:mainEntity` identifies the primary work or the proof revision. `prov:wasDerivedFrom` links a proof note to its Lean files. The graph distinguishes claimed and official centibits. The same concepts have human-readable backlinks in [the wiki](concepts/README.md).

## Portable identifiers

Both graph files use the SHA-256 digest of the actual page bytes. For example, prefix the content value in the [inventory](inventory.json) with `urn:rc:` to look up a note. The [typed graph](data/semantic-graph.jsonld) adds the relations recorded at the top of each page. The logical identifier groups versions, and each version gets its own content identifier. The [attribution guide](overview/02-attribution.md) explains why this graph does not decide who deserves dependency credit.

## Editions

The [collection contract](COMMONS.md) records sources, rights, validation and recovery. This reading branch uses descriptive filenames. The companion [Research Commons](https://github.com/research-common/research-commons/tree/next) collection has resource ID `e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6`. Its signed inventory maps filenames to SHA-256 digests. Signatures attest to the curated content under one dedicated key. They do not certify institutional identity, correctness of a proof, independent reproduction or priority.

For a stable citation, identify `wiki-016` and link to a page in that tag. For a correction, include the page, the source location and the replacement claim in [an issue](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/issues/new).
