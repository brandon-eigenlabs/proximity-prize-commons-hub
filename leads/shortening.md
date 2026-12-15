---
id: shortening
title: Pay for shortening before using it
role: lead
status: active-lead
licence: NOASSERTION
cites:
- BCHKS25
- Cho26
- Jo26-shortening
submissions: []
relations:
- rel: cites
  target: papers/BCHKS25.md
- rel: cites
  target: papers/Cho26.md
- rel: cites
  target: papers/Jo26-shortening.md
- rel: derives-from
  target: papers/Jo26-shortening.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Pay for shortening before using it

**Research lead**

A small number of shortened positions may put a residual branch back inside a proved Johnson estimate. The transfer has an explicit combinatorial cost.

The [three-cut negative result](../negatives/direct-shortening.md) checks the unrestricted version. The remaining question concerns shared positions within one branch.

## First test

For each branch test (A−t)² > (n−t)(k−t−1), then include binom(n,t)/binom(A,t) and the full exceptional-set constant. Discard a branch strategy if its numerator already exceeds the shared budget.

## What the numbers or hypotheses say

At the 69.80 arithmetic threshold put A = 179,633, n = 262,144 and k = 131,072. The residual pairwise Johnson test in this experiment is

```text
(A − t)² > (n − t)(k − t − 1).
```

The difference between the two sides grows by n + k − 1 − 2A = 33,949 per step. It first becomes positive at t = 61,606, with surplus 559. The direct double-counting multiplier is

```text
binom(n,t) / binom(A,t) = ∏_{i=0}^{t−1} (n−i)/(A−i) ≥ (n/A)^t > 2^33000.
```

Verify the last comparison by checking 262144^61606 > 2^33000 · 179633^61606. The full integer allowance is below 2^58. Even a residual upper estimate of one bad seed would spend too much with this multiplier. This rules out the direct substitution with a positive integer estimate at that cutoff. It leaves room for a residual zero theorem, a much smaller set of choices or a different structural split.

## What a proof needs

Prove the restricted branch has shared coordinates, account for all choices and include the full exceptional-set factor.

**When to stop.** Reject unrestricted transfer at the three tested agreement cuts. Stop any variant whose multiplier alone exceeds the shared integer budget.

## Source trail

- [Jo26-shortening](../papers/Jo26-shortening.md) · Reed–Solomon Mutual Correlated Agreement Beyond the Johnson Radius
- [Cho26](../papers/Cho26.md) · Shortening Bounds for Reed-Solomon MCA
- [BCHKS25](../papers/BCHKS25.md) · On Proximity Gaps for Reed–Solomon Codes

## Concepts

[Shortening and restricted challenges](../concepts/shortening.md) · [The Johnson comparison](../concepts/johnson.md)
