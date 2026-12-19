---
id: rank
title: Which way does a rank bound go?
role: concept
status: verified
licence: NOASSERTION
cites:
- BD10
- FG15
- GK16
submissions:
- 3e5312a2-8066-449b-8f84-e982aba4a916
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 78870eea-f2c7-46bf-990f-c2d7c9d44bfc
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- be03bbed-d82a-47f2-b06f-199d027593f5
- c749f0dd-e9f6-4c22-922f-825cca413a4b
relations:
- rel: motivates
  target: leads/determinant-order.md
- rel: motivates
  target: leads/fixed-rank.md
- rel: motivates
  target: leads/folded.md
- rel: motivates
  target: leads/line-rank.md
- rel: motivates
  target: leads/pole-minors.md
- rel: motivates
  target: leads/product-rank.md
- rel: motivates
  target: leads/rank-sweep.md
- rel: motivates
  target: leads/residual-rank.md
- rel: motivates
  target: leads/scalar-blocks.md
- rel: cites
  target: papers/BD10.md
- rel: cites
  target: papers/FG15.md
- rel: cites
  target: papers/GK16.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Which way does a rank bound go?

**Do we need a kernel or a certificate of independence?**

Let L map polynomial coefficients to the list of conditions at some nodes. Its rank is the number of independent constraints. If the number of coefficients exceeds an upper bound on rank, the kernel contains a nonzero polynomial. A nonzero minor certifies a lower bound on rank. That is useful for ruling out a proposed saving, or for proving that a chosen family has no hidden redundancy.

**Ordinary derivatives.** Over a field of characteristic p the derivative of Xᵖ is zero. The ordinary Wronskian of 1 and Xᵖ therefore vanishes, although these formal polynomials are independent. The coefficient of Tᵖ in (X + T)ᵖ is 1. A Hasse derivative of order p finds that coefficient. A system limited to lower orders does not get the extra row for free.

**Multiplicative shifts.** A folded Wronskian uses evaluations at X, γX, γ²X and so on. Check the order of γ before applying the criterion. For example, at γ = −1 the columns from 1 and X² are dependent after evaluating at any pair X and −X. Over the field of seven elements the multiplier 3 has order six and separates those two columns at every nonzero seed.

**Specialization.** A formal determinant can be a nonzero polynomial and vanish at a particular seed. Count these failures over the actual domain. For rectangular matrices distinguish the number of exceptional seeds from the total number of lost dimensions. The [57-plane experiment](../leads/folded.md) computes both in a case where they agree.

## Try this

Write the map, its domain and codomain dimensions, and the inequality required by the next lemma. Then decide what a nonzero minor, a kernel vector or an exceptional seed would prove.

## Sources

- [BD10](../papers/BD10.md) · Wronskians and Linear Independence
- [GK16](../papers/GK16.md) · Explicit subspace designs
- [FG15](../papers/FG15.md) · Dimension Expanders via Rank Condensers

## Competition examples

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Hasse derivatives and intersection length](../submissions/78870eea.md) · GordoAR · 69.50 bits · accepted
- [Extending the transition with a fixed low-height endpoint](../submissions/be03bbed.md) · Meganpark980320 · 69.79 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Research questions

- [Which seeds lose rank?](../leads/folded.md)
- [What does a double root of the resultant buy?](../leads/determinant-order.md)
- [How many independent products can two planes give?](../leads/product-rank.md)
- [What does one division by a graph save?](../leads/residual-rank.md)
- [Which line coefficients add information?](../leads/line-rank.md)
- [Which field does an orbit test see?](../leads/fixed-rank.md)
- [Which blocks cover ten fewer agreements?](../leads/scalar-blocks.md)
- [Do the highest grades give a nonzero minor?](../leads/pole-minors.md)
- [Can ten blocks pay for nine fewer agreements?](../leads/rank-sweep.md)

## Related concepts

[Interpolation and local rank](interpolation.md) · [Multiplicity and common factors](multiplicity.md) · [Footprints and high-order zeros](footprint.md) · [What transfers to this instance?](scope.md) · [How many roots does a resultant count?](resultant.md) · [What is the rank of a product of two spaces?](product-spaces.md) · [What survives division by a graph?](residuals.md) · [Directional derivatives and rank](directions.md) · [Rank over a fixed field](fixed-field.md) · [Rank bounds from null vectors](nullspace.md) · [Choosing independent columns of maximum weight](weighted-columns.md) · [Rank profile matrices](rank-profile.md)
