---
id: determinant-order
title: What does a double root of the resultant buy?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- LN25
- PS08
submissions:
- 225ab0c1-2fe6-4e2c-8a7e-679c99255b1e
- 3e5312a2-8066-449b-8f84-e982aba4a916
- 597caa19-0eab-456f-ace9-7b86d53d06c5
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 6cba90ab-6219-4de3-80af-2e03c43cd7a6
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 78870eea-f2c7-46bf-990f-c2d7c9d44bfc
- 7c653bba-3e00-45cc-b35b-879422265b70
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- c749f0dd-e9f6-4c22-922f-825cca413a4b
- d48e9844-0958-4985-b7df-d5e0adb8992b
- ea8ee432-4524-45f7-b282-d931cf514264
- efc37876-0811-4612-a92e-0e61e7988f02
relations:
- rel: cites
  target: papers/LN25.md
- rel: cites
  target: papers/PS08.md
- rel: extends
  target: concepts/resultant.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# What does a double root of the resultant buy?

**Checked examples and an open counting question**

Two common roots, one double contact and one intersection at infinity can each contribute two to a resultant order. Which of these contributions can correspond to a marked finite point?

## First test

Fix the projection and compare determinant order, matrix nullity and the number of finite common roots. Test the implied map from the objects being counted to the roots.

## What the numbers or hypotheses say

### Three fibres with determinant order two

Work over $\mathbb F_7$ and eliminate $x$. Write $t$ for the remaining coordinate. In each row the Sylvester determinant vanishes to order two at $t=0$. The number of **distinct finite** common roots is different in every row.

| Pair $(f,g)$ | Determinant | Specialization at $t=0$ | Nullity there |
| --- | --- | --- | --- |
| $x^2-1,\ x^2-1+t$ | $t^2$ | Roots $1,6$ | 2 |
| $x^2-t^2,\ x^2+x-t^2$ | $-t^2$ | Root $0$ | 1 |
| $tx+1,\ tx+1+t(t-1)$ | $t^2(t-1)$ | Both polynomials are the constant $1$ | 1 |

**Two simple points.** Subtract the equations in the first row to get $t=0$. The remaining polynomial factors into two distinct linear terms. The two points each contribute one to the determinant order.

**One double contact.** The second pair gives $x=0$, then $t^2=0$. The quotient has basis $1,t$ with $t^2=0$. This time the two units of length are concentrated at one point.

**An intersection outside the affine chart.** In the third row, keep the original degree one in $x$ when specializing the Sylvester matrix. At $t=0$ its rows both become $(0,1)$. Homogenizing with $x=X/Z$ gives two equations that both reduce to $Z=0$. They meet at $[1:0]$. Rebuilding a degree-zero matrix from the specialized equations would lose that contribution. At $t=1$ there is also an ordinary affine intersection at $x=-1$.

### A test for a proposed counting argument

1. Specify which coordinate the proof eliminates. Remove common curve components first or prove that none exist.
2. Separate fibres on which both leading coefficients vanish. A root outside the chart can exhaust a determinant charge without producing a finite mark.
3. State the quantity being bounded. For a nonzero determinant the nullity at one parameter value is at most its vanishing order. Row reduction at that value yields as many rows divisible by $t-t_0$ as the nullity. Taking determinants proves the inequality.
4. To claim a saving, give an injection or a multiplicity estimate from the actual marked objects. Repeated marks projecting to the same point need a separate argument.

[Lindy and Noferini](../papers/LN25.md) give the module description and the finite and infinite intersection cases. Their theorem uses the algebraic closure for local multiplicities. All roots needed for this example are already rational over the field of seven elements. The [coordinate boundary example](boundary.md) tests a related pitfall for sparse systems.

### Check every specialization

The determinant identities also follow by subtracting the rows coming from $f$ from the corresponding rows coming from $g$. The following program checks all seven parameter values in the field and computes each nullity independently. Its finite evaluation test checks the examples over this field. The algebra above gives the identities as polynomials.

