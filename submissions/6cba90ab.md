[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Two restrictions on exceptional factors

gunjoh001 · 2026-12-15 UTC  
Accepted · **69.83 bits official**  
Radius `108/343` · 179,604 agreements · Promoted

The statement uses radius 108/343 and 179,604 agreements. Its four height ranges are 1–2,380, 2,381–2,489, 2,490–2,841 and 2,842–34,007. The name through2415 survives in the first branch even though the current endpoint is 2,380.

In Finish14Window the contact order is 12,645. Finish14Joint records separate bounds of 324 on total degree and 101 on weighted degree. JointExclusion gives two constraints on a product of exceptional factors. Its total jet degree times its seed degree is at most 136, and twice its jet index plus one, multiplied by the same seed degree, is at most 87.

## What to try

Trace which factor products can simultaneously approach both bounds. For each admissible seed degree, compare the surviving coefficient positions with the joint count in Link09Pole. A change of variables that exposes divisibility can also move terms across the original degree boundary. Test that step on the small translation example first.

## Concepts

[Covering the overhead intervals](../concepts/heights.md) · [Multiplicity and common factors](../concepts/multiplicity.md) · [Interpolation and local rank](../concepts/interpolation.md) · [Projection, slopes and seed degrees](../concepts/geometry.md) · [Polynomial translation in interpolation](../concepts/shift.md) · [Mixed volume and coordinate boundaries](../concepts/mixed.md)

## Related proofs and attempts

- [Quadratic maxima and scheduling large imports](582e3790.md) · Mahmoud514 · 69.82 bits · accepted
- [One four-jet source and a mixed-volume estimate](c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Frontier comparisons and early termination](c76a4242.md) · RKursatV · 69.82 bits · accepted
- [Common-divisor tests on the two seed coordinates](77f6590e.md) · RKursatV · failed · 69.81 claimed
- [Which Taylor coefficients can be read directly?](01382a78.md) · patternrecognition9-del · validating · 69.84 claimed
- [What changed between two 69.85 attempts?](5b6723c7.md) · gunjoh001 · validating · 69.85 claimed
- [Moving the first height boundary to 2,418](ea8ee432.md) · gunjoh001 · failed · 69.85 claimed

## Literature for comparison

- [KV03](../papers/KV03.md) · Algebraic Soft-Decision Decoding of Reed–Solomon Codes
- [benchmark](../papers/benchmark.md) · Proximity Prize — IRS reduction threshold
- [GS99](../papers/GS99.md) · Improved Decoding of Reed-Solomon and Algebraic-Geometry Codes
- [DKT26](../papers/DKT26.md) · Reed-Solomon Codes Beyond Johnson: Efficient Decoding and Smaller Cryptographic Proofs
- [Jer26](../papers/Jer26.md) · Algorithmic List Decoding at Capacity and Optimal Proximity Gaps for Reed–Solomon Codes
- [KMV11](../papers/KMV11.md) · The Re-Encoding Transformation in Algebraic List-Decoding of Reed–Solomon Codes
- [NZ14](../papers/NZ14.md) · Multi-trial Guruswami–Sudan decoding for generalised Reed–Solomon codes
- [Roj99](../papers/Roj99.md) · Toric intersection theory for affine root counting
- [PS08](../papers/PS08.md) · A refinement of the Bernštein–Kušnirenko estimate

## Research questions

- [Charge attainable degrees together](../leads/degree-support.md)
- [How many double zeros fit in nine points?](../leads/fibre-count.md)
- [What does a change of coordinates cost?](../leads/shift.md)
- [When is a torus count enough?](../leads/boundary.md)
- [How many triples survive both degree tests?](../leads/joint-caps.md)
- [How much do two excluded regions overlap?](../leads/two-boxes.md)

## Read the source

[Submission directory](https://github.com/proximity-prize/proximity-prize/tree/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower) at `9c7c362a582c7106bd85640fba438f18586a3d84`  
Submission `6cba90ab-6219-4de3-80af-2e03c43cd7a6`

- [Solution.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/Solution.lean)
- [Band78A1_Count.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/Band78A1_Count.lean)
- [Finish14Joint.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/Finish14Joint.lean)
- [Finish14Window.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/Finish14Window.lean)
- [GradKernel.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/GradKernel.lean)
- [GradSum.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/GradSum.lean)
- [Height2415.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/Height2415.lean)
- [JointExclusion.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/JointExclusion.lean)
- [Link08Window.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/Link08Window.lean)
- [Link09Pole.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/Link09Pole.lean)
- [Link09Rank24.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/Link09Rank24.lean)
- [R6966ProofPadeRank.lean](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/R6966ProofPadeRank.lean)

The headings and comparisons are editorial. A related link points to a useful comparison and does not establish authorship or a dependency.
