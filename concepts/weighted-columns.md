---
id: weighted-columns
title: Choosing independent columns of maximum weight
role: concept
status: verified
licence: NOASSERTION
cites:
- AK11
- Goem15
- JNSV16
- JNSV16P
submissions:
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- be03bbed-d82a-47f2-b06f-199d027593f5
relations:
- rel: motivates
  target: leads/pole-minors.md
- rel: cites
  target: papers/AK11.md
- rel: cites
  target: papers/Goem15.md
- rel: cites
  target: papers/JNSV16.md
- rel: cites
  target: papers/JNSV16P.md
- rel: derives-from
  target: papers/Goem15.md
- rel: derives-from
  target: papers/AK11.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Choosing independent columns of maximum weight

**When do the highest grades give a nonzero minor?**

Give every column of a full-row-rank matrix a weight. Sort the columns in descending order and keep each one that increases the rank. By the end of any weight class the kept columns span all the columns seen so far. No independent set can take more columns above that threshold. Thus the final basis has maximum total weight.

For a matrix whose nonzero entries are constants times a power of z, check whether each exponent can be written as a column weight minus a row weight. If it can, every determinant term in a given minor has the same exponent. Evaluating the matrix at one in the field detects which minors survive. No such conclusion follows for general polynomial matrices. The determinant of the one-entry matrix [z − 1] vanishes at one despite being nonzero as a polynomial.

Shifted row degrees and Popov form address a related problem. They specify which leading coefficients certify reducedness of a polynomial basis. The matrix of field elements used by the greedy algorithm is a different object. Establish the common exponent property first.

## Try this

A rank-three matrix has column weights 9, 8, 7 and 4. The first three columns span a plane and the fourth lies outside it. If the first two are independent, what is the maximum basis weight?

## Sources

- [Goem15](../papers/Goem15.md) · Matroid optimization
- [AK11](../papers/AK11.md) · A parametric approach to list decoding of Reed-Solomon codes using interpolation
- [JNSV16](../papers/JNSV16.md) · Computing minimal interpolation bases
- [JNSV16P](../papers/JNSV16P.md) · Fast Computation of Minimal Interpolation Bases in Popov Form for Arbitrary Shifts

## Competition examples

- [Extending the transition with a fixed low-height endpoint](../submissions/be03bbed.md) · Meganpark980320 · 69.79 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · validating · 69.87 claimed

## Research questions

- [Do the highest grades give a nonzero minor?](../leads/pole-minors.md)

## Related concepts

[Which way does a rank bound go?](rank.md) · [Interpolation and local rank](interpolation.md) · [Rank bounds from null vectors](nullspace.md) · [Covering the overhead intervals](heights.md)
