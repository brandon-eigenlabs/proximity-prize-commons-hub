---
id: folded
title: Which seeds lose rank?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- BD10
- FG15
- GK16
submissions:
- 3e5312a2-8066-449b-8f84-e982aba4a916
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- c749f0dd-e9f6-4c22-922f-825cca413a4b
relations:
- rel: cites
  target: papers/BD10.md
- rel: cites
  target: papers/FG15.md
- rel: cites
  target: papers/GK16.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Which seeds lose rank?

**Worked calculation and transfer question**

A folded determinant can show independence over a rational function field. The interpolation proof needs a count of conditions across all nodes. Find where the direction of the inequality changes.

## First test

Work over the field of seven elements. Evaluate 1 and X² + 2X at α, 3α and 9α. Which nonzero seeds lose rank with two rows? Does the third row recover it?

## What the numbers or hypotheses say

**The only nonzero bad seed is 3.** Write g(X) = X² + 2X. With columns 1 and g, the determinant of the two rows is

$$
g(3X)-g(X)=X^2+4X=X(X-3) \quad\text{over }\mathbb F_7.
$$

Zero is a root too. It makes the rows equal for every choice of columns, which explains why the nonzero seed restriction in [Forbes and Guruswami](../papers/FG15.md) matters. At α = 3 the two evaluation points are 3 and 2, with g(3) = g(2) = 1. A third point 6 gives g(6) = 6, so the lost dimension returns.

## All 57 planes

How typical is the example? Consider the two-dimensional subspaces of the three-dimensional space of polynomials of degree at most two. Each is the kernel of a nonzero linear form, unique up to scaling. That gives (7³ − 1)/(7 − 1) = 57 planes.

For a fixed nonzero a, a plane loses rank at a precisely when it contains the polynomial (X − a)(X − 3a). This polynomial spans the entire kernel of the two evaluations on the ambient space. In coefficient order its vector is (3a², −4a, 1).

* The six possible vectors determine six distinct projective points. Any three are independent by the Vandermonde determinant. A plane can therefore contain at most two.
* Each pair determines one plane. This gives 15 planes losing a dimension at two different seeds, attaining the r(n − r) = 2 bound for r = 2, n = 3.
* Eight planes contain each point, by counting the lines in the two-dimensional quotient. From the 48 incidences remove the 30 on the 15 two-point planes. This leaves 18 planes with one exceptional seed and 24 with none.

With three rows, the three evaluation points are distinct for every nonzero seed. A polynomial of degree at most two vanishing there is zero. This explains the whole last row of the table.

| Rows | No bad seed | One bad seed | Two bad seeds |
| --- | ---: | ---: | ---: |
| 2 | 24 | 18 | 15 |
| 3 | 57 | 0 | 0 |

## Reproduce the count

Normalize the first nonzero entry of each linear form to 1. Solve for its pivot variable to obtain a basis of its kernel. The script uses only Python’s standard library.

```python
from collections import Counter
from itertools import product

def rank_loss(f, g, seed, rows):
    points = [seed * pow(3, j, 7) % 7 for j in range(rows)]
    values = [(f(x) % 7, g(x) % 7) for x in points]
    u, v = next((p for p in values if p != (0, 0)), (0, 0))
    if (u, v) == (0, 0):
        return 2
    return int(all((u * b - v * a) % 7 == 0 for a, b in values))

def planes():
    for i in range(3):
        for tail in product(range(7), repeat=2-i):
            normal = (0,) * i + (1,) + tail
            yield tuple(lambda x, j=j: x**j - normal[j] * x**i
                        for j in range(3) if j != i)

for rows in (2, 3):
    counts = Counter(sum(rank_loss(f, g, a, rows) for a in range(1, 7))
                     for f, g in planes())
    assert sum(counts.values()) == 57
    print(rows, sorted(counts.items()))

g = lambda x: x*x + 2*x
assert [a for a in range(7) if rank_loss(lambda x: 1, g, a, 2)] == [0, 3]
```

## What would transfer to the prize?

[GordoAR’s contact blocks](../submissions/3e5312a2.md) ask how few independent local constraints an interpolation polynomial has to meet. A nonzero determinant gives a **lower bound** on rank. For this step in the proof, the useful object is an **upper bound** on the rank of the original map. In the example, exhibiting the vanishing quadratic puts a specific vector in its kernel.

To test a proposed saving, write down the map before adding or removing rows. Exhibit independent kernel vectors, including any dependence on the seed. Then sum the resulting bounds over exactly the nodes used in the proof. A rank drop at one seed, or a rank-preserving map on an unrelated space, leaves that sum open.

The computation here is an illustration over seven elements. It establishes no improvement to a certified prize score.

## What a proof needs

Charge exceptional zeros of the determinant, then exhibit independent linear forms across retained node blocks.

**When to stop.** A nonvanishing minor over a rational function field alone cannot close the rank estimate. Stop if the remaining rank falls below the required threshold.

## Source trail

- [BD10](../papers/BD10.md) · Wronskians and Linear Independence
- [GK16](../papers/GK16.md) · Explicit subspace designs
- [FG15](../papers/FG15.md) · Dimension Expanders via Rank Condensers

## Compare these submissions

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Concepts

[Which way does a rank bound go?](../concepts/rank.md) · [Interpolation and local rank](../concepts/interpolation.md)
