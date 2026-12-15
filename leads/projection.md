---
id: projection
title: Separate the two width reductions
role: lead
status: proof-obligation
licence: NOASSERTION
cites:
- ACFY25
- DKT26
- GGR11
- Jo26-IRS
- ark-transfer
submissions:
- 61206c71-82cd-45b9-92da-808fe3282bc1
- 951b57b7-c811-414f-bb32-66ed65af8790
- c9571cd8-300a-4b46-8c0b-49080dcbd00a
relations:
- rel: cites
  target: papers/ACFY25.md
- rel: cites
  target: papers/DKT26.md
- rel: cites
  target: papers/GGR11.md
- rel: cites
  target: papers/Jo26-IRS.md
- rel: cites
  target: papers/ark-transfer.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Separate the two width reductions

**Proved reductions with finite checks remaining**

Reduce the affine-line MCA estimate to a single scalar code. Independently encode sixteen simultaneous list columns over a large enough extension or use a general interleaved-list bound.

## First test

Compare explicit candidate counts, including extension characteristic and coefficient independence. Avoid multiplying the MCA error by the width.

## What the numbers or hypotheses say

An efficient reading order is Jo for the seed equality, ArkLib for the concrete finite statement, then the list corollary of Dao, Kominers and Thaler. Keep track of two different fields. The bad seeds are from the challenge field, while a scalar encoding for the list may use a further extension.

A candidate list estimate can be rejected quickly if, after the extension-field substitution, it already exhausts the entire [integer budget](../concepts/budget.md).

## What a proof needs

Justify the scalar projection for every bad event and prove injectivity, the field assumptions and the common agreement set for the list encoding.

**When to stop.** Abandon a reduction that changes the random challenge or needs separate agreement sets for individual columns.

## Source trail

- [Jo26-IRS](../papers/Jo26-IRS.md) · Interleaving Stability for Mutual Correlated Agreement and Curve Decodability
- [ark-transfer](../papers/ark-transfer.md) · ArkLib — interleaving and Reed–Solomon controls
- [DKT26](../papers/DKT26.md) · Reed-Solomon Codes Beyond Johnson: Efficient Decoding and Smaller Cryptographic Proofs
- [ACFY25](../papers/ACFY25.md) · WHIR: Reed–Solomon Proximity Testing with Super-Fast Verification
- [GGR11](../papers/GGR11.md) · List Decoding Tensor Products and Interleaved Codes

## Compare these submissions

- [Paired lists and the same marked family](../submissions/951b57b7.md) · BitWonka · 69.69 bits · accepted
- [Two transition bands and one rank reserve](../submissions/c9571cd8.md) · SinatrasC · 69.72 bits · accepted
- [Joining the seed argument to a height-2,380 cutoff](../submissions/61206c71.md) · Mahmoud514 · failed · 69.81 claimed

## Concepts

[Two interleaving arguments](../concepts/interleaving.md) · [Bounding the doubled list](../concepts/lists.md) · [Mutual correlated agreement](../concepts/agreement.md)
