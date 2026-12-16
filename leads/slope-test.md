---
id: slope-test
title: When does one ordinate determine a slope?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- Chu06
- Ram56
- benchmark
- mathlib-deriv
submissions:
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
relations:
- rel: cites
  target: papers/Chu06.md
- rel: cites
  target: papers/Ram56.md
- rel: cites
  target: papers/benchmark.md
- rel: cites
  target: papers/mathlib-deriv.md
- rel: extends
  target: concepts/separability.md
- rel: derives-from
  target: submissions/a8a6ea55.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# When does one ordinate determine a slope?

**First-order examples checked, transfer to a counting bound open**

Can an ordinate determine which slopes to count? A derivative gives one candidate at each simple root. Specializing the coefficients can turn a simple root into a multiple one.

## First test

Compute the two slopes of Y² − t at t = 1 over the field of five elements. Then compare the first-order and second-order calculations for Y² − t² at the crossing.

## What the numbers or hypotheses say

The [accepted 69.86 argument](../submissions/a8a6ea55.md) offers two useful places to start. The [projected product](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Fast029.lean#L1006-L1012) is separable after mapping coefficients to the field of seed fractions. Separately, a [calculation of derivatives](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/R6966ProofGenericPhysicalCentre.lean#L33-L48) starts with an equation for a first derivative and propagates it to polynomial evaluations. Can we derive the first equation at each point we want to count?

## What one root determines

Hold the seed coordinates constant. Write $D$ for differentiation in the parameter $t$, so $D(t)=1$. For a polynomial $f(Y)$, write $f^D$ for applying $D$ to the coefficients and $f_Y$ for differentiating in $Y$. At a root $y$, a compatible slope $s$ must solve

$$ f^D(y) + f_Y(y)s = 0. $$

If $f_Y(y)\ne 0$, division gives exactly one possible value. This is a statement **per root**. For $Y^2-t$ at $t=1$ over $\mathbb F_5$, the two roots 1 and 4 give slopes 3 and 2, respectively. Counting the whole fibre as a single object would already be wrong.

A quick check over a function field uses [Ramanathan, pp. 61–62](../papers/Ram56.md). A separable minimal polynomial determines how a derivation extends. For the corresponding quotient argument see [Churchill, pp. 15–17](../papers/Chu06.md). For an explicit failure in characteristic $p$, see Keith Conrad’s [Example B.9](https://kconrad.math.uconn.edu/blurbs/galoistheory/separable2.pdf#page=12).

## What can go wrong after evaluation?

Try the first-order substitution $t\mapsto t+\epsilon$, $Y\mapsto y+s\epsilon$, where $\epsilon^2=0$. The table counts **points** $(t,y)$ with $f(t,y)=0$ over $\mathbb F_5$, grouped by the number of slopes that survive. It covers all 25 pairs for each equation.

| Equation | No slope | One slope | All five slopes |
| --- | ---: | ---: | ---: |
| $Y^2-t$ | 1 | 4 | 0 |
| $Y^2-t^2$ | 0 | 8 | 1 |
| $(Y-t)^2$ | 0 | 0 | 5 |
| $Y^5-t$ | 5 | 0 | 0 |

For $Y^2-t$, the point $(0,0)$ gives $-1=0$. A root exists there, but the parameter cannot move to first order with $D(t)=1$.

For $Y^2-t^2$, the factors are distinct over $\mathbb F_5(t)$. They meet at $(0,0)$, where the first-order test admits all five slopes. Substituting $y=st$ into the exact equation instead gives $s^2=1$ for a linear branch. Only two extend. Keeping the degree-two term detects the difference.

Squaring $Y-t$ hides the only actual branch even away from a crossing. And $Y^5-t$ has zero formal derivative in $Y$ everywhere while its coefficient derivative is $-1$. These two examples distinguish an equation that loses all slope information from one that forbids every slope.

## Before counting a saving

1. Specify the base field, which coordinates are constant, and how the marked point gives the displayed equation. In Lean the [chain rule](../papers/mathlib-deriv.md) already includes both terms.
2. Check separability over the field where the calculation occurs. When passing to specialized points, control vanished denominators and simultaneous zeros of $f$ and $f_Y$. The [resultant](../concepts/resultant.md) can help identify the exceptional parameters.
3. Count actual projected roots and charge any exceptional fibres separately. If a projection permits two slopes, exhibit the relation that excludes one at the relevant point. A formal first-order solution by itself does not prove that a branch exists.

The finite example tests these distinctions. It supplies no numerical saving for the competition.

<details>
<summary>Reproduce the table with Python 3.8 or later</summary>

The columns give the counts for zero, one and five slopes, in that order. Each test expands with dual numbers and compares the answer with the two formal derivatives.

```python
# No dependencies. A pair (a,b) denotes a + b*epsilon with epsilon**2 = 0.
p = 5
relations = {
    "Y^2-t": {(0, 2): 1, (1, 0): -1},
    "Y^2-t^2": {(0, 2): 1, (2, 0): -1},
    "(Y-t)^2": {(0, 2): 1, (1, 1): -2, (2, 0): 1},
    "Y^5-t": {(0, 5): 1, (1, 0): -1},
}

def mul(x, y):
    a, b = x
    c, d = y
    return (a*c % p, (a*d+b*c) % p)

def lift(f, t, y, slope):
    a = b = 0
    for (i, j), c in f.items():
        term = (c, 0)
        for _ in range(i):
            term = mul(term, (t, 1))
        for _ in range(j):
            term = mul(term, (y, slope))
        a += term[0]
        b += term[1]
    return a % p, b % p

def compare(f, t, y):
    # Compute the two formal partial derivatives independently.
    u = sum(c*i*t**(i-1)*y**j for (i,j),c in f.items() if i) % p
    v = sum(c*j*t**i*y**(j-1) for (i,j),c in f.items() if j) % p
    slopes = []
    for s in range(p):
        a, b = lift(f, t, y, s)
        assert b == (u + v*s) % p
        if a == b == 0:
            slopes.append(s)
    if v and lift(f, t, y, 0)[0] == 0:
        assert slopes == [-u * pow(v, -1, p) % p]
    return slopes

for name, f in relations.items():
    counts = {0: 0, 1: 0, p: 0}
    for t in range(p):
        for y in range(p):
            slopes = compare(f, t, y)
            if lift(f, t, y, 0)[0] == 0:
                counts[len(slopes)] += 1
    print(name, list(counts.values()))
assert compare(relations["Y^2-t"], 1, 1) == [3]
assert compare(relations["Y^2-t"], 1, 4) == [2]
assert compare(relations["Y^2-t^2"], 0, 0) == list(range(p))
```

</details>

## What a proof needs

Prove the first-order relation for every point in the intended set. Show that its slope coefficient stays nonzero there, or bound and charge the exceptional part separately. Recompute the total with that charge.

**When to stop.** If a root permits more than one first-order slope, stop using uniqueness there until a further equation or a separate count handles the ambiguity.

## Source trail

- [Ram56](../papers/Ram56.md) · Lectures on the Algebraic Theory of Fields
- [Chu06](../papers/Chu06.md) · Liouville’s Theorem on Integration in Terms of Elementary Functions
- [mathlib-deriv](../papers/mathlib-deriv.md) · Differentiating polynomial evaluations in Mathlib
- [benchmark](../papers/benchmark.md) · Proximity Prize — IRS reduction threshold

## Compare these submissions

- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · validating · 69.87 claimed

## Concepts

[When a root fixes a derivative](../concepts/separability.md) · [Projection, slopes and seed degrees](../concepts/geometry.md)
