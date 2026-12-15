---
id: rounding
title: Radius, agreement and the score
role: concept
status: verified
licence: NOASSERTION
cites:
- DKT26
- ark-irs
- benchmark
submissions:
- be03bbed-d82a-47f2-b06f-199d027593f5
relations:
- rel: motivates
  target: leads/integer-budget.md
- rel: cites
  target: papers/DKT26.md
- rel: cites
  target: papers/ark-irs.md
- rel: cites
  target: papers/benchmark.md
- rel: bounds
  target: overview/00-contract-and-thresholds.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Radius, agreement and the score

**Why can two radii have the same agreement count?**

At radius P/Q the required number of agreements is A = ⌈262144·(Q−P)/Q⌉. For a fixed A the radius lies in [1−A/262144, 1−(A−1)/262144). The last endpoint belongs to the next cell. Integer counting arguments usually depend on A. The spot-check score depends on the exact fraction.

For a requested centibit value B the score test can be performed entirely with integers. Compare (Q−P)¹²⁸⁰⁰ · 2ᴮ with Q¹²⁸⁰⁰. A larger score is harder. An exact score calculation alone says nothing about how many exceptional challenges must be counted.

## Try this

At the 69.79 record A is 179,643. Even moving to the open edge of that cell cannot certify 69.80. A score of 69.80 requires A ≤ 179,633. Recovering ten agreements is a useful first test for a proposed lemma.

## Worked examples

[Accepted records and exact radii](../results.md) · [Read the 69.79 proof](../worked.md) · [Centibit thresholds](../targets.md)

## Sources

- [benchmark](../papers/benchmark.md) · Proximity Prize — IRS reduction threshold
- [ark-irs](../papers/ark-irs.md) · ArkLib ToyProblem — IRS extractor and winning-set bounds
- [DKT26](../papers/DKT26.md) · Reed-Solomon Codes Beyond Johnson: Efficient Decoding and Smaller Cryptographic Proofs
- [69.79 solution and interval split](https://github.com/proximity-prize/proximity-prize/blob/3a002a1df96490e5f5429b11f9f104dddb0e3a29/ProximityPrize/SubmissionLower/Solution.lean#L25-L45) · [Budget constants](https://github.com/proximity-prize/proximity-prize/blob/3a002a1df96490e5f5429b11f9f104dddb0e3a29/ProximityPrize/SubmissionLower/MasterBridge6978.lean#L40-L60)

## Competition examples

- [Extending the transition with a fixed low-height endpoint](../submissions/be03bbed.md) · Meganpark980320 · 69.79 bits · accepted

## Research questions

- [Balancing the certified errors](../leads/integer-budget.md)

## Related concepts

[What the certificate proves](contract.md) · [One budget for two errors](budget.md) · [Covering the overhead intervals](heights.md)
