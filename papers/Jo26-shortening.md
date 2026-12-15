---
id: Jo26-shortening
title: Reed–Solomon Mutual Correlated Agreement Beyond the Johnson Radius
role: paper-note
status: verified
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: motivates
  target: leads/shortening.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Reed–Solomon Mutual Correlated Agreement Beyond the Johnson Radius

**Jo26-shortening · 2026 · Result stated and proved in a preprint**

Sunghyeon Jo  
IACR Cryptology ePrint Archive, preprint

[ePrint 2026/1432](https://eprint.iacr.org/2026/1432) · [Archived PDF](https://opencryptology.org/2026/1432/versions/20260825T183206Z.pdf)

## Why read it

Provides a finite comparison bound for residual branches where shortening to the Johnson regime costs very few coordinates.

## Where to look

**[Lemma 3.1 and Theorem 3.2, pp. 7–8](https://opencryptology.org/2026/1432/versions/20260825T183206Z.pdf#page=7)**  
Shortening at t coordinates preserves a bad slope on every t-subset of its witnessing set. Double counting gives a multiplier of binom(n,t)/binom(A,t).

**[Theorem 3.4](https://opencryptology.org/2026/1432/versions/20260825T183206Z.pdf#page=9)**  
At reciprocal integer rates, the number of bad parameters admits a polynomial bound a fixed number of integer steps beyond Johnson.

**[Theorem 4.2](https://opencryptology.org/2026/1432/versions/20260825T183206Z.pdf#page=11)**  
Counting violated MDS consistency checks gives a second finite bound, applicable without choosing a Johnson margin.

**[Theorem 5.1](https://opencryptology.org/2026/1432/versions/20260825T183206Z.pdf#page=14)**  
A fully specified prime-field example passes the 128-bit MCA target one integer step beyond Johnson at several rates.

## Scope

Theorem 5.1 takes dimension 2¹⁸ and a different challenge field. Its numerical result does not certify the KoalaBear benchmark.

## Test to run

Apply shortening only after computing its binomial multiplier against the remaining integer budget.

## Connected concepts

[Shortening and restricted challenges](../concepts/shortening.md)

## Research questions

- [Pay for shortening before using it](../leads/shortening.md)

## Text consulted

The cited PDF has SHA-256 `2ec8659e1720c9ca24f881591cf64d00291fb12c3602a796278772a98c1c58d6`. The archive snapshot is `20260825T183206Z`.

## Cite or inspect

`Jo26-shortening` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
