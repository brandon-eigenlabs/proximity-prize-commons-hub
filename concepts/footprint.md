---
id: footprint
title: Footprints and high-order zeros
role: concept
status: verified
licence: NOASSERTION
cites:
- BD18
- DKSS13
- GMP19
- GT17
submissions:
- 5b6723c7-88c1-4778-9a21-06d1214ccc01
- 78870eea-f2c7-46bf-990f-c2d7c9d44bfc
- c749f0dd-e9f6-4c22-922f-825cca413a4b
- efc37876-0811-4612-a92e-0e61e7988f02
relations:
- rel: motivates
  target: leads/fibre-count.md
- rel: motivates
  target: leads/two-boxes.md
- rel: cites
  target: papers/BD18.md
- rel: cites
  target: papers/DKSS13.md
- rel: cites
  target: papers/GMP19.md
- rel: cites
  target: papers/GT17.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Footprints and high-order zeros

**Can two polynomials with the same degree give different counts?**

Choose a monomial order. In a polynomial ideal, every monomial divisible by the leading monomial of a relation can be eliminated in favour of smaller terms. The monomials left outside the leading ideal form the *footprint*. A few known relations already give an upper bound on its size. Their excluded sets can overlap.

For a finite grid, one can encode the selected derivative tests by enlarging the ideal with products of the grid polynomials. The derivative orders should form a lower set. For example, asking for Hasse derivatives of orders (0, 0), (1, 0) and (0, 1) to vanish tests for a double zero. Requiring (2, 0) while omitting (1, 0) would leave a gap.

The footprint estimate and the row recursion answer related questions. A footprint concerns the space of residues. The recursion uses how orders can be distributed across the grid. [A nine-point example](../leads/fibre-count.md) shows when keeping the rows separate saves a point.

## Try this

Draw the allowed exponent pairs. Cross out all multiples of the first leading monomial. When adding another relation, count only the newly excluded points. Before using that drawing for a competition proof, justify that the evaluation or derivative conditions are the same at each point.

## Sources

- [GT17](../papers/GT17.md) · More results on the number of zeros of multiplicity at least r
- [GMP19](../papers/GMP19.md) · Bounding the Number of Common Zeros of Multivariate Polynomials and Their Consecutive Derivatives
- [DKSS13](../papers/DKSS13.md) · Extensions to the Method of Multiplicities, with Applications to Kakeya Sets and Mergers
- [BD18](../papers/BD18.md) · Generalized Hamming weights of affine Cartesian codes

## Competition examples

- [Hasse derivatives and intersection length](../submissions/78870eea.md) · GordoAR · 69.50 bits · accepted
- [Two auxiliary interpolation spaces at different seed degrees](../submissions/efc37876.md) · BitWonka · 69.66 bits · accepted
- [What changed between two 69.85 attempts?](../submissions/5b6723c7.md) · gunjoh001 · 69.85 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted

## Research questions

- [How many double zeros fit in nine points?](../leads/fibre-count.md)
- [How much do two excluded regions overlap?](../leads/two-boxes.md)

## Related concepts

[Multiplicity and common factors](multiplicity.md) · [Projection, slopes and seed degrees](geometry.md) · [Interpolation and local rank](interpolation.md) · [Mixed volume and coordinate boundaries](mixed.md) · [Which way does a rank bound go?](rank.md) · [Directional derivatives and rank](directions.md)
