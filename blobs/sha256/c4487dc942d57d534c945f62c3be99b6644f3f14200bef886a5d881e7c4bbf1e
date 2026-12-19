---
id: joint-caps
title: How many triples survive both degree tests?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- GMP19
- GS99
- KV03
submissions:
- 01382a78-ddad-4a13-bb42-db685f3a572c
- 18a870ff-52b7-4710-90d0-b71f040bb425
- 225ab0c1-2fe6-4e2c-8a7e-679c99255b1e
- 3e5312a2-8066-449b-8f84-e982aba4a916
- 597caa19-0eab-456f-ace9-7b86d53d06c5
- 5b6723c7-88c1-4778-9a21-06d1214ccc01
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 61206c71-82cd-45b9-92da-808fe3282bc1
- 6cba90ab-6219-4de3-80af-2e03c43cd7a6
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 7c653bba-3e00-45cc-b35b-879422265b70
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- ba241ea9-2b2a-4050-bdc1-7dc048d2e49e
- c749f0dd-e9f6-4c22-922f-825cca413a4b
- d3c18418-814b-493e-ad03-baf29dad2120
- d7cb7c38-cfc1-4e5e-9208-9cb511d43075
- ea8ee432-4524-45f7-b282-d931cf514264
- efc37876-0811-4612-a92e-0e61e7988f02
relations:
- rel: cites
  target: papers/GMP19.md
- rel: cites
  target: papers/GS99.md
- rel: cites
  target: papers/KV03.md
- rel: derives-from
  target: submissions/6cba90ab.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# How many triples survive both degree tests?

**Checked arithmetic and an open rank question**

The accepted 69.83 proof bounds three degrees of one product. Two extra inequalities sharply reduce the number of triples allowed by the individual bounds.

## First test

Count the triples that survive each inequality. Can the remaining products force additional independent restrictions on a single interpolation space?

## What the numbers or hypotheses say

