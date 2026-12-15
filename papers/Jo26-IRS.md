---
id: Jo26-IRS
title: Interleaving Stability for Mutual Correlated Agreement and Curve Decodability
role: paper-note
status: verified
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: motivates
  target: leads/integer-budget.md
- rel: motivates
  target: leads/projection.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Interleaving Stability for Mutual Correlated Agreement and Curve Decodability

**Jo26-IRS · 2026 · Result stated and proved in a preprint**

Sunghyeon Jo  
IACR Cryptology ePrint Archive, preprint

[ePrint 2026/891](https://eprint.iacr.org/2026/891) · [Archived PDF](https://opencryptology.org/2026/891/versions/20261114T033511Z.pdf)

## Why read it

Supports applying scalar MCA estimates directly to the benchmark without multiplying the error by eight.

## Where to look

**[Lemma 4.1 and Theorem 4.2, pp. 6–8](https://opencryptology.org/2026/891/versions/20261114T033511Z.pdf#page=6)**  
Linear combinations of the rows preserve bad seeds outside controlled proper subspaces, giving a finite-field transfer.

**[Theorem 4.4 and Corollaries 4.5–4.6](https://opencryptology.org/2026/891/versions/20261114T033511Z.pdf#page=9)**  
With at most field-size many seeds the transfer gives equality. For an interleaved RS code of total dimension k and width s, affine-line MCA reduces to the scalar code of dimension k/s.

## Scope

The invariant is MCA. The same assertion about worst-case list size does not follow from this theorem.

## Connected concepts

[Two interleaving arguments](../concepts/interleaving.md)

## Research questions

- [Balancing the certified errors](../leads/integer-budget.md)
- [Separate the two width reductions](../leads/projection.md)

## Text consulted

The cited PDF has SHA-256 `377a34016b7e813e64961a94a04b01571664c63ec1ccbd9802455f3c7822645a`. The archive snapshot is `20261114T033511Z`.

## Cite or inspect

`Jo26-IRS` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
