---
id: budget
title: One budget for two errors
role: concept
status: verified
licence: NOASSERTION
cites:
- ABF26
- DKT26
- ark-irs
- benchmark
submissions:
- 01382a78-ddad-4a13-bb42-db685f3a572c
- 3ce55748-4ef8-495d-9ea9-4e0a0a980b3e
- 4c648bf4-da57-4806-a1fd-ad1c8ca1b6c8
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 61206c71-82cd-45b9-92da-808fe3282bc1
- 6230653b-cf38-4380-8daf-b2e7c9b81b8f
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- 951b57b7-c811-414f-bb32-66ed65af8790
- be03bbed-d82a-47f2-b06f-199d027593f5
- c9571cd8-300a-4b46-8c0b-49080dcbd00a
- d7cb7c38-cfc1-4e5e-9208-9cb511d43075
- ea8ee432-4524-45f7-b282-d931cf514264
relations:
- rel: motivates
  target: leads/integer-budget.md
- rel: motivates
  target: leads/scalar-blocks.md
- rel: cites
  target: papers/ABF26.md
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

# One budget for two errors

**Which quantity has to be saved?**

Write q = 2130706433⁶. For each input pair, count the bad affine-line challenges by E. Bound the largest list for the doubled code by L. The certified error is bounded by (E+L)/q. Integer estimates suffice when E+L ≤ ⌊q/2¹²⁸⌋ = 274,980,728,111,395,087.

In the accepted 69.79 proof the list reservation is 74,222,142,547,080. It leaves 274,906,505,968,848,007 for the MCA estimate. A reduction in one summand translates into room for the other at the same radius. A radius change also changes both counting problems.

## Try this

Recompute the sum before spending a gain on a difficult height interval. Anchor exceptions and earlier rank reductions can already have consumed part of the MCA allowance.

## Worked examples

[Read the 69.79 proof](../worked.md) · [Centibit thresholds](../targets.md)

## Sources

- [ABF26](../papers/ABF26.md) · Open Problems in List Decoding and Correlated Agreement
- [ark-irs](../papers/ark-irs.md) · ArkLib ToyProblem — IRS extractor and winning-set bounds
- [benchmark](../papers/benchmark.md) · Proximity Prize — IRS reduction threshold
- [DKT26](../papers/DKT26.md) · Reed-Solomon Codes Beyond Johnson: Efficient Decoding and Smaller Cryptographic Proofs
- [69.79 solution and interval split](https://github.com/proximity-prize/proximity-prize/blob/3a002a1df96490e5f5429b11f9f104dddb0e3a29/ProximityPrize/SubmissionLower/Solution.lean#L25-L45) · [Budget constants](https://github.com/proximity-prize/proximity-prize/blob/3a002a1df96490e5f5429b11f9f104dddb0e3a29/ProximityPrize/SubmissionLower/MasterBridge6978.lean#L40-L60)

## Competition examples

- [Paired lists and the same marked family](../submissions/951b57b7.md) · BitWonka · 69.69 bits · accepted
- [Two transition bands and one rank reserve](../submissions/c9571cd8.md) · SinatrasC · 69.72 bits · accepted
- [Grouping factors by their first cut](../submissions/3ce55748.md) · using-system · 69.73 bits · accepted
- [Extending the transition with a fixed low-height endpoint](../submissions/be03bbed.md) · Meganpark980320 · 69.79 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Joining the seed argument to a height-2,380 cutoff](../submissions/61206c71.md) · Mahmoud514 · failed · 69.81 claimed
- [Four transitions before the merged 69.79 proof](../submissions/6230653b.md) · ECUsam · failed · 69.79 claimed
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [Comparing short and long transition windows](../submissions/4c648bf4.md) · RKursatV · failed · 69.82 claimed
- [Which Taylor coefficients can be read directly?](../submissions/01382a78.md) · patternrecognition9-del · rejected · 69.84 claimed
- [Moving the first height boundary to 2,418](../submissions/ea8ee432.md) · gunjoh001 · failed · 69.85 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed
- [When can the pole degree exceed the overhead?](../submissions/d7cb7c38.md) · patternrecognition9-del · rejected · 69.87 claimed

## Research questions

- [Balancing the certified errors](../leads/integer-budget.md)
- [Which blocks cover ten fewer agreements?](../leads/scalar-blocks.md)

## Related concepts

[Mutual correlated agreement](agreement.md) · [Bounding the doubled list](lists.md) · [Covering the overhead intervals](heights.md) · [Radius, agreement and the score](rounding.md) · [What the certificate proves](contract.md) · [Two interleaving arguments](interleaving.md) · [Shortening and restricted challenges](shortening.md) · [Reading a verification result](replay.md)
