---
id: residual-rank
title: What does one division by a graph save?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- CHT11
- KMV11
- LO08
submissions:
- 3e5312a2-8066-449b-8f84-e982aba4a916
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 78870eea-f2c7-46bf-990f-c2d7c9d44bfc
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- c749f0dd-e9f6-4c22-922f-825cca413a4b
relations:
- rel: cites
  target: papers/CHT11.md
- rel: cites
  target: papers/KMV11.md
- rel: cites
  target: papers/LO08.md
- rel: extends
  target: concepts/residuals.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# What does one division by a graph save?

**Exact on 3,780 quadratic examples, further graphs open**

When a restriction to a graph has a kernel, dividing by the graph preserves every local condition at a miss. How many times should the restriction be applied?

## First test

Compute the dimension of the six-point space by elimination. Compare one restriction with zero and two, then change just the orders at the misses.

## What the numbers or hypotheses say

**One restriction saves two dimensions.** In this example the leading-coefficient bound gives 11, a single restriction gives 9 and a second restriction brings the bound back to 11. Keeping the two missed points at full multiplicity makes the middle choice exact.

### Six points on the affine plane

Work over the field with seven elements. Take the six points with first coordinates 0 through 5. The first four lie on the parabola Y = X². For the other two, use Y = X² + 1. A hit or a miss below describes incidence with this **parabola**. All six points impose double zeros on the polynomial being interpolated.

Use the monomials XⁱYʲ with i+j < 10 and j < 3. There are 10 + 9 + 8 = 27 coefficients. At each double zero the constant and two linear terms of the translated polynomial vanish. Those 18 equations leave **at least 9** dimensions. Independence of the equations has yet to be shown.

### The upper bound

If the largest Y exponent is j, its coefficient must vanish at each abscissa with order at least the required multiplicity minus j, truncated at zero. This follows by translating both variables at the point and reading the coefficient of the largest Y power. Filter the space by its Y degree. Each layer injects into the allowed space for its highest coefficient. Thus the original three layers cost at most 0 + 3 + 8 = 11.

Now restrict the polynomial to Y = X². The resulting univariate polynomial has degree at most 11 and has four double roots. Its image has dimension at most 12 − 8 = 4. In the kernel divide by Y − X². Total degree drops by two and Y degree drops by one. At a hit the divisor has order one, so the quotient still vanishes once. At a miss the divisor is a unit locally, so the quotient still vanishes twice.

The quotient has total degree below 8 and Y degree below 2. Its two coefficient layers cost at most 8 − 4 − 4 = 0 and 7 − 2 = 5. The bound is now **4 + 5 = 9**. This also proves independence of all 18 original equations. A second restriction would allow five more dimensions in the image and two in the last quotient, giving 4 + 5 + 2 = 11.

| Treatment of the two misses after one division | Quotient dimension for the six points | Bound including the first image |
| --- | ---: | ---: |
| Preserve order two | 5 | 9 |
| Lower both to order one | 9 | 13 |
| Drop both | 11 | 15 |

### Check the calculation

The script builds the matrix of translated coefficients directly and performs elimination modulo seven. It also checks every choice of six distinct abscissas, four of those six on the parabola and a nonzero offset at each remaining abscissa. There are 7 × 15 × 6² = 3,780 configurations. Python 3.9 or later suffices.

```python
from math import comb

p = 7
points = [(x, (x*x + (x >= 4)) % p) for x in range(6)]

def nullity(b, j, orders):
    basis = [(i, t) for t in range(j) for i in range(b - t)]
    pivots = {}
    for (x, y), k in zip(points, orders):
        for u in range(k):
            for v in range(k-u):
                row = [(comb(i, u) * comb(t, v) * x**(i-u) * y**(t-v)) % p
                       if u <= i and v <= t else 0 for i, t in basis]
                for c in range(len(row)):
                    z = row[c]
                    if not z:
                        continue
                    if c not in pivots:
                        pivots[c] = [a * pow(z, -1, p) % p for a in row]
                        break
                    row = [(a - z*d) % p for a, d in zip(row, pivots[c])]
    return len(basis) - len(pivots)

def estimate(b, j, k, t, misses=2):
    trace = sum(max(0, b-2*i + (j-1-i) - 4*(k-i)) for i in range(t))
    residual = sum(max(0, b-2*t-i - 4*max(0, k-t-i) - misses*max(0, k-i))
                   for i in range(j-t))
    return trace + residual

assert [estimate(10, 3, 2, t) for t in range(3)] == [11, 9, 11]
assert nullity(10, 3, [2]*6) == 9
assert [nullity(8, 2, [1]*4 + [k]*2) for k in (2, 1, 0)] == [5, 9, 11]
assert estimate(10, 3, 2, 1, misses=0) == 15

from itertools import combinations, product
checked = 0
for xs in combinations(range(p), 6):
    for hit in combinations(xs, 4):
        off = sorted(set(xs) - set(hit))
        for a, b in product(range(1, p), repeat=2):
            points = [(x, x*x % p) for x in hit]
            points += [(x, (x*x+d) % p) for x, d in zip(off, (a, b))]
            assert nullity(10, 3, [2]*6) == 9
            assert nullity(8, 2, [1]*4 + [2]*2) == 5
            checked += 1
assert checked == 3780
print(checked, "configurations checked")
```

### What transfers

In [gunjoh001’s 69.86 entry](../submissions/a8a6ea55.md), read [the two sets in the graph bound](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Mix86Graph.lean#L117-L126). The calculation above specializes the dimensions to one quadratic graph, six distinct abscissas and order two. A general rational graph needs its own denominator and divisibility arguments. A single successful slice also leaves the other slices and the global counting budget to check.

[Cooper, Harbourne and Teitler](../papers/CHT11.md) treat sequences of residuals with respect to projective hyperplanes. Their Hilbert function for the points measures the dimensions imposed by the conditions. Here the unknown is the complementary dimension in a restricted monomial space. [Lee and O’Sullivan](../papers/LO08.md) give generators for the common-multiplicity interpolation module. The unequal orders in the quotient are the extra feature to track.

**Next experiment.** Compare every allowed number of restrictions with exact ranks for graphs of degree three, keeping the two groups of points separate. If a numerator and denominator share a factor, reduce the graph first and recheck incidences.

## What a proof needs

Prove that the restriction kernel is divisible by the primitive graph and that the quotient retains the required orders at every miss. Check the new supports, all slices and both interval endpoints.

**When to stop.** Discard a proposed schedule if even its exact slice dimensions exceed the budget, or if denominators or vanished leading terms invalidate the claimed support bounds.

## Source trail

- [CHT11](../papers/CHT11.md) · Combinatorial bounds on Hilbert functions of fat points in projective space
- [LO08](../papers/LO08.md) · List decoding of Reed–Solomon codes from a Gröbner basis perspective
- [KMV11](../papers/KMV11.md) · The Re-Encoding Transformation in Algebraic List-Decoding of Reed–Solomon Codes

## Compare these submissions

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Hasse derivatives and intersection length](../submissions/78870eea.md) · GordoAR · 69.50 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Concepts

[What survives division by a graph?](../concepts/residuals.md) · [Which way does a rank bound go?](../concepts/rank.md) · [Multiplicity and common factors](../concepts/multiplicity.md)