The [69.83 proof](../submissions/6cba90ab.md) and [69.85 proposal](../submissions/ea8ee432.md) share a useful example. Take the product of the moving factors in [Link09Pole](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/Link09Pole.lean#L898-L917). Write $t$ for its total jet degree, $j$ for its jet index and $s$ for its seed degree. Their separate bounds give

$$0 \le t \le 7, \quad 0 \le j \le 2, \quad 0 \le s \le 45.$$

[JointExclusion.product_bounds](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/JointExclusion.lean#L491-L512) also requires

$$ts \le 136, \qquad (2j+1)s \le 87.$$

The second inequality caps $s$ at 17 when $j=2$. When $j=0$ and $t=7$, the first inequality instead caps $s$ at 19. The two tests constrain different corners of the box.

| Total jet degree $t$ | Largest $s$ at $j=0$ | Largest $s$ at $j=1$ | Largest $s$ at $j=2$ |
| --- | ---: | ---: | ---: |
| 0–3 | 45 | 29 | 17 |
| 4 | 34 | 29 | 17 |
| 5 | 27 | 27 | 17 |
| 6 | 22 | 22 | 17 |
| 7 | 19 | 19 | 17 |

The box has **1,104** integer triples. The first inequality leaves 870 and the second alone leaves 752. Together they leave **655**. Among the 449 excluded triples, 137 fail both tests.

These are counts in a numerical relaxation. A triple can satisfy the five bounds without arising from any product of factors. A drop of 449 in the number of triples gives no automatic saving of 449 linear conditions.

## From counts to a proof

For a smaller example, consider the monomials $X^iY^j$ of weight $i+2j\le D$. There are nine at $D=4$ and twelve at $D=5$. One bivariate point of multiplicity four gives ten homogeneous equations. At degree five, rank–nullity guarantees a solution space of dimension at least two. At degree four the count alone leaves the answer open.

[Koetter and Vardy](../papers/KV03.md) separate these two quantities in their interpolation analysis. Their score condition is a further step which forces a message factor. The comparison here uses the finite count. The probabilistic part of the decoding model makes no assertion about the prize instance.

For the prize calculation, map each remaining triple to the coefficient positions and divisibility conditions it can impose. Before adding rank bounds over triples, check whether they act on a common vector space, and whether they occur simultaneously or represent alternative cases. [Local rank](../concepts/interpolation.md) and [rank direction](../concepts/rank.md) explain the two checks.

<details>
<summary>Recompute the table, the weighted count and three score thresholds with Python</summary>

```python
from collections import Counter
from itertools import product

def feasible(t, j, s):
    return t*s <= 136 and (2*j+1)*s <= 87

triples = list(product(range(8), range(3), range(46)))
counts = Counter((t*s <= 136, (2*j+1)*s <= 87) for t,j,s in triples)
assert counts == {(True,True):655, (True,False):215,
                  (False,True):97, (False,False):137}
print(len(triples), counts[True, True])
for t in range(8):
    print(t, [max(s for s in range(46) if feasible(t,j,s)) for j in range(3)])

def slots(d):
    return sum(d-2*j+1 for j in range(d//2+1))

assert slots(4) == 9 and slots(5) == 12
for score,p,q in [(6982,295,937), (6983,108,343), (6985,314,997)]:
    low = (q-p)**12800 * 2**score
    assert low <= q**12800 < 2*low
    agreement = (262144*(q-p) + q - 1)//q
    print(score, agreement, 393215-2*agreement)
```

The last three lines give the integer score in hundredths of a bit, the minimum agreement and the largest positive overhead. The arithmetic check does not verify any Lean proof.

</details>

## What a proof needs

Show how the surviving triples control the actual quotient dimension on each live branch.

**When to stop.** Stop if a proposed saving counts exponent triples without bounding the required dimension in the correct direction.

## Source trail

- [KV03](../papers/KV03.md) · Algebraic Soft-Decision Decoding of Reed–Solomon Codes
- [GS99](../papers/GS99.md) · Improved Decoding of Reed-Solomon and Algebraic-Geometry Codes
- [GMP19](../papers/GMP19.md) · Bounding the Number of Common Zeros of Multivariate Polynomials and Their Consecutive Derivatives

## Compare these submissions

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Two coprime cuts on the low-height range](../submissions/7c653bba.md) · BitWonka · 69.61 bits · accepted
- [Two auxiliary interpolation spaces at different seed degrees](../submissions/efc37876.md) · BitWonka · 69.66 bits · accepted
- [Repairing multiplicity tables at a new agreement threshold](../submissions/d3c18418.md) · Mahmoud514 · 69.77 bits · accepted
- [Reusing a four-jet descent across a new window boundary](../submissions/18a870ff.md) · SinatrasC · 69.78 bits · accepted
- [What changed between two 69.85 attempts?](../submissions/5b6723c7.md) · gunjoh001 · 69.85 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Two restrictions on exceptional factors](../submissions/6cba90ab.md) · gunjoh001 · 69.83 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Four-jet descent at agreement 179,633](../submissions/225ab0c1.md) · SinatrasC · failed · 69.80 claimed
- [Joining the seed argument to a height-2,380 cutoff](../submissions/61206c71.md) · Mahmoud514 · failed · 69.81 claimed
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [Shrinking the quotient space at each multiplicity](../submissions/597caa19.md) · Mahmoud514 · failed · 69.82 claimed
- [Extending the low window with a pole-polynomial power](../submissions/ba241ea9.md) · gopikannappan · failed · 69.82 claimed
- [Which Taylor coefficients can be read directly?](../submissions/01382a78.md) · patternrecognition9-del · rejected · 69.84 claimed
- [Moving the first height boundary to 2,418](../submissions/ea8ee432.md) · gunjoh001 · failed · 69.85 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed
- [When can the pole degree exceed the overhead?](../submissions/d7cb7c38.md) · patternrecognition9-del · rejected · 69.87 claimed

## Concepts

[Multiplicity and common factors](../concepts/multiplicity.md) · [Interpolation and local rank](../concepts/interpolation.md) · [Covering the overhead intervals](../concepts/heights.md)
