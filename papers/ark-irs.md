---
id: ark-irs
title: ArkLib ToyProblem — IRS extractor and winning-set bounds
role: paper-note
status: verified
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: motivates
  target: leads/integer-budget.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# ArkLib ToyProblem — IRS extractor and winning-set bounds

**ark-irs · 2026 · Formal definitions and theorems at the pinned revision**

ArkLib contributors  
Verified-zkEVM/ArkLib, Lean source

[IRS.lean](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/ProofSystem/ToyProblem/Impl/IRS.lean) · [SoundnessBounds.lean](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/ProofSystem/ToyProblem/SoundnessBounds.lean)

## Why read it

For width eight the list term has sixteen columns. At a fixed radius the two numerator bounds share one finite budget.

## Where to look

**[Impl/IRS.lean, certifiedGammaError and coe_certifiedGammaError, lines 670–688](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/ProofSystem/ToyProblem/Impl/IRS.lean#L670-L688)**  
The certified combination error is affine-line MCA plus the maximum list size of the twice-interleaved code divided by the challenge-field cardinality.

**[SoundnessBounds.lean, winningSetDensity and winningSetDensity_le_certifiedGammaError](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/ProofSystem/ToyProblem/SoundnessBounds.lean#L1275-L1312)**  
A proved upper bound on the certificate bounds winning-set density. The reverse implication would require additional reasoning.

**[SoundnessBounds.lean, epsCa_le_winningSetDensity and listDecoding_le_winningSetDensity](https://github.com/Verified-zkEVM/ArkLib/blob/151fd2944b7b7948d73e6d06cc738db5a5660aa0/ArkLib/ProofSystem/ToyProblem/SoundnessBounds.lean#L1192-L1245)**  
Separate lower bounds from CA and list size help analyze unsafe radii.

## Scope

A proof about CA alone or a lower bound on winning-set density cannot establish the lower-track reduction field.

## Connected concepts

[What the certificate proves](../concepts/contract.md) · [The KoalaBear instance](../concepts/profile.md) · [Radius, agreement and the score](../concepts/rounding.md) · [One budget for two errors](../concepts/budget.md) · [Two interleaving arguments](../concepts/interleaving.md) · [Bounding the doubled list](../concepts/lists.md) · [Reading a verification result](../concepts/replay.md)

## Research questions

- [Balancing the certified errors](../leads/integer-budget.md)

## Cite or inspect

`ark-irs` · [BibTeX](../data/bibliography.bib) · [CSL-JSON](../data/bibliography.csl.json) · [Full reading record](../data/literature.json)
