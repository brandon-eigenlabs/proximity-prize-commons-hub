---
id: fixed-rank
title: Which field does an orbit test see?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- ALR18
- GK16
- GXY18
submissions:
- 3e5312a2-8066-449b-8f84-e982aba4a916
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- c749f0dd-e9f6-4c22-922f-825cca413a4b
relations:
- rel: cites
  target: papers/ALR18.md
- rel: cites
  target: papers/GK16.md
- rel: cites
  target: papers/GXY18.md
- rel: extends
  target: concepts/fixed-field.md
- rel: extends
  target: leads/folded.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Which field does an orbit test see?

**Sharp in the example, open for the benchmark**

When does evaluating a family on complete orbits detect symbolic independence? The answer depends on the scalar field, the automorphism and the supported degrees.

## First test

Take the scaling X ↦ 2X over the seven-element field. For the columns 1 and f, find the lowest degree at which both nonzero orbits lose rank although f lies outside the fixed field.

## What the numbers or hypotheses say

**A pair can be independent over the constants and dependent over the fixed field.** A different pair can pass the symbolic test and lose rank at every nonzero seed. These failures occur at different steps of a folded rank argument.

### Three ways to measure rank

Work in $L=\mathbf F_7(X)$ and let $\sigma(X)=2X$. Since 2 has order three, $T=X^3$ is fixed. Every element of $L$ has a unique expression $A(T)+XB(T)+X^2C(T)$ over $\mathbf F_7(T)$. Indeed, powers of $X$ with distinct residues modulo three cannot cancel after we clear denominators, and $X^3=T$ bounds the extension degree by three. Applying $\sigma$ multiplies the last two terms by 2 and 4. The fixed field is therefore $K=\mathbf F_7(T)$.

For the columns 1 and $f$, compare three tests.

1. **Over the constants.** The pair is independent whenever $f$ is nonconstant.
2. **Over the fixed field.** The pair is independent precisely when $f$ lies outside $K$. The first two rows of the automorphism Moore matrix have determinant $f(2X)-f(X)$, which detects this condition.
3. **After evaluation.** On the full orbit of a nonzero seed $x$, read the three rows $(1,f(x)),(1,f(2x)),(1,f(4x))$. The rank drops to one exactly when all three values agree.

| Second column | Rank over $\mathbf F_7$ | Rank over $K$ | Orbit of 1 | Orbit of 3 |
| --- | ---: | ---: | ---: | ---: |
| $X^3$ | 2 | 1 | 1 | 1 |
| $X^4-X$ | 2 | 2 | 1 | 2 |
| $X^7-X$ | 2 | 2 | 1 | 1 |

The two orbits are $\{1,2,4\}$ and $\{3,6,5\}$. On the first, $T=1$. On the second, $T=-1$. Thus $X(T-1)$ vanishes on the first orbit and takes three different values on the second. The final row of the table follows from $x^7=x$ for every element of the base field.

### An exact cutoff for this test

On either orbit the three distinct inputs give an invertible Vandermonde matrix with columns $1,X,X^2$. The second column of the test is constant there exactly when $B(T)=C(T)=0$ at that orbit's value of $T$.

If $\deg f\le 6$, then $B,C$ have degree at most one. Losing **both** orbits forces each to vanish identically, so $f$ lies in $K$. Degree seven is the first degree at which the two-orbit test can miss fixed-field independence. The last row of the table witnesses the failure.

For a small exhaustive count, take degree at most five, so $A,B,C$ are all affine. There are $7^6=117649$ polynomials. Exactly 49 lose both orbits, because only $A$ is free. At a specified orbit, two independent scalar conditions leave $7^4$ possibilities. Exactly $2(7^4-49)=4704$ lose one orbit. The remaining 112896 retain rank two on both.

```python
from collections import Counter
from itertools import product

# X -> 2X has two orbits on the nonzero elements of F_7.
orbits = ((1, 2, 4), (3, 6, 5))

def value(f, x):
    v = 0
    for c in reversed(f):
        v = (v * x + c) % 7
    return v

def collapsed(f, orbit):
    return len({value(f, x) for x in orbit}) == 1

def fixed(f):
    return all(c == 0 for i, c in enumerate(f) if i % 3)

def lost(f):
    return sum(collapsed(f, orbit) for orbit in orbits)

counts = Counter()
for f in product(range(7), repeat=6):
    n = lost(f)
    # With degree <= 5, losing both orbits detects fixed-field dependence.
    assert (n == 2) == fixed(f)
    counts[n] += 1

assert counts == {0: 112896, 1: 4704, 2: 49}
assert lost((0, 6, 0, 0, 1)) == 1          # X^4 - X
larger = (0, 6, 0, 0, 0, 0, 0, 1)          # X^7 - X
assert lost(larger) == 2 and not fixed(larger)
print([counts[i] for i in range(3)])
```

### Connection to the proof

In [count_symbols](https://github.com/proximity-prize/proximity-prize/blob/e3cdf02171fe2d11c6ef3fce5801bd989d929b80/ProximityPrize/SubmissionLower/Seed6981Factors.lean#L101-L110) the independence hypothesis names the scalar field GenericX. A [later step](https://github.com/proximity-prize/proximity-prize/blob/e3cdf02171fe2d11c6ef3fce5801bd989d929b80/ProximityPrize/SubmissionLower/Seed6981Factors.lean#L195-L205) compares a rank measured over Geom with sizes of independent families over GenericX. This is a useful place to ask which scalar field a proposed determinant would actually test. The [proposal](../submissions/77f6590e.md) failed evaluation. Its status supplies no evidence about this particular step.

For comparison, the [anchor-space calculation](https://github.com/proximity-prize/proximity-prize/blob/cdcad546ae059d43df9a14a106dee5c4c02ba46f/ProximityPrize/SubmissionLower/AnchorDimension82170.lean#L168-L174) in [GordoAR’s accepted work](../submissions/3e5312a2.md) counts basis elements over Geom. Counting that space and evaluating its basis on chosen orbits answer separate questions. Neither source needs the automorphism used here.

Before replacing a basis calculation with an orbit test, identify the fixed field and give an independent bound for the cost of the exceptional orbits. The [two-row example](folded.md) shows why the number of sampled rows also matters. A lower bound from a nonzero minor still leaves any required upper bound on the number of independent constraints to be proved.

## What a proof needs

Identify the base and fixed fields, prove the support bound after projection, and charge all orbits where the determinant vanishes or has a pole.

**When to stop.** Stop if scalar extension destroys independence, or if the available orbits can all lie in the exceptional set.

## Source trail

- [GXY18](../papers/GXY18.md) · Subspace designs based on algebraic function fields
- [ALR18](../papers/ALR18.md) · Generalized Gabidulin codes over fields of any characteristic
- [GK16](../papers/GK16.md) · Explicit subspace designs

## Compare these submissions

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Concepts

[Rank over a fixed field](../concepts/fixed-field.md) · [Which way does a rank bound go?](../concepts/rank.md) · [Interpolation and local rank](../concepts/interpolation.md)
