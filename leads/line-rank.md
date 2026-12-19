---
id: line-rank
title: Which line coefficients add information?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- DKSS13
- Kop14
- LW19
submissions:
- 3e5312a2-8066-449b-8f84-e982aba4a916
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 78870eea-f2c7-46bf-990f-c2d7c9d44bfc
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- c749f0dd-e9f6-4c22-922f-825cca413a4b
relations:
- rel: cites
  target: papers/DKSS13.md
- rel: cites
  target: papers/Kop14.md
- rel: cites
  target: papers/LW19.md
- rel: extends
  target: concepts/directions.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Which line coefficients add information?

**Exact on a full triangle, open for restricted supports**

Reading directional derivatives at one point can repeat the same constraint. For a fixed number of line coefficients, which assignment of derivative orders reveals the most independent information?

## First test

Over the field of three elements, take all monomials of total degree at most four. Compare the rank of depths (5, 4, 2, 2) with (5, 4, 4, 0) along the four directions through one point.

## What the numbers or hypotheses say

**Thirteen coefficients can give anywhere from seven to ten independent conditions.** The answer depends on how the coefficients are divided among the directions. It also depends on which monomials occur.

### The local calculation

Work over the field with three elements. Translate a point to the origin. Take all 15 monomials of total degree below five in two variables. On a direction $(u,v)$, substitute $(X,Y)=(uT,vT)$. Depth $d$ means reading the coefficients of $T^0$ through $T^{d-1}$. Depth zero skips that direction. We read formal coefficients, so two polynomials that agree as functions on the field can still give different answers.

Order the directions as $(1,0),(1,1),(1,2),(0,1)$. At order $k$, let $n_k$ count the directions with depth greater than $k$. The degree-$k$ homogeneous part has $k+1$ coefficients. The rank of all the requested observations is

$$
\sum_{k=0}^{4} \min(k+1,n_k).
$$

To prove the formula, separate the homogeneous parts. On a finite slope $z$, the degree-$k$ row is $(1,z,\ldots,z^k)$. Distinct slopes give a Vandermonde matrix. The vertical direction reads the last column. If it is present, expand a square minor along that row, taking the first columns for the remaining rows. This gives a nonzero minor of order $\min(k+1,n_k)$. Different orders use disjoint columns.

| Depths | Requested rows | Ranks in orders 0 through 4 | Total rank |
| --- | ---: | --- | ---: |
| 5, 4, 2, 2 | 13 | 1, 2, 2, 2, 1 | 8 |
| 5, 4, 4, 0 | 13 | 1, 2, 3, 3, 1 | 10 |
| 5, 5, 5, 5 | 20 | 1, 2, 3, 4, 4 | 14 |

Moving two rows from the fourth direction to the third removes a repeated constant condition and a redundant first-order condition. In their place we obtain two independent higher-order rows.

### Two ways to miss a coefficient

Even with **all four directions** at full depth, one quartic is invisible. The nonzero form $X^3Y-XY^3$ vanishes on every direction because $a^3=a$ in this field. The rank of 14 shows that this form spans the entire kernel.

**A sparse support can lose rank sooner.** Keep only $X^3$ and $XY^2$. The slopes 1 and 2 both give the row $(1,1)$, since $2^2=1$ in the field. The difference of the two monomials is invisible on those lines. Taking the minimum of two rows and two columns would predict two independent conditions, twice the actual rank. It is still a valid upper bound.

### Reproduce the count

The code checks all $6^4=1296$ ordered depth choices by elimination. Of the 104 choices that cost exactly 13 rows, four give rank 7, 36 give rank 8, 40 give rank 9 and 24 give rank 10. It also checks the three displayed rows and the sparse example.

```python
from itertools import product
from collections import Counter

p = 3
directions = [(1, 0), (1, 1), (1, 2), (0, 1)]
basis = [(k-j, j) for k in range(5) for j in range(k+1)]

def rank(depths, terms=basis):
    pivots = {}
    for (x, y), d in zip(directions, depths):
        for k in range(d):
            row = [x**i * y**j % p if i+j == k else 0 for i, j in terms]
            for c, a in enumerate(row):
                if not a:
                    continue
                if c not in pivots:
                    pivots[c] = [b * pow(a, -1, p) % p for b in row]
                    break
                row[:] = [(b-a*z) % p for b, z in zip(row, pivots[c])]
    return len(pivots)

def count(ds):
    return sum(min(k+1, sum(d > k for d in ds)) for k in range(5))

budget = Counter()
for ds in product(range(6), repeat=4):
    r = rank(ds)
    assert r == count(ds)
    if sum(ds) == 13:
        budget[r] += 1

print(sorted(budget.items()))
print([rank(d) for d in [(5, 4, 2, 2), (5, 4, 4, 0), (5, 5, 5, 5)]])
print(rank((0, 4, 4, 0), [(3, 0), (1, 2)]))
```

### Connection to the proof

The [Hasse coefficient definition](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Jet4_HasseOrder.lean#L60-L80) in the public [69.86 proof tree](../submissions/a8a6ea55.md) takes coefficients after translation. This is the common starting point. [Kopparty](../papers/Kop14.md) identifies the line coefficient with evaluation of a homogeneous form. [Li and Wootters](../papers/LW19.md) use distinct finite slopes to invert the resulting matrix.

The example concerns one point and a full triangle of monomials. For a restricted interpolation space, list the exponents actually present after translation. Compute the rank of their evaluation matrix. If the goal is an upper bound on the number of constraints, dependencies help. If the goal is to reconstruct the derivatives, those same dependencies can defeat the argument. A local count alone gives no independence across different points.

## What a proof needs

For the intended monomial support, identify the image of translation at each order. Bound the rank of the actual restrictions and show where that bound enters the global count. If reconstruction is required, establish the corresponding lower bound independently.

**When to stop.** Stop if the available directions do not determine the required coefficients, or if the existing dimension estimate already counts only independent rows.

## Source trail

- [Kop14](../papers/Kop14.md) · Some remarks on multiplicity codes
- [LW19](../papers/LW19.md) · Lifted Multiplicity Codes and the Disjoint Repair Group Property
- [DKSS13](../papers/DKSS13.md) · Extensions to the Method of Multiplicities, with Applications to Kakeya Sets and Mergers

## Compare these submissions

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Hasse derivatives and intersection length](../submissions/78870eea.md) · GordoAR · 69.50 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Concepts

[Directional derivatives and rank](../concepts/directions.md) · [Which way does a rank bound go?](../concepts/rank.md) · [Multiplicity and common factors](../concepts/multiplicity.md)
