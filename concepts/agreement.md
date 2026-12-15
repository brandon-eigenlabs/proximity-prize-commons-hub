---
id: agreement
title: Mutual correlated agreement
role: concept
status: verified
licence: NOASSERTION
cites:
- ABF26
- BCHKS25
- BCIKS20
- BKS18
- Hab25
- ark-transfer
submissions: []
relations:
- rel: motivates
  target: leads/projection.md
- rel: motivates
  target: leads/scoping.md
- rel: cites
  target: papers/ABF26.md
- rel: cites
  target: papers/BCHKS25.md
- rel: cites
  target: papers/BCIKS20.md
- rel: cites
  target: papers/BKS18.md
- rel: cites
  target: papers/Hab25.md
- rel: cites
  target: papers/ark-transfer.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Mutual correlated agreement

**What makes an affine-line challenge bad?**

Combine a pair of received words using a uniform field scalar. A decoding witness gives a large set of coordinates on which the combined word agrees with a codeword. Mutual correlated agreement (MCA) asks for a joint explanation of the original words on that witnessing set. Ordinary correlated agreement permits different quantifiers over the set.

A bad seed is an obstruction to this implication. The same seed may have many decoding witnesses. Counting witnesses indiscriminately may spend the budget several times on a single challenge.

## Try this

Write the quantifiers and retain the marked set through each projection. If a lemma changes the set, identify the separate step that restores it.

## Sources

- [ABF26](../papers/ABF26.md) · Open Problems in List Decoding and Correlated Agreement
- [ark-transfer](../papers/ark-transfer.md) · ArkLib — interleaving and Reed–Solomon controls
- [BCIKS20](../papers/BCIKS20.md) · Proximity Gaps for Reed-Solomon Codes
- [Hab25](../papers/Hab25.md) · A note on mutual correlated agreement for Reed-Solomon codes
- [BKS18](../papers/BKS18.md) · Worst-Case to Average Case Reductions for the Distance to a Code
- [BCHKS25](../papers/BCHKS25.md) · On Proximity Gaps for Reed–Solomon Codes

## Research questions

- [Separate the two width reductions](../leads/projection.md)
- [Test a transfer against the fixed profile](../leads/scoping.md)

## Related concepts

[Two interleaving arguments](interleaving.md) · [Bounding the doubled list](lists.md) · [Shortening and restricted challenges](shortening.md) · [What transfers to this instance?](scope.md) · [One budget for two errors](budget.md) · [The Johnson comparison](johnson.md)
