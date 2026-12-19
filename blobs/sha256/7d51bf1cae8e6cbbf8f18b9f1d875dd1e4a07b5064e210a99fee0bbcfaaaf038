---
id: rank-profile
title: Rank profile matrices
role: concept
status: verified
licence: NOASSERTION
cites:
- DKLP20
- DPS15
- DPS17
submissions:
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
relations:
- rel: motivates
  target: leads/rank-sweep.md
- rel: cites
  target: papers/DKLP20.md
- rel: cites
  target: papers/DPS15.md
- rel: cites
  target: papers/DPS17.md
- rel: derives-from
  target: papers/DPS15.md
- rel: derives-from
  target: papers/DPS17.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Rank profile matrices

**How can one elimination answer thousands of rectangle queries?**

For a matrix over a field, draw a dot at each pivot, keeping at most one per row and per column. A rank profile matrix puts its dots so that the top left i by j rectangle contains exactly the rank of the corresponding part of the original matrix. This determines every dot by taking the mixed first difference of the rectangle ranks.

The 2 by 2 identity and the 2 by 2 exchange matrix both have full rank. They have the same independent rows and columns. The upper left entry has rank one for the identity and zero for the exchange matrix. The two rank profile matrices therefore differ.

One construction scans rows in order and eliminates earlier pivot entries from left to right. Stop at the first surviving nonzero coordinate. Because each row combination uses only earlier rows, the same elimination is valid after truncating to any leading set of columns. Dot counts now answer all leading-rectangle queries.

The scalar system uses two weight thresholds. Sort the row weights in increasing order and column weights in decreasing order. Check the lower row cutoff before applying the rectangle rule. For the small grades where that test can remove an initial row, a separate triangular argument gives the rank.

## Try this

Take the two full-rank examples. How many dots does each have in the first row and first column separately, and how many in their intersection?

## Sources

- [DPS15](../papers/DPS15.md) · Computing the Rank Profile Matrix
- [DPS17](../papers/DPS17.md) · Fast Computation of the Rank Profile Matrix and the Generalized Bruhat Decomposition
- [DKLP20](../papers/DKLP20.md) · Elimination-based certificates for triangular equivalence and rank profiles

## Competition examples

- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Research questions

- [Can ten blocks pay for nine fewer agreements?](../leads/rank-sweep.md)

## Related concepts

[Which way does a rank bound go?](rank.md) · [Rank bounds from null vectors](nullspace.md) · [Interpolation and local rank](interpolation.md)
