---
id: mathlib-deriv
title: Differentiating polynomial evaluations in Mathlib
role: paper-note
status: verified
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: motivates
  target: leads/short-jet.md
- rel: motivates
  target: leads/slope-test.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Differentiating polynomial evaluations in Mathlib

**mathlib-deriv · 2026 · Pinned Lean source**

Mathlib contributors  
Mathlib/RingTheory/Derivation/MapCoeffs.lean

[MapCoeffs.lean](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/RingTheory/Derivation/MapCoeffs.lean)

## Why read it

These declarations let a Lean proof keep its coefficient derivative and its formal polynomial derivative distinct. The resulting chain rule still works before any division.

## Where to look

**[Differential.deriv_aeval_eq](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/RingTheory/Derivation/MapCoeffs.lean#L127-L131)**  
The derivative of an evaluated polynomial is the sum of the coefficient contribution and the variable contribution.

**[Differential.deriv_aeval_eq_implicitDeriv](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/RingTheory/Derivation/MapCoeffs.lean#L151-L153)**  
If the variable satisfies the stated first-order equation, evaluation carries the polynomial derivation to the ambient derivation.

**[Differential.algHom_deriv](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/RingTheory/Derivation/MapCoeffs.lean#L158-L171)**  
An injective algebra map commutes with differentiation on separable elements under the declared differential algebra and domain hypotheses.

## Scope

Using the chain rule requires compatible differential structures. The library does not choose which seed variables the application holds constant.

## Test to run

Evaluate Y² − t using the declaration at line 127. Check which summand would disappear if the coefficient field had the zero derivation.

## Connected concepts

[When a root fixes a derivative](../concepts/separability.md) · [Jet coordinates and implicit derivatives](../concepts/jet-coordinates.md)

## Research questions

- [When does one ordinate determine a slope?](../leads/slope-test.md)
- [Can a shorter jet remove seven powers of the separant?](../leads/short-jet.md)

## Text consulted

This is the Mathlib revision in the benchmark checkout. The commit is dated 16 November 2026. The archive snapshot is `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`.

## Cite or inspect

`mathlib-deriv` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
