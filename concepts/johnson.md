---
id: johnson
title: The Johnson comparison
role: concept
status: verified
licence: NOASSERTION
cites:
- BCHKS25
- BCIKS20
- DKT26
- GS99
submissions: []
relations:
- rel: motivates
  target: leads/shortening.md
- rel: cites
  target: papers/BCHKS25.md
- rel: cites
  target: papers/BCIKS20.md
- rel: cites
  target: papers/DKT26.md
- rel: cites
  target: papers/GS99.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# The Johnson comparison

**Where does the classical calculation stop helping?**

At rate one half, the familiar agreement threshold √(1/2) gives a comparison exponent of 64 bits for 128 checks. Strict inequalities and finite list estimates matter at the endpoint. The fixed-length study reports 63.99 as a Johnson reference. It records 66.15 at 183,210 agreements after using more of the interpolation structure.

A lower agreement count means tolerating more errors. In the public 69.79 proof the minimum is 179,643. The comparison explains why a small analytic improvement must be translated into concrete integer margins.

## Try this

Track strict endpoints in both the list and MCA inequalities. In a residual subproblem compute the actual residual length and dimension before invoking the Johnson estimate.

## Sources

- [BCHKS25](../papers/BCHKS25.md) · On Proximity Gaps for Reed–Solomon Codes
- [DKT26](../papers/DKT26.md) · Reed-Solomon Codes Beyond Johnson: Efficient Decoding and Smaller Cryptographic Proofs
- [BCIKS20](../papers/BCIKS20.md) · Proximity Gaps for Reed-Solomon Codes
- [GS99](../papers/GS99.md) · Improved Decoding of Reed-Solomon and Algebraic-Geometry Codes

## Research questions

- [Pay for shortening before using it](../leads/shortening.md)

## Related concepts

[Shortening and restricted challenges](shortening.md) · [Bounding the doubled list](lists.md) · [Mutual correlated agreement](agreement.md)
