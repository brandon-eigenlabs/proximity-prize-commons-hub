---
id: ABF26
title: Open Problems in List Decoding and Correlated Agreement
role: paper-note
status: verified
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: motivates
  target: concepts/agreement.md
- rel: motivates
  target: concepts/budget.md
- rel: motivates
  target: concepts/contract.md
- rel: motivates
  target: concepts/profile.md
- rel: motivates
  target: concepts/scope.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Open Problems in List Decoding and Correlated Agreement

**ABF26 · 2026 · Proved reduction lemmas and open threshold problems**

Gal Arnon, Dan Boneh, Giacomo Fenzi  
IACR Cryptology ePrint Archive, preprint

[ePrint 2026/680](https://eprint.iacr.org/2026/680) · [Archived PDF](https://opencryptology.org/2026/680/versions/20261114T033714Z.pdf)

## Why read it

The central reference for interpreting the challenge. Lemma 6.10 is the reduction-side certificate used in Lean.

## Where to look

**[Definitions 4.1 and 4.3, Theorem 4.7](https://opencryptology.org/2026/680/versions/20261114T033714Z.pdf#page=17)**  
CA asks for a common explanation somewhere. MCA demands that the explanation work on the same large set witnessing the combined word. The revised paper records interleaving invariance.

**[Construction 6.9 and Lemma 6.10](https://opencryptology.org/2026/680/versions/20261114T033714Z.pdf#page=31)**  
A uniform scalar combines two claimed instances. Extraction error is bounded by the sum of MCA error and the two-copy list size divided by the field size.

**[Definition 6.11 and Lemmas 6.12–6.13, pp. 31–33](https://opencryptology.org/2026/680/versions/20261114T033714Z.pdf#page=31)**  
Winning challenges have a separate combinatorial definition. The authors derive lower bounds using lists and correlated agreement.

**[Sections 6.4 and 6.4.1](https://opencryptology.org/2026/680/versions/20261114T033714Z.pdf#page=33)**  
The concrete example uses a sextic extension of the KoalaBear field, total dimension 2²⁰, 128 repetitions and an IRS family including width eight.

## Scope

Questions about optimal proximity thresholds remain separate from the proved reduction lemmas.

## Connected concepts

[What the certificate proves](../concepts/contract.md) · [The KoalaBear instance](../concepts/profile.md) · [One budget for two errors](../concepts/budget.md) · [Mutual correlated agreement](../concepts/agreement.md) · [What transfers to this instance?](../concepts/scope.md)

## Text consulted

The cited PDF has SHA-256 `ccb3eea9966485d9dd312a0eb46b3219d9a92cbe4fd191a88ad9976115ed892a`. The archive snapshot is `20261114T033714Z`.

## Cite or inspect

`ABF26` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
