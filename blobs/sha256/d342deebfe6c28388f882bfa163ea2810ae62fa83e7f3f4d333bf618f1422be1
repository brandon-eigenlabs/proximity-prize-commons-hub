---
id: ark-transfer
title: ArkLib — interleaving and Reed–Solomon controls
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

# ArkLib — interleaving and Reed–Solomon controls

**ark-transfer · 2026 · Formal theorems at the pinned revision**

ArkLib contributors  
Verified-zkEVM/ArkLib, Lean source

[Interleaving.lean](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/Data/CodingTheory/ProximityGenerator/Interleaving.lean) · [Interleaved.lean](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/Data/CodingTheory/ReedSolomon/Interleaved.lean) · [Capacity.lean](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/Data/CodingTheory/ReedSolomon/MutualCorrelatedAgreement/Capacity.lean)

## Why read it

The affine-line seed space has exactly the field size, so the projection equality applies directly. Test the list bound separately.

## Where to look

**[ProximityGenerator/Interleaving.lean, isMCA_iff_isProjectionBad and mcaError_moduleInterleavedCode_eq_of_card_le](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/Data/CodingTheory/ProximityGenerator/Interleaving.lean#L105-L216)**  
MCA has an integer agreement-set test. With a nonempty interleaving and at most field-size many seeds, interleaving preserves the error exactly.

**[ReedSolomon/Interleaved.lean, interleavedCodeSet_isListDecodable, lines 211–218](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/Data/CodingTheory/ReedSolomon/Interleaved.lean#L203-L224)**  
The formal library gives a width-independent list bound below Johnson with positive slack, using pairwise agreement.

**[ReedSolomon/MutualCorrelatedAgreement/Capacity.lean, exists_capacity_mcaError](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/Data/CodingTheory/ReedSolomon/MutualCorrelatedAgreement/Capacity.lean#L235-L280)**  
The all-rate theorem asserts the existence of length and error parameters. A finite application must check the length and evaluate the error bound.

## Scope

The Johnson lemma requires positive slack and the asymptotic theorem has concrete side conditions.

## Connected concepts

[Mutual correlated agreement](../concepts/agreement.md) · [Two interleaving arguments](../concepts/interleaving.md)

## Research questions

- [Separate the two width reductions](../leads/projection.md)

## Cite or inspect

`ark-transfer` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
