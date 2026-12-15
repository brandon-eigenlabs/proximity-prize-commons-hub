---
id: interleaving
title: Two interleaving arguments
role: concept
status: verified
licence: NOASSERTION
cites:
- ACFY25
- DG25-IRS
- DKT26
- GGR11
- Jo26-IRS
- ark-irs
- ark-transfer
submissions: []
relations:
- rel: motivates
  target: leads/projection.md
- rel: cites
  target: papers/ACFY25.md
- rel: cites
  target: papers/DG25-IRS.md
- rel: cites
  target: papers/DKT26.md
- rel: cites
  target: papers/GGR11.md
- rel: cites
  target: papers/Jo26-IRS.md
- rel: cites
  target: papers/ark-irs.md
- rel: cites
  target: papers/ark-transfer.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Two interleaving arguments

**Why do widths eight and sixteen both appear?**

For affine-line MCA, there are as many seeds as elements of the challenge field. The finite-seed projection theorem lets one work with the scalar rate-one-half code. The width does not multiply this error. For a list, however, the reduction stacks two instances of width eight. ArkLib writes that alphabet as Fin 2 → Fin 8 → Field.

Diamond and Gruen’s Theorem 3.1 preserves an affine-line count through interleaving inside the unique-decoding radius. Here that ends at 65,536 errors. The 69.80 example allows 82,511, so the hypotheses of the transfer matter.

A list-transfer theorem may encode the columns in a larger extension. A scalar list bound over the wrong field need not supply that theorem's hypothesis. Match the field, radius and number of coordinates before combining results.

## Try this

Read Jo’s Corollary 4.6 beside Dao–Kominers–Thaler’s Corollary 6.4. Mark which one changes the list field and which controls the challenge distribution.

## Sources

- [Jo26-IRS](../papers/Jo26-IRS.md) · Interleaving Stability for Mutual Correlated Agreement and Curve Decodability
- [DKT26](../papers/DKT26.md) · Reed-Solomon Codes Beyond Johnson: Efficient Decoding and Smaller Cryptographic Proofs
- [ark-irs](../papers/ark-irs.md) · ArkLib ToyProblem — IRS extractor and winning-set bounds
- [ark-transfer](../papers/ark-transfer.md) · ArkLib — interleaving and Reed–Solomon controls
- [GGR11](../papers/GGR11.md) · List Decoding Tensor Products and Interleaved Codes
- [ACFY25](../papers/ACFY25.md) · WHIR: Reed–Solomon Proximity Testing with Super-Fast Verification
- [DG25-IRS](../papers/DG25-IRS.md) · Proximity Gaps in Interleaved Codes

## Research questions

- [Separate the two width reductions](../leads/projection.md)

## Related concepts

[The KoalaBear instance](profile.md) · [Mutual correlated agreement](agreement.md) · [Bounding the doubled list](lists.md) · [One budget for two errors](budget.md)
