---
id: resultant
title: How many roots does a resultant count?
role: concept
status: verified
licence: NOASSERTION
cites:
- LN25
- PS08
submissions: []
relations:
- rel: motivates
  target: leads/determinant-order.md
- rel: cites
  target: papers/LN25.md
- rel: cites
  target: papers/PS08.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# How many roots does a resultant count?

**What can be read from a singular Sylvester matrix?**

Regard two polynomials in x and t as polynomials in x with coefficients in the parameter t. The Sylvester matrix records the coefficients of their shifted multiples. Its determinant is the resultant, up to the choice of row order. A common root after specialization makes the determinant vanish. The converse needs care when both leading coefficients vanish.

At a fixed parameter, the nullity measures the rank drop. For a nonzero determinant, each independent lost row forces a factor of the local parameter in the determinant. A single contact can account for several factors. A finite root count, a rank drop and an order of vanishing can therefore give different answers.

For a projection argument, list the fibre objects whose number is needed. A bound on finite roots becomes a bound on labels only after controlling how many labels can map to each root. If two equations have a common component, isolate its contribution before applying the resultant argument.

## Try this

Compute the three examples at t = 0 with degrees fixed before specialization. Check which root would disappear on passing to an affine chart.

## Sources

- [LN25](../papers/LN25.md) · The Smith form of Sylvester and Bézout matrices for zero-dimensional ideals
- [PS08](../papers/PS08.md) · A refinement of the Bernštein–Kušnirenko estimate

## Research questions

- [What does a double root of the resultant buy?](../leads/determinant-order.md)

## Related concepts

[Mixed volume and coordinate boundaries](mixed.md) · [Projection, slopes and seed degrees](geometry.md) · [Which way does a rank bound go?](rank.md) · [Multiplicity and common factors](multiplicity.md) · [When a root fixes a derivative](separability.md) · [Jet coordinates and implicit derivatives](jet-coordinates.md)
