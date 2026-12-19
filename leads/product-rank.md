---
id: product-rank
title: How many independent products can two planes give?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- BSZ17V
- BSZ18K
- EKL09
submissions:
- 3e5312a2-8066-449b-8f84-e982aba4a916
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- c749f0dd-e9f6-4c22-922f-825cca413a4b
relations:
- rel: cites
  target: papers/BSZ17V.md
- rel: cites
  target: papers/BSZ18K.md
- rel: cites
  target: papers/EKL09.md
- rel: extends
  target: concepts/product-spaces.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# How many independent products can two planes give?

**Two complete finite enumerations and an open transfer question**

Two binary planes have four basis products. Their span can have dimension two, three or four. Which maps in an interpolation argument retain a field multiplication structure, and which estimates improve if that structure is known?

## First test

Enumerate the 25,250 ordered pairs in the two examples. Then write the actual linear map in the proposed application and check which direction of the inequality would save a coefficient.

## What the numbers or hypotheses say

### Two planes in a finite field

Choose two binary planes $A,B$ inside a field $L$. Each plane is a two-dimensional vector space over $\mathbb F_2$. The multiplication map sends $A\otimes B$ to $L$. Its image $V$ is the span of the products. Four basis products give an upper bound of four. How small can the rank be?

| Field | Planes | Ordered pairs | Rank 2 | Rank 3 | Rank 4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| $\mathbb F_{16}$ | 35 | 1,225 | 25 | 450 | 750 |
| $\mathbb F_{32}$ | 155 | 24,025 | 0 | 4,805 | 19,220 |

For the first row, let $t$ be a root of $t^4+t+1$ and let $H$ be the subfield with four elements. Here are three pairs that realize every possible rank.

| $A$ | $B$ | A basis for the product span |
| --- | --- | --- |
| $H$ | $H$ | $1,t^5$ |
| $\langle 1,t\rangle$ | $\langle 1,t\rangle$ | $1,t,t^2$ |
| $\langle 1,t\rangle$ | $\langle 1,t^2\rangle$ | $1,t,t^2,t^3$ |

**Why exactly 25 pairs?** Divide each plane by one of its nonzero elements. This scales the product span and preserves its dimension. The normalized planes both contain $1$, so each lies in the normalized product span. If the rank is two, all three spaces coincide. This common plane contains the products of its elements. Multiplication by any nonzero element is injective, hence surjective on the plane. It follows that the plane is a field. Conversely, any two scalar multiples of $H$ have product rank two. There are $15/3=5$ such planes and $5^2=25$ ordered pairs.

The second row has no rank-two pairs. A degree-two subfield would force two to divide five by the tower law. In the rank-three case, [the linear Vosper theorem](../papers/BSZ17V.md) applies. Both planes have a basis of the form $g,gr$ for a common ratio $r$, allowing the scalar $g$ to vary between planes. Conversely, common ratios give rank at most three. Each plane has 31 distinct nonzero scalar multiples, since a nontrivial stabilizer would act through a larger subfield. Thus $155\cdot31=4{,}805$ ordered pairs attain rank three.

### What could transfer to a proof?

[The order-90 interpolation proof](../submissions/3e5312a2.md) needs an upper bound on the rank of a constraint map. [The filtered construction](../submissions/c749f0dd.md) also prices individual layers. These are comparison points for the direction of the inequality. Neither comparison establishes that a layer is a field product.

* To use a **lower** bound on a product span, identify an image or quotient in which independent elements are useful. Give a linear map and prove the resulting inequality in the required direction.
* To save constraints by an **upper** bound, exhibit a dependency or a proper containing space. The four independent products in the first row show why a dimension count alone can fail.
* Check the ring where multiplication occurs. A local jet algebra may have nonzero elements with zero product. The injectivity argument above then fails. Even for a field quotient, account for the kernel of the map to that quotient.

For the general minimum see [Eliahou, Kervaire and Lecouvey](../papers/EKL09.md). [Bachoc, Serra and Zémor](../papers/BSZ18K.md) explain how a stabilizing field can be fixed for a whole family of small products with one factor held constant.

### Reproduce the table

The program encodes polynomial coefficients as bits. It verifies invertibility for every nonzero element, enumerates each plane once, computes every product span and tests the two characterizations above. It uses $t^4+t+1$ and $t^5+t^2+1$ in the order shown.

```python
from collections import Counter
from itertools import combinations, product

def experiment(d, f):
    # Addition is XOR. Reduce t^d using the low bits of f.
    size = 1 << d
    F = range(size)
    units = range(1, size)

    def multiply(x, y):
        z = 0
        while y:
            if y & 1:
                z ^= x
            y >>= 1
            x <<= 1
            if x >= size:
                x ^= f
        return z

    mul = [[multiply(x, y) for y in F] for x in F]
    assert all(sorted(mul[x]) == list(F) for x in units)

    def span(vectors):
        V = {0}
        for v in vectors:
            V |= {v ^ x for x in V}
        return frozenset(V)

    planes = {span([x, y]) for x, y in combinations(units, 2)}
    assert len(planes) == (size - 1) * (size - 2) // 6
    ratios = {V: {r for r in units if r != 1 and
                  any(mul[r][x] in V for x in V if x)} for V in planes}
    subfield = frozenset(x for x in F if mul[x][mul[x][mul[x][x]]] == x)
    lines = {frozenset(mul[u][x] for x in subfield) for u in units}
    counts = Counter()
    for A, B in product(planes, repeat=2):
        V = span(mul[x][y] for x in A if x for y in B if y)
        h = len(V).bit_length() - 1
        assert 1 << h == len(V)
        assert (h == 2) == (A in lines and B in lines)
        if d == 5:
            assert (h == 3) == bool(ratios[A] & ratios[B])
        counts[h] += 1
    print(size, len(planes), [counts[r] for r in (2, 3, 4)])

experiment(4, 0b10011)
experiment(5, 0b100101)
```

The last column lists the numbers of ordered pairs at ranks two, three and four.

```text
16 35 [25, 450, 750]
32 155 [0, 4805, 19220]
```

## What a proof needs

Identify the two factors over one base field, prove that the relevant multiplication takes place in a field, and give a linear inclusion or quotient that yields the needed direction of the estimate.

**When to stop.** Stop if there are unaccounted zero divisors, if the field quotient loses an uncontrolled kernel, or if only a lower bound is obtained where an upper bound is needed.

## Source trail

- [EKL09](../papers/EKL09.md) · On the product of vector spaces in a commutative field extension
- [BSZ18K](../papers/BSZ18K.md) · Revisiting Kneser’s Theorem for Field Extensions
- [BSZ17V](../papers/BSZ17V.md) · An analogue of Vosper’s theorem for extension fields

## Compare these submissions

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Concepts

[What is the rank of a product of two spaces?](../concepts/product-spaces.md) · [Which way does a rank bound go?](../concepts/rank.md) · [Interpolation and local rank](../concepts/interpolation.md)
