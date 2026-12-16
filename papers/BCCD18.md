---
id: BCCD18
title: Fast Coefficient Computation for Algebraic Power Series in Positive Characteristic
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

# Fast Coefficient Computation for Algebraic Power Series in Positive Characteristic

**BCCD18 · 2018 · Preprint edition**

Alin Bostan, Xavier Caruso, Gilles Christol, Philippe Dumas  
arXiv, 1806.06543v1

[arXiv 1806.06543v1](https://arxiv.org/abs/1806.06543v1) · [arXiv 1806.06543v1 PDF](https://arxiv.org/pdf/1806.06543v1)

## Why read it

A bounded numerator space is stable under the section operators after division by a fixed partial derivative. The paper also gives a finite test for identifying such a numerator from its series.

## Where to look

**[Problem statement, p. 1](https://arxiv.org/pdf/1806.06543v1#page=1)**  
The equation is irreducible and separable over a rational function field over a perfect field of positive characteristic.

**[Theorem 2.2, p. 4](https://arxiv.org/pdf/1806.06543v1#page=4)**  
Taking a section preserves the space of fractions with denominator the y-derivative and numerator degrees below h in t and d in y, modulo the equation.

**[Lemma 3.3, p. 9](https://arxiv.org/pdf/1806.06543v1#page=9)**  
An order of vanishing of at least 2dh forces the bounded numerator to vanish. The resultant has degree at most d(h − 1) + h(d − 1).

**[Theorem 3.4, p. 9](https://arxiv.org/pdf/1806.06543v1#page=9)**  
The coefficient algorithm uses initial data specifying the branch and increases precision with Hensel lifting.

## Scope

One needs an irreducible, separable algebraic equation, a branch and sufficient initial coefficients. A differential equation in four coordinates alone does not supply a useful bidegree for that equation.

## Test to run

Compare the precision 2dh with the Taylor length in the accepted proof. Which bidegrees leave room for identification?

## Connected concepts

[Jet coordinates and implicit derivatives](../concepts/jet-coordinates.md)

## Research questions

- [Can a shorter jet remove seven powers of the separant?](../leads/short-jet.md)

## Text consulted

Page numbers refer to the specified arXiv version.

The cited PDF has SHA-256 `3047dc62aebba5af2ab25d387a688f7311a1bbe19dfb86cfa4be4242f6a2b63d`. The archive snapshot is `arXiv:1806.06543v1`.

## Cite or inspect

`BCCD18` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
