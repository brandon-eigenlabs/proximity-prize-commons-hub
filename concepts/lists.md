---
id: lists
title: Bounding the doubled list
role: concept
status: verified
licence: NOASSERTION
cites:
- ACFY25
- CS25
- DKT26
- GGR11
- Man26
- ark-irs
submissions:
- 61206c71-82cd-45b9-92da-808fe3282bc1
- 951b57b7-c811-414f-bb32-66ed65af8790
- c9571cd8-300a-4b46-8c0b-49080dcbd00a
relations:
- rel: motivates
  target: leads/projection.md
- rel: cites
  target: papers/ACFY25.md
- rel: cites
  target: papers/CS25.md
- rel: cites
  target: papers/DKT26.md
- rel: cites
  target: papers/GGR11.md
- rel: cites
  target: papers/Man26.md
- rel: cites
  target: papers/ark-irs.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Bounding the doubled list

**When is a scalar list estimate enough?**

The list term takes a maximum over received words. It counts codewords in a ball, regardless of how a decoder might find them. Two routes are available when their hypotheses hold. Pairwise agreement can bound the list directly in the Johnson regime. A suitable extension-field estimate can transfer a scalar bound to an interleaving outside that regime.

For this track the radius already exceeds the classical rate-one-half Johnson comparison. A proof can still exploit special structure of the code or a restricted subproblem. A generic decoder running fast on typical inputs does not bound this worst-case list.

## Try this

Trace the doubled alphabet through the Lean definition. If a proof starts with a random received word, locate the additional argument that makes its conclusion uniform.

## Sources

- [ark-irs](../papers/ark-irs.md) · ArkLib ToyProblem — IRS extractor and winning-set bounds
- [GGR11](../papers/GGR11.md) · List Decoding Tensor Products and Interleaved Codes
- [DKT26](../papers/DKT26.md) · Reed-Solomon Codes Beyond Johnson: Efficient Decoding and Smaller Cryptographic Proofs
- [ACFY25](../papers/ACFY25.md) · WHIR: Reed–Solomon Proximity Testing with Super-Fast Verification
- [CS25](../papers/CS25.md) · On Reed–Solomon Proximity Gaps Conjectures
- [Man26](../papers/Man26.md) · Mutual Correlated Agreement and List-Decoding: Improvements and Separations

## Competition examples

- [Paired lists and the same marked family](../submissions/951b57b7.md) · BitWonka · 69.69 bits · accepted
- [Two transition bands and one rank reserve](../submissions/c9571cd8.md) · SinatrasC · 69.72 bits · accepted
- [Joining the seed argument to a height-2,380 cutoff](../submissions/61206c71.md) · Mahmoud514 · failed · 69.81 claimed

## Research questions

- [Separate the two width reductions](../leads/projection.md)

## Related concepts

[Two interleaving arguments](interleaving.md) · [The Johnson comparison](johnson.md) · [Interpolation and local rank](interpolation.md) · [One budget for two errors](budget.md) · [Mutual correlated agreement](agreement.md)
