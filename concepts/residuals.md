---
id: residuals
title: What survives division by a graph?
role: concept
status: verified
licence: NOASSERTION
cites:
- CHT11
- KMV11
- LO08
submissions:
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
relations:
- rel: motivates
  target: leads/residual-rank.md
- rel: cites
  target: papers/CHT11.md
- rel: cites
  target: papers/KMV11.md
- rel: cites
  target: papers/LO08.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# What survives division by a graph?

**When should a point keep its original multiplicity?**

Suppose a polynomial F has a zero of order at least m at a point P. In local coordinates this means that all translated terms of total degree below m vanish. Such a condition is often represented by a fat point. If F = GQ, the first nonzero homogeneous parts of G and Q multiply to a nonzero polynomial over a field. Hence their orders add. At a simple point of G the quotient Q must still vanish to order at least m−1. At a point missed by G, its order must still be at least m.

Only elements in the kernel of restriction to the graph can be divided this way. Bound the dimension of the restriction image separately. Rank and nullity then give the cost of both parts. After each division, update the allowed monomials as well as the orders.

In projective language the corresponding residual ideal is a colon ideal. If the divisor has a singularity at a point, check its local order before lowering the required order there. A product of divisors may lower the same point more than once.

## Try this

Track the ordinate degree and total degree after division by Y − X². Compare the remaining conditions at points where Y equals X² and where it differs by one.

## Sources

- [CHT11](../papers/CHT11.md) · Combinatorial bounds on Hilbert functions of fat points in projective space
- [LO08](../papers/LO08.md) · List decoding of Reed–Solomon codes from a Gröbner basis perspective
- [KMV11](../papers/KMV11.md) · The Re-Encoding Transformation in Algebraic List-Decoding of Reed–Solomon Codes

## Competition examples

- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · validating · 69.86 claimed

## Research questions

- [What does one division by a graph save?](../leads/residual-rank.md)

## Related concepts

[Multiplicity and common factors](multiplicity.md) · [Interpolation and local rank](interpolation.md) · [Which way does a rank bound go?](rank.md) · [Polynomial translation in interpolation](shift.md) · [Projection, slopes and seed degrees](geometry.md)
