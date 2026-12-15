---
id: ACFY25
title: 'WHIR: Reed–Solomon Proximity Testing with Super-Fast Verification'
role: paper-note
status: verified
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: motivates
  target: leads/projection.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# WHIR: Reed–Solomon Proximity Testing with Super-Fast Verification

**ACFY25 · 2025 · Published theorem**

Gal Arnon, Alessandro Chiesa, Giacomo Fenzi, Eylon Yogev  
EUROCRYPT 2025, full version on IACR ePrint 2024/1586

[ePrint 2024/1586](https://eprint.iacr.org/2024/1586) · [DOI 10.1007/978-3-031-91134-7_8](https://doi.org/10.1007/978-3-031-91134-7_8) · [Archived PDF](https://opencryptology.org/2024/1586/versions/20260428T172000Z.pdf)

## Why read it

Supplies a paper counterpart of the width-independent list control in ArkLib. Width sixteen is the relevant input.

## Where to look

**[Theorem 4.3 and Lemma 4.4, pp. 21–22](https://opencryptology.org/2024/1586/versions/20260428T172000Z.pdf#page=21)**  
The usual Johnson list bound transfers to any interleaving width at the same radius and list size by viewing the symbols in an extension field.

**[Definition 4.9 and Lemma 4.10](https://opencryptology.org/2024/1586/versions/20260428T172000Z.pdf#page=23)**  
The mutual condition is stated for a proximity generator. Its reduction from an ordinary proximity guarantee is restricted by unique decoding.

## Scope

At the target radii beyond unique decoding, the implication in Lemma 4.10 does not supply the required MCA estimate.

## Connected concepts

[Two interleaving arguments](../concepts/interleaving.md) · [Bounding the doubled list](../concepts/lists.md)

## Research questions

- [Separate the two width reductions](../leads/projection.md)

## Text consulted

The cited PDF has SHA-256 `ccacc62cf5529ff95c3cf115cf730b020336f8d95c310c8deb64e3beac30ce61`. The archive snapshot is `20260428T172000Z`.

## Cite or inspect

`ACFY25` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
