---
id: comparison
title: "From 69.79 to 69.80"
role: guide
---

[Home](README.md) · [Concepts](concepts/README.md) · [Bibliography](papers/README.md) · [Proof notes](submissions/README.md) · [Results](results.md) · [Open questions](leads/README.md) · [Methods](methods.md)

# From 69.79 to 69.80

## The same centibit can hide different arguments

The public listing recorded [tianhanz’s 69.80 result](submissions/c749f0dd.md) as accepted at 09:00:55 UTC on December 15, 2026. Its promotion status in this snapshot is **promoted**. Compare it with [Meganpark980320’s 69.79 proof](submissions/be03bbed.md). Both use the same protected profile. Neither the fraction nor the proof decomposition is shared.

| Record | P/Q | Agreement fraction | Required positions | Starts of positive overhead cases |
| --- | --- | --- | --- | --- |
| [69.79](worked.md) | 1,843/5,856 | 4,013/5,856 | 179,643 | 1 · 2,345 · 2,449 · 2,601 · 2,754 |
| [69.80](https://github.com/proximity-prize/proximity-prize/blob/abfd53ebf9d686e3ec83832a383f3244ceb4244a/ProximityPrize/SubmissionLower/Solution.lean#L6-L15) | 305/969 | 664/969 | 179,633 | 1 · 2,416 · 2,734 · 33,600 |

The change in the agreement ceiling is ten positions. [The threshold calculation](targets.md) shows that this is the smallest possible change. It does not measure the difficulty of improving the count.

## Trace the 69.80 argument

1. The [main theorem](https://github.com/proximity-prize/proximity-prize/blob/abfd53ebf9d686e3ec83832a383f3244ceb4244a/ProximityPrize/SubmissionLower/Solution.lean#L6-L15) chooses endpoints 2,415 and 2,733. The [joining lemma](https://github.com/proximity-prize/proximity-prize/blob/abfd53ebf9d686e3ec83832a383f3244ceb4244a/ProximityPrize/SubmissionLower/Join80.lean#L12-L24) takes three window bounds and adds a terminal argument beginning at 33,600. The code also contains a different convenience theorem below it. Read the declaration used by the candidate.
2. The [four-jet construction](https://github.com/proximity-prize/proximity-prize/blob/abfd53ebf9d686e3ec83832a383f3244ceb4244a/ProximityPrize/SubmissionLower/Port79_21Bank.lean#L32-L63) imposes contact of order 24,000 on its interpolation space. A [dimension argument](https://github.com/proximity-prize/proximity-prize/blob/abfd53ebf9d686e3ec83832a383f3244ceb4244a/ProximityPrize/SubmissionLower/Port79_21Loss.lean#L69-L91) obtains a nonzero element at point layer 413 from a separate inequality on consecutive dimension losses. Contact multiplicity and point order enter at different steps.
3. In the [paired estimate](https://github.com/proximity-prize/proximity-prize/blob/abfd53ebf9d686e3ec83832a383f3244ceb4244a/ProximityPrize/SubmissionLower/Merge03Price.lean#L146-L197) compare the contributions from points on and off the retained pieces. A change to the interpolation space must pass through both terms before it can improve the final count.

The three numerical bounds supplied to the joining lemma are 273,208,252,972,435,579, 274,168,767,830,948,827 and 231,539,364,085,623,242. They apply in different intervals. The proof separately verifies the fee at each starting height.

## Comparisons worth running

| Question | Public revisions | What to hold fixed |
| --- | --- | --- |
| Can several transitions be merged? | [ECUsam](submissions/6230653b.md) and [Meganpark980320](submissions/be03bbed.md) | Compare the same 69.79 target and inspect the coverage of 2,345–2,448. |
| Which layers can reuse an older certificate? | [Mahmoud514](submissions/d3c18418.md) and [SinatrasC](submissions/18a870ff.md) | Trace the next required dimension through the call sites. A reused table can have a different downstream requirement. |
| Does separate accounting save enough to justify another interval? | [Weighted estimates](submissions/597caa19.md) and [shorter transitions](submissions/4c648bf4.md) | At the same proposed 69.82 target, count rescued factors, replayed profiles and the resulting upper bound. |
| Which changes affect replay time? | [Frontier comparisons](submissions/d48e9844.md), [ordered tests](submissions/c76a4242.md) and [quadratic checks](submissions/582e3790.md) | Fix the theorem, hardware, toolchain and cache state. Compare elaboration and kernel time separately. |

A comparison here is a suggestion for investigating the sources. The [status of each submission](submissions/README.md) is reported separately. No claimed speedup is inferred from source layout alone.