```python
"""Run with Python 3. All coefficients are reduced modulo 7."""
from itertools import permutations

def det(m):
    result = 0
    for perm in permutations(range(len(m))):
        inversions = sum(x > y for i, x in enumerate(perm) for y in perm[i+1:])
        term = (-1)**inversions
        for i, j in enumerate(perm):
            term *= m[i][j]
        result += term
    return result % 7

def rank(m):
    m = [row[:] for row in m]
    r = 0
    for j in range(len(m)):
        k = next((k for k in range(r, len(m)) if m[k][j] % 7), None)
        if k is None:
            continue
        m[r], m[k] = m[k], m[r]
        scale = pow(m[r][j], -1, 7)
        for i in range(r+1, len(m)):
            c = m[i][j] * scale
            m[i] = [(a-c*b) % 7 for a, b in zip(m[i], m[r])]
        r += 1
    return r

def sylvester(f, g):
    n = len(f) - 1
    assert n == len(g) - 1
    return [[0]*j + p + [0]*(n-1-j) for p in (f, g) for j in range(n)]

def value(f, x):
    y = 0
    for c in f:
        y = (y*x + c) % 7
    return y

def systems(t):
    return [
        ([1, 0, -1], [1, 0, t-1], t*t),
        ([1, 0, -t*t], [1, 1, -t*t], -t*t),
        ([t, 1], [t, 1+t*(t-1)], t*t*(t-1)),
    ]

for t in range(7):
    for i, (f, g, expected) in enumerate(systems(t)):
        m = sylvester(f, g)
        assert det(m) == expected % 7
        if t == 0:
            roots = [x for x in range(7) if value(f, x) == value(g, x) == 0]
            corank = len(m) - rank(m)
            assert (roots, corank) == [([1, 6], 2), ([0], 1), ([], 1)][i]
            print(i+1, roots, corank)
```

The output gives the row number, the list of finite common roots and the matrix nullity.

```text
1 [1, 6] 2
2 [0] 1
3 [] 1
```

## What a proof needs

Relate each counted witness to a finite fibre point. Bound multiplicity, points at infinity and any leading-coefficient degeneracy separately.

**When to stop.** Discard a proposed equality if the three order-two fibres have different distinct-root counts under its hypotheses.

## Source trail

- [LN25](../papers/LN25.md) · The Smith form of Sylvester and Bézout matrices for zero-dimensional ideals
- [PS08](../papers/PS08.md) · A refinement of the Bernštein–Kušnirenko estimate

## Compare these submissions

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Hasse derivatives and intersection length](../submissions/78870eea.md) · GordoAR · 69.50 bits · accepted
- [Two coprime cuts on the low-height range](../submissions/7c653bba.md) · BitWonka · 69.61 bits · accepted
- [Two auxiliary interpolation spaces at different seed degrees](../submissions/efc37876.md) · BitWonka · 69.66 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Two restrictions on exceptional factors](../submissions/6cba90ab.md) · gunjoh001 · 69.83 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Four-jet descent at agreement 179,633](../submissions/225ab0c1.md) · SinatrasC · failed · 69.80 claimed
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [Shrinking the quotient space at each multiplicity](../submissions/597caa19.md) · Mahmoud514 · failed · 69.82 claimed
- [Reducing repeated checking in a large multiplicity proof](../submissions/d48e9844.md) · RKursatV · cancelled · 69.82 claimed
- [Moving the first height boundary to 2,418](../submissions/ea8ee432.md) · gunjoh001 · failed · 69.85 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Concepts

[How many roots does a resultant count?](../concepts/resultant.md) · [Mixed volume and coordinate boundaries](../concepts/mixed.md) · [Projection, slopes and seed degrees](../concepts/geometry.md) · [Multiplicity and common factors](../concepts/multiplicity.md) · [Which way does a rank bound go?](../concepts/rank.md)
