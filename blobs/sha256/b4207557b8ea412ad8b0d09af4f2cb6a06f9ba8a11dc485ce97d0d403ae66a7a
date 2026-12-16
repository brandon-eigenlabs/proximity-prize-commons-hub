---
id: two-boxes
title: How much do two excluded regions overlap?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- BD18
- GMP19
submissions:
- 225ab0c1-2fe6-4e2c-8a7e-679c99255b1e
- 3ce55748-4ef8-495d-9ea9-4e0a0a980b3e
- 582e3790-36db-40df-8926-8dc9a00e9558
- 597caa19-0eab-456f-ace9-7b86d53d06c5
- 5b6723c7-88c1-4778-9a21-06d1214ccc01
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 6cba90ab-6219-4de3-80af-2e03c43cd7a6
- 78870eea-f2c7-46bf-990f-c2d7c9d44bfc
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- ba241ea9-2b2a-4050-bdc1-7dc048d2e49e
- c749f0dd-e9f6-4c22-922f-825cca413a4b
- ea8ee432-4524-45f7-b282-d931cf514264
- efc37876-0811-4612-a92e-0e61e7988f02
relations:
- rel: cites
  target: papers/BD18.md
- rel: cites
  target: papers/GMP19.md
- rel: extends
  target: concepts/footprint.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# How much do two excluded regions overlap?

**Sharp finite example and an open transfer question**

Two independent cubics have at most 13 common zeros on a 5 by 6 grid. Inclusion and exclusion make the overlap visible. A similar issue arises when two restrictions eliminate possible quotient shapes.

## First test

Check 45 leading-term pairs. Then identify which restrictions on a quotient can hold at the same time.

## What the numbers or hypotheses say

### A count where the overlap matters

Take the grid $\{0,1,2,3,4\}\times\{0,1,2,3,4,5\}$ over $\mathbb F_7$. How many of these 30 points can be common zeros of two linearly independent polynomials of degree at most three?

**Thirteen.** One example is $f=x(x-1)(x-2)$ and $g=x(x-1)y$. The first two columns give twelve points. The remaining point is $(2,0)$. The polynomial supports differ, so neither polynomial is a scalar multiple of the other.

For the upper bound choose a graded monomial order. Row reduction gives a basis of the two-dimensional space with distinct leading monomials. It preserves the common zeros. Each leading exponent $(i,j)$ removes all exponents $(u,v)$ in the grid box with $u\ge i$ and $v\ge j$. The [footprint bound](../concepts/footprint.md) limits the number of common zeros by the size of the complement of the union.

| Leading exponent | Removed exponents | Size |
| --- | --- | ---: |
| $(3,0)$ | $u\ge 3$ | 12 |
| $(2,1)$ | $u\ge 2$ and $v\ge 1$ | 15 |
| Both restrictions | $u\ge 3$ and $v\ge 1$ | 10 |

Thus the complement has size $30-12-15+10=13$. The overlap term is essential. Theorem 3.9 of [Beelen and Datta](../papers/BD18.md) shows that the two leading exponents used here minimize the union. The short exhaustive check below gives an independent calculation in this small case.

<details>
<summary>Check all 45 unordered pairs in Python</summary>

```python
from itertools import combinations, product

box = set(product(range(5), range(6)))
exponents = [(i, j) for i, j in sorted(box) if i + j <= 3]

def survivors(pair):
    return {(x, y) for x, y in box
            if all(x < i or y < j for i, j in pair)}

pairs = list(combinations(exponents, 2))
assert len(pairs) == 45
assert max(len(survivors(p)) for p in pairs) == 13
assert len(survivors([(3, 0), (2, 1)])) == 13
common = {(x, y) for x, y in box
          if x * (x-1) * (x-2) % 7 == 0
          and x * (x-1) * y % 7 == 0}
assert common == survivors([(3, 0), (2, 1)])
print(len(common))
```
</details>

### What does this suggest for the prize?

The [69.85 construction](../submissions/5b6723c7.md) uses a choice between finding an auxiliary equation and continuing to another layer. A count of excluded quotient shapes is conditional on which earlier choices have failed. Try recording each excluded set of monomials in one fixed basis on the same branch of the argument. If two restrictions really hold there, compute the size of their union and the remaining dimension.

A Cartesian grid is a strong assumption. The two seed coordinates of a prize label are related by Frobenius. There is no reason to treat these labels as every point on a product of two independent sets. Also, an upper bound on the number of common zeros differs from a bound on the dimension of a space of quotient polynomials. The example gives a check on the combinatorics. A proof of the connection to a particular quotient space remains open.

## What a proof needs

Produce two simultaneous relations in one ideal and one term order, with distinct leading exponents and controlled boundary terms.

**When to stop.** Stop if dependence collapses the two constraints, or the union of boxes leaves too many standard monomials.

## Source trail

- [BD18](../papers/BD18.md) · Generalized Hamming weights of affine Cartesian codes
- [GMP19](../papers/GMP19.md) · Bounding the Number of Common Zeros of Multivariate Polynomials and Their Consecutive Derivatives

## Compare these submissions

- [Hasse derivatives and intersection length](../submissions/78870eea.md) · GordoAR · 69.50 bits · accepted
- [Two auxiliary interpolation spaces at different seed degrees](../submissions/efc37876.md) · BitWonka · 69.66 bits · accepted
- [Grouping factors by their first cut](../submissions/3ce55748.md) · using-system · 69.73 bits · accepted
- [Quadratic maxima and scheduling large imports](../submissions/582e3790.md) · Mahmoud514 · 69.82 bits · accepted
- [What changed between two 69.85 attempts?](../submissions/5b6723c7.md) · gunjoh001 · 69.85 bits · accepted
- [Two restrictions on exceptional factors](../submissions/6cba90ab.md) · gunjoh001 · 69.83 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Four-jet descent at agreement 179,633](../submissions/225ab0c1.md) · SinatrasC · failed · 69.80 claimed
- [Shrinking the quotient space at each multiplicity](../submissions/597caa19.md) · Mahmoud514 · failed · 69.82 claimed
- [Extending the low window with a pole-polynomial power](../submissions/ba241ea9.md) · gopikannappan · failed · 69.82 claimed
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · validating · 69.87 claimed
- [Moving the first height boundary to 2,418](../submissions/ea8ee432.md) · gunjoh001 · failed · 69.85 claimed

## Concepts

[Footprints and high-order zeros](../concepts/footprint.md) · [Interpolation and local rank](../concepts/interpolation.md) · [Projection, slopes and seed degrees](../concepts/geometry.md)
