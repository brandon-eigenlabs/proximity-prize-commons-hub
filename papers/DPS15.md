---
id: DPS15
title: Computing the Rank Profile Matrix
role: paper-note
status: verified
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: motivates
  target: leads/rank-sweep.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Computing the Rank Profile Matrix

**DPS15 · 2015 · ISSAC conference paper**

Jean-Guillaume Dumas, Clément Pernet, Ziad Sultan  
Proceedings of the 2015 ACM International Symposium on Symbolic and Algebraic Computation, pp. 149–156

[DOI 10.1145/2755996.2756682](https://doi.org/10.1145/2755996.2756682) · [arXiv 1501.05239v2](https://arxiv.org/abs/1501.05239v2)

## Why read it

Each grade q has many intervals indexed by u. Once both weight cuts become prefixes, counting pivots inside the resulting rectangles replaces a new elimination for each u.

## Where to look

**[Theorem 1 · PDF p. 3](https://arxiv.org/pdf/1501.05239v2#page=3)**  
Over a field, one uniquely determined sub-permutation matrix records the ranks of every leading rectangle.

**[Table 1 · PDF p. 11](https://arxiv.org/pdf/1501.05239v2#page=11)**  
The table separates pivot orders and permutations by which rank information survives elimination.

## Scope

The pivot pattern gives ranks. To certify a saving through the proof’s existing interface, supply kernel vectors and an independence check as well.

## Test to run

Sort rows by increasing weight, then reverse only the column order. Which threshold now selects a prefix?

## Connected concepts

[Rank profile matrices](../concepts/rank-profile.md)

## Research questions

- [Can ten blocks pay for nine fewer agreements?](../leads/rank-sweep.md)

## Text consulted

Page and theorem numbers refer to arXiv 1501.05239v2. The year follows the publication. The archive snapshot is `1501.05239v2`.

## Cite or inspect

`DPS15` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
