---
id: JNSV16P
title: Fast Computation of Minimal Interpolation Bases in Popov Form for Arbitrary Shifts
role: paper-note
status: verified
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: motivates
  target: leads/pole-minors.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Fast Computation of Minimal Interpolation Bases in Popov Form for Arbitrary Shifts

**JNSV16P · 2016 · Preprint edition**

Claude-Pierre Jeannerod, Vincent Neiger, Éric Schost, Gilles Villard  
arXiv, 1602.00651v2

[arXiv 1602.00651v2](https://arxiv.org/abs/1602.00651v2) · [arXiv 1602.00651v2 PDF](https://arxiv.org/pdf/1602.00651v2)

## Why read it

A fixed tie rule and normalization give a reproducible choice of pivots when comparing interpolation bases.

## Where to look

**[Definitions 1.1 and 1.2, p. 2](https://arxiv.org/pdf/1602.00651v2#page=2)**  
The rightmost column achieving the shifted maximum gives the pivot. The normal form also constrains other entries in pivot columns.

**[Theorem 1.3, p. 2](https://arxiv.org/pdf/1602.00651v2#page=2)**  
The algorithm takes arbitrary shifts under the stated assumptions on the multiplication matrix.

## Scope

A canonical basis can simplify computation. A smaller dimension or debit still requires a separate estimate on the relevant space.

## Test to run

Take a row with two tied shifted degrees. Identify the pivot, then check the degree restriction in its column in the full matrix.

## Connected concepts

[Choosing independent columns of maximum weight](../concepts/weighted-columns.md)

## Research questions

- [Do the highest grades give a nonzero minor?](../leads/pole-minors.md)

## Text consulted

Page numbers refer to the specified arXiv version.

The cited PDF has SHA-256 `cb192780f0835c88512aa967cd6e8f5e5bca13fe2e1e5ad89899da88db72b0e3`. The archive snapshot is `arXiv:1602.00651v2`.

## Cite or inspect

`JNSV16P` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
