---
id: fibre-count
title: How many double zeros fit in nine points?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- DKSS13
- GMP19
- GT17
submissions:
- 225ab0c1-2fe6-4e2c-8a7e-679c99255b1e
- 597caa19-0eab-456f-ace9-7b86d53d06c5
- 5b6723c7-88c1-4778-9a21-06d1214ccc01
- 6cba90ab-6219-4de3-80af-2e03c43cd7a6
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 78870eea-f2c7-46bf-990f-c2d7c9d44bfc
- 7c653bba-3e00-45cc-b35b-879422265b70
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- c749f0dd-e9f6-4c22-922f-825cca413a4b
- d48e9844-0958-4985-b7df-d5e0adb8992b
- ea8ee432-4524-45f7-b282-d931cf514264
- efc37876-0811-4612-a92e-0e61e7988f02
relations:
- rel: cites
  target: papers/DKSS13.md
- rel: cites
  target: papers/GMP19.md
- rel: cites
  target: papers/GT17.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# How many double zeros fit in nine points?

**Worked control and research question**

A total multiplicity bound counts contact wherever it occurs. If only points above a threshold matter, a row with one very high contact can absorb a large part of the total. Track which rows can contain many qualifying points.

## First test

On the grid {0, 1, 2}² over the field with five elements, bound the number of double zeros of a polynomial with lexicographic leading monomial x²y², with x first. Can six points qualify?

## What the numbers or hypotheses say

**Five is sharp.** The following calculation is an illustration of the methods in [Geil and Thomsen](../papers/GT17.md) and [Geil and Martínez-Peñas](../papers/GMP19.md). It concerns a finite example, independent of the prize score.

### A first estimate gives six

Write $F(x,y)=g_2(y)x^2+g_1(y)x+g_0(y)$ with $g_2$ of degree two. The exponents of the leading monomial give a total multiplicity bound of $2·3+2·3=12$. Every double zero consumes at least two. This allows six.

The [footprint](../concepts/footprint.md) gives the same integer bound using just the obvious leading terms. Write $G(t)=t(t-1)(t-2)$. For order two, the grid relations $G(x)^2$, $G(x)G(y)$ and $G(y)^2$ leave 27 monomials. Draw a 6 × 6 square of exponent pairs and remove its upper-right 3 × 3 square. The leading term $x^2y^2$ excludes seven more in the remaining region. This gives $\lfloor 20/3 \rfloor=6$, since the footprint bound charges three derivative tests per point.

### Keeping the rows separate gives five

At row $y=b$ let $m$ be the order of $g_2$ at $b$. Take the order-$m$ Hasse derivative in $y$ and restrict it to that row. Its leading coefficient in $x$ is nonzero by the choice of $m$. A double zero of $F$ in the row has order at least $2-m$ after differentiation and restriction whenever $m<2$.

| Order $m$ of the leading coefficient | Row count | Reason |
| --- | ---: | --- |
| 0 | ≤ 1 | A quadratic has at most one double root. |
| 1 | ≤ 2 | The derivative in $y$ restricts to a quadratic. |
| 2 | ≤ 3 | Count the entire row. |

Each row contributes at most $1+m$. The three orders sum to at most two because $g_2$ has degree two. Thus at most $3+2=5$ grid points qualify. The polynomial $x^2y^2$ reaches five on the union of the two axes.

### What would carry over?

For the [order-by-order argument](../submissions/78870eea.md) or the [four-jet filtration](../submissions/c749f0dd.md), identify the actual fibres and a leading coefficient that survives specialization. Without a full grid, replace the three-point cap by the size of each fibre. Prove that the sum of the orders assigned to exceptional fibres is bounded before taking credit for a saving. The calculation above alone gives no such assertion about those submissions.

### Reproduce the upper bound with linear algebra

This independent check tries all 84 six-point subsets. Scale the leading coefficient of $g_2$ to one. For $g_1$ and $g_0$, let their values and first derivatives on the three rows be free variables. Each point contributes equations for $F$, its first derivative in $x$ and its first derivative in $y$. The last column contains the right-hand sides. Higher augmented rank rules out a solution even with the extra freedom.

<details>
<summary>Run the check in Python 3.8 or newer</summary>

```python
from itertools import combinations, product

def rank(rows):
    pivots = {}
    for row in rows:
        row = [z % 5 for z in row]
        for i in sorted(pivots):
            a = row[i]
            row = [(z-a*w) % 5 for z,w in zip(row,pivots[i])]
        if any(row):
            i = next(j for j,z in enumerate(row) if z)
            pivots[i] = [(z*pow(row[i],-1,5)) % 5 for z in row]
    return len(pivots)

def tests(x,y):
    # Leading polynomial y²+uy+v. Each row gets independent values
    # and first derivatives for the two lower coefficients.
    t = [int(y == b) for b in range(3)]
    z = [0]*3
    xt = [x*b for b in t]
    yield [x*x*y, x*x] + xt + t + z + z + [-x*x*y*y]
    yield [2*x*y, 2*x] + t + z + z + z + [-2*x*y*y]
    yield [x*x, 0] + z + z + xt + t + [-2*x*x*y]

grid = list(product(range(3), repeat=2))
for six in combinations(grid, 6):
    rows = [r for point in six for r in tests(*point)]
    assert rank(rows) > rank([r[:-1] for r in rows])
assert sum(x*y == 0 for x,y in grid) == 5
```

</details>

## What a proof needs

Carry the fibre hypothesis through specialization and prove that each charged point satisfies the local threshold.

**When to stop.** Discard the saving if concentrating all the contact on one fibre is admissible and recovers the original bound.

## Source trail

- [GT17](../papers/GT17.md) · More results on the number of zeros of multiplicity at least r
- [GMP19](../papers/GMP19.md) · Bounding the Number of Common Zeros of Multivariate Polynomials and Their Consecutive Derivatives
- [DKSS13](../papers/DKSS13.md) · Extensions to the Method of Multiplicities, with Applications to Kakeya Sets and Mergers

## Compare these submissions

- [Hasse derivatives and intersection length](../submissions/78870eea.md) · GordoAR · 69.50 bits · accepted
- [Two coprime cuts on the low-height range](../submissions/7c653bba.md) · BitWonka · 69.61 bits · accepted
- [Two auxiliary interpolation spaces at different seed degrees](../submissions/efc37876.md) · BitWonka · 69.66 bits · accepted
- [What changed between two 69.85 attempts?](../submissions/5b6723c7.md) · gunjoh001 · 69.85 bits · accepted
- [Two restrictions on exceptional factors](../submissions/6cba90ab.md) · gunjoh001 · 69.83 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Four-jet descent at agreement 179,633](../submissions/225ab0c1.md) · SinatrasC · failed · 69.80 claimed
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [Shrinking the quotient space at each multiplicity](../submissions/597caa19.md) · Mahmoud514 · failed · 69.82 claimed
- [Reducing repeated checking in a large multiplicity proof](../submissions/d48e9844.md) · RKursatV · cancelled · 69.82 claimed
- [Moving the first height boundary to 2,418](../submissions/ea8ee432.md) · gunjoh001 · failed · 69.85 claimed

## Concepts

[Footprints and high-order zeros](../concepts/footprint.md) · [Multiplicity and common factors](../concepts/multiplicity.md) · [Projection, slopes and seed degrees](../concepts/geometry.md)
