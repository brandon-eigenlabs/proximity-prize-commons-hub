---
id: BCGM25
title: All Polynomial Generators Preserve Distance with Mutual Correlated Agreement
role: paper-note
status: verified
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: motivates
  target: concepts/scope.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# All Polynomial Generators Preserve Distance with Mutual Correlated Agreement

**BCGM25 · 2026 · Published theorem**

Sarah Bordage, Alessandro Chiesa, Ziyi Guan, Ignacio Manzur  
CCC 2026, LIPIcs 383, Article 24, full version on IACR ePrint 2025/2051

[ePrint 2025/2051](https://eprint.iacr.org/2025/2051) · [DOI 10.4230/LIPIcs.CCC.2026.24](https://doi.org/10.4230/LIPIcs.CCC.2026.24) · [Archived PDF](https://opencryptology.org/2025/2051/versions/20260915T125246Z.pdf)

## Why read it

A single uniform challenge combining two words is the degree-one specialization. The general statement helps audit which parameter-space transformations preserve the required witness.

## Where to look

**[Lemma 3.22](https://opencryptology.org/2025/2051/versions/20260915T125246Z.pdf#page=21)**  
Shows how a generator guarantee for MCA yields a corresponding correlated-agreement guarantee.

**[Theorem 8.2 and Corollary 8.4](https://opencryptology.org/2025/2051/versions/20260915T125246Z.pdf#page=37)**  
Gives polynomial-generator MCA estimates and specializes to affine spaces.

**[Theorem 9.2](https://opencryptology.org/2025/2051/versions/20260915T125246Z.pdf#page=40)**  
The Reed–Solomon estimate sums the bounds for the degrees in individual seed variables.

## Scope

A larger generator family or an extra sampled variable changes the error calculation. Recheck the specialized seed distribution.

## Connected concepts

[What transfers to this instance?](../concepts/scope.md)

## Text consulted

The cited PDF has SHA-256 `23519c2d5d6541ee53e635b10c22d5f5964301b79a853d9394da267062e520a6`. The archive snapshot is `20260915T125246Z`.

## Cite or inspect

`BCGM25` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
