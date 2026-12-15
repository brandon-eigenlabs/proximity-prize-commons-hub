---
id: shortening
title: Shortening and restricted challenges
role: concept
status: verified
licence: NOASSERTION
cites:
- BCHKS25
- Cho26
- Jo26-shortening
submissions: []
relations:
- rel: motivates
  target: leads/shortening.md
- rel: cites
  target: papers/BCHKS25.md
- rel: cites
  target: papers/Cho26.md
- rel: cites
  target: papers/Jo26-shortening.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Shortening and restricted challenges

**Can a small residual case return to a known regime?**

Shortening fixes some evaluations and passes to a smaller decoding problem. The new rate may put the surviving case within a Johnson estimate. There is also a counting cost for choices of fixed coordinates or restricted challenge sets. That cost can overwhelm the gain.

Separate arguments for sparse pairs and pairs that stay far column by column can avoid charging mutually exclusive obstructions at once. The useful finite question is how many challenge scalars each residual branch consumes.

## Try this

Tabulate length, dimension, agreement, number of choices and the exceptional count for each possible shortening. Discard a route as soon as its choice factor alone exceeds the remaining allowance.

## Sources

- [Jo26-shortening](../papers/Jo26-shortening.md) · Reed–Solomon Mutual Correlated Agreement Beyond the Johnson Radius
- [Cho26](../papers/Cho26.md) · Shortening Bounds for Reed-Solomon MCA
- [BCHKS25](../papers/BCHKS25.md) · On Proximity Gaps for Reed–Solomon Codes

## Research questions

- [Pay for shortening before using it](../leads/shortening.md)

## Related concepts

[The Johnson comparison](johnson.md) · [Mutual correlated agreement](agreement.md) · [One budget for two errors](budget.md)
