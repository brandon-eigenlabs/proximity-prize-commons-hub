---
id: pole-moment
title: How much does a raw Taylor test save?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- Zem20
- benchmark
submissions:
- 01382a78-ddad-4a13-bb42-db685f3a572c
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
relations:
- rel: cites
  target: papers/Zem20.md
- rel: cites
  target: papers/benchmark.md
- rel: derives-from
  target: submissions/01382a78.md
- rel: derives-from
  target: submissions/8991a39f.md
- rel: extends
  target: concepts/jet-coordinates.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# How much does a raw Taylor test save?

**Four exact integer checks, a further reduction open**

At jet weight w, the first w Taylor coefficients admit tests with zero degree charge. Recomputing four source moments shows savings of 19.47% to 20.89% in this term.

## First test

For the triple (2,1,1), identify the last raw Taylor test and the first ordinary one. Compute the saving before summing over the whole source.

## What the numbers or hypotheses say

Compare the [moment at 69.84](https://github.com/proximity-prize/proximity-prize/blob/a526abccfd78c11768950df12ab84d2c5f55717d/ProximityPrize/SubmissionLower/PoleMoment84.lean#L86-L99) with the [four source records at 69.89](https://github.com/proximity-prize/proximity-prize/blob/d4f404e5fa811582f0cb36d64e233d9683f368dc/ProximityPrize/SubmissionLower/PriceO2.lean#L258-L265). All four numbers agree. This is a mathematical comparison of two public attempts. Each solver’s provenance record stands separately.

## Charge a coefficient only when its degree matters

Take a triple (a,b,c) of total degree q and jet weight w = b + 2c. Keep q ≤ B and w ≤ J. An untrimmed charge assigns B − q to each of B + J − q positions. The key is what happens in the first w positions.

The [reduced probe](https://github.com/proximity-prize/proximity-prize/blob/d4f404e5fa811582f0cb36d64e233d9683f368dc/ProximityPrize/SubmissionLower/LowProbes89.lean#L70-L98) reads a raw Taylor coefficient when its index is strictly below w. That test has [degree charge zero](https://github.com/proximity-prize/proximity-prize/blob/d4f404e5fa811582f0cb36d64e233d9683f368dc/ProximityPrize/SubmissionLower/LowMoment89.lean#L15-L24). At index w the ordinary local probe resumes. The source gives two different obligations. One bounds the degree of each replacement. The other shows that vanishing of the replacement family forces every original local probe to vanish.

For each triple the saving is w(B − q). For instance, (a,b,c) = (2,1,1) has q = 4 and w = 3. At B = 67, J = 19, this removes 3 × 63 = 189 from the moment. All three tests still have to vanish.

| Source m | B | J | Untrimmed | Trimmed | Saved | Share |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 49 | 67 | 19 | 10,804,200 | 8,596,896 | 2,207,304 | 20.43% |
| 44 | 60 | 17 | 6,367,440 | 5,071,956 | 1,295,484 | 20.35% |
| 53 | 72 | 21 | 16,022,930 | 12,675,135 | 3,347,795 | 20.89% |
| 41 | 56 | 15 | 4,168,164 | 3,356,598 | 811,566 | 19.47% |

These percentages refer to one term. In the [supply inequality](https://github.com/proximity-prize/proximity-prize/blob/d4f404e5fa811582f0cb36d64e233d9683f368dc/ProximityPrize/SubmissionLower/Order2OctSupply87.lean#L26-L32) its multiplier is 2h(x + 1). The source volume, the term for peeling and the remaining ranks have their own estimates. The four sources are different parameter choices, so summing their savings would overstate the change.

## Check the multiplicity twice

For fixed q and w, choose c between max(0,w − q) and ⌊w/2⌋. Then b = w − 2c and a = q − b − c. This recovers the [slot multiplicity](https://github.com/proximity-prize/proximity-prize/blob/d4f404e5fa811582f0cb36d64e233d9683f368dc/ProximityPrize/SubmissionLower/Order2BankCore.lean#L956-L961) without iterating over all triples. The program compares the two counts and checks the order and degree sums too.

```python
# (m, B, J, slot count, sum of orders, sum of degrees, new moment)
sources = [
    (49,67,19,6435,78430,245135,8596896),
    (44,60,17,4725,51420,161160,5071956),
    (53,72,21,8250,111232,338866,12675135),
    (41,56,15,3564,34188,112728,3356598),
]
for m,B,J,size,orders,degrees,expected in sources:
    pairs = [(q,b+2*c) for q in range(B+1)
             for c in range(q+1) for b in range(q-c+1)
             if b+2*c <= J]
    assert (len(pairs),sum(w for q,w in pairs),sum(q for q,w in pairs)) == (
        size,orders,degrees)
    old = sum((B+J-q)*(B-q) for q,w in pairs)
    new = sum((B+J-q-w)*(B-q) for q,w in pairs)
    assert new == expected
    # Independent grouping by total degree and jet weight.
    grouped = sum((w//2+1-max(0,w-q))*(B+J-q-w)*(B-q)
                  for q in range(B+1) for w in range(min(2*q,J)+1))
    assert grouped == new
    saved = sum(w*(B-q) for q,w in pairs)
    assert old-new == saved
    print(m,old,new,saved,round(100*saved/old,2))
```

## The next boundary

Inspect the first untrimmed index, exactly w. A further saving requires a lower-degree linear combination that respects the same clipped support and still implies vanishing of the original family. At each fixed triple, start by isolating the highest seed-degree term there. If its class is independent modulo the lower probes, that replacement cannot work. A triangular relation at one triple still has to be compatible with all the others.

## What a proof needs

Prove the new clipped degree bound and the implication from simultaneous vanishing to the original tests. Carry the change through the supply inequality.

**When to stop.** Stop the proposed replacement at a triple where its top degree class is independent of every lower probe.

## Source trail

- [benchmark](../papers/benchmark.md) · Proximity Prize — IRS reduction threshold
- [Zem20](../papers/Zem20.md) · The Combinatorics of Higher Derivatives of Implicit Functions

## Compare these submissions

- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [Which Taylor coefficients can be read directly?](../submissions/01382a78.md) · patternrecognition9-del · rejected · 69.84 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Concepts

[Jet coordinates and implicit derivatives](../concepts/jet-coordinates.md) · [Multiplicity and common factors](../concepts/multiplicity.md)
