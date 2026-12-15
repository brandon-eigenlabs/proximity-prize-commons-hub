---
id: product-spaces
title: What is the rank of a product of two spaces?
role: concept
status: verified
licence: NOASSERTION
cites:
- BSZ17V
- BSZ18K
- EKL09
submissions: []
relations:
- rel: motivates
  target: leads/product-rank.md
- rel: cites
  target: papers/BSZ17V.md
- rel: cites
  target: papers/BSZ18K.md
- rel: cites
  target: papers/EKL09.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# What is the rank of a product of two spaces?

**When can a smaller field explain a loss of dimension?**

Take two nonzero finite-dimensional vector spaces A and B inside one extension field L of F. The product space is the F-linear span of all ab. It is the image of multiplication on the tensor product of A and B. For dimensions r and s, at most rs basis products are needed. Fixing a nonzero multiplier gives the elementary lower bound max(r,s).

The stabilizer H of the product space V consists of those elements x of L for which xV lies in V. It contains F. It is closed under addition and multiplication, and a nonzero x in H maps V injectively to itself. In finite dimension this action is onto, so the inverse also preserves V. Thus H is a field. Since V is an H-vector space, the degree of H over F divides the dimension of V over F. In a finite extension it also divides the ambient degree.

Linear Kneser gives a lower bound of r+s minus the dimension of H over F. The stabilizer can account for a deficit relative to r+s−1. If that deficit is positive, test all feasible stabilizer degrees before assuming independent products. In the other direction, an upper bound on a condition rank requires a separate inclusion or relation.

## Try this

Compare two binary planes in field extensions of degrees four and five. Test the largest possible stabilizer before using the sum of dimensions minus one.

## Sources

- [EKL09](../papers/EKL09.md) · On the product of vector spaces in a commutative field extension
- [BSZ18K](../papers/BSZ18K.md) · Revisiting Kneser’s Theorem for Field Extensions
- [BSZ17V](../papers/BSZ17V.md) · An analogue of Vosper’s theorem for extension fields

## Research questions

- [How many independent products can two planes give?](../leads/product-rank.md)

## Related concepts

[Which way does a rank bound go?](rank.md) · [Interpolation and local rank](interpolation.md) · [What transfers to this instance?](scope.md) · [Rank over a fixed field](fixed-field.md)
