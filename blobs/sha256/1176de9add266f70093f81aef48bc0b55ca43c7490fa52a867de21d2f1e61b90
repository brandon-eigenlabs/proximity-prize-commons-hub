---
id: integer-budget
title: Balancing the certified errors
role: lead
status: proof-obligation
licence: NOASSERTION
cites:
- Jo26-IRS
- ark-irs
- benchmark
submissions:
- be03bbed-d82a-47f2-b06f-199d027593f5
relations:
- rel: cites
  target: papers/Jo26-IRS.md
- rel: cites
  target: papers/ark-irs.md
- rel: cites
  target: papers/benchmark.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Balancing the certified errors

**Derived control**

At radius P/Q set A = ceil(262144·(Q−P)/Q). For q = 2130706433⁶, an integer exceptional-count bound E and a width-sixteen list bound L suffice if 2¹²⁸·(E+L) ≤ q. Equivalently E+L ≤ 274980728111395087. The score uses the exact radius, so keep its inequality separate from the rounding in A.

## First test

Check the least feasible A and the score against integer powers. Increasing the allowed radius within one rounding interval can improve the score without changing the agreement event.

## What the numbers or hypotheses say

The [69.79 calculation](../worked.md) uses the exact integer budget. For the next centibit, [the strict endpoint test](../targets.md) requires at most 179,633 agreements. First check the list reservation again. Any increase there must come from savings in the exceptional count.

## What a proof needs

Prove both finite bounds for a single admissible radius and check all integer inequalities in the target.

**When to stop.** Reject a cut if the score inequality is impossible there or the certified list and exception charges exceed the allowance.

## Source trail

- [benchmark](../papers/benchmark.md) · Proximity Prize — IRS reduction threshold
- [ark-irs](../papers/ark-irs.md) · ArkLib ToyProblem — IRS extractor and winning-set bounds
- [Jo26-IRS](../papers/Jo26-IRS.md) · Interleaving Stability for Mutual Correlated Agreement and Curve Decodability

## Compare these submissions

- [Extending the transition with a fixed low-height endpoint](../submissions/be03bbed.md) · Meganpark980320 · 69.79 bits · accepted

## Concepts

[One budget for two errors](../concepts/budget.md) · [Radius, agreement and the score](../concepts/rounding.md) · [What the certificate proves](../concepts/contract.md)
