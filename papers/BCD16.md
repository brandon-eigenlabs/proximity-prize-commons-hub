---
id: BCD16
title: Fast Computation of the Nth Term of an Algebraic Series over a Finite Prime Field
role: paper-note
status: verified
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: motivates
  target: leads/short-jet.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Fast Computation of the Nth Term of an Algebraic Series over a Finite Prime Field

**BCD16 · 2016 · Preprint edition**

Alin Bostan, Gilles Christol, Philippe Dumas  
arXiv, 1602.00545v2

[arXiv 1602.00545v2](https://arxiv.org/abs/1602.00545v2) · [arXiv 1602.00545v2 PDF](https://arxiv.org/pdf/1602.00545v2)

## Why read it

For a branch specified by an algebraic equation with a simple root, a distant coefficient can be read by following the base-p digits of the index. Compare this representation with repeated differentiation of the jet equation.

## Where to look

**[Algorithm 3, p. 6](https://arxiv.org/pdf/1602.00545v2#page=6)**  
A diagonal representation gives matrices for section operators that read a coefficient using the digits of its index.

**[Theorem 8, p. 6](https://arxiv.org/pdf/1602.00545v2#page=6)**  
The precomputation for the displayed method has quadratic dependence on the characteristic up to logarithmic factors.

**[Theorem 11, p. 8](https://arxiv.org/pdf/1602.00545v2#page=8)**  
Using strips around the diagonal brings the characteristic dependence of precomputation down to linear up to logarithmic factors.

## Scope

The simple-root hypothesis must hold at the chosen base point. Even precomputation linear in the characteristic can be expensive at p = 2,130,706,433. The benchmark also needs a degree certificate.

## Test to run

At index 133,672, how many digits are needed in this characteristic? What data would have to be computed before the first digit?

## Connected concepts

[Jet coordinates and implicit derivatives](../concepts/jet-coordinates.md)

## Research questions

- [Can a shorter jet remove seven powers of the separant?](../leads/short-jet.md)

## Text consulted

Page numbers refer to the specified arXiv version.

The cited PDF has SHA-256 `f198bec8ff4c733124d71dd566ea787bf234766dd45aedf384b5573c21e45943`. The archive snapshot is `arXiv:1602.00545v2`.

## Cite or inspect

`BCD16` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
