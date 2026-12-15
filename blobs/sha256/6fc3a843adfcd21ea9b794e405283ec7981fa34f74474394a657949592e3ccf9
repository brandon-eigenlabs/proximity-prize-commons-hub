---
id: boundary
title: When is a torus count enough?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- PS08
- Roj99
submissions:
- 6cba90ab-6219-4de3-80af-2e03c43cd7a6
- 78870eea-f2c7-46bf-990f-c2d7c9d44bfc
- c749f0dd-e9f6-4c22-922f-825cca413a4b
- efc37876-0811-4612-a92e-0e61e7988f02
relations:
- rel: cites
  target: papers/PS08.md
- rel: cites
  target: papers/Roj99.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# When is a torus count enough?

**Worked example and transfer question**

Multiplication by a monomial leaves the zero set unchanged where every coordinate is invertible. An affine count may change. Find the lost point and work out exactly which assumption removed it.

## First test

Over the field of seven elements take f = X²Y − 1 and g = XY² − 1. Compare the systems (f, g) and (Xf, Yg), first with both coordinates nonzero and then on the entire plane.

## What the numbers or hypotheses say

### Three torus points, four affine points

The torus consists of pairs with X and Y both nonzero. In the first system, both equations force that condition. Divide X²Y by XY² to get X/Y = 1. Substitution leaves X³ = 1. Its three roots in the field of seven elements give exactly **(1, 1), (2, 2) and (4, 4)**.

The second system agrees with the first on the torus. On the line X = 0, the second equation reduces to −Y = 0. On Y = 0, the first reduces to −X = 0. Their union contributes one new point, **(0, 0)**. At the origin the two linear terms are −X and −Y, so the extra intersection is simple.

On a torus solution the Jacobian determinant of (f, g) is 3X²Y², which is nonzero in characteristic seven. Multiplying the equations by X and Y scales the determinant there by XY. All four points of the second system are simple, even after passing to the algebraic closure. This argument also explains why a count of distinct field elements is sufficient for this example.

### What the degree data retained

The Newton polytopes of f and g are segments from the origin to (2, 1) and (1, 2). Adding them gives a parallelogram of area |2·2 − 1·1| = 3. The mixed volume in the root-counting convention is 3. Multiplication by a monomial translates a Newton polytope. It preserves this mixed volume.

| Estimate or count | (f, g) | (Xf, Yg) |
| --- | ---: | ---: |
| Product of total degrees | 9 | 16 |
| Bidegree bound on the product of projective lines | 5 | 10 |
| Mixed volume for the torus | 3 | 3 |
| Actual number of affine points | 3 | 4 |

For bidegrees (a, b) and (c, d), the middle estimate is ad + bc. The second pair has bidegrees (3, 1) and (1, 3). Both systems have finite intersection. The table compares the estimates with the direct calculation above.

### Try it on a proof

Take [the four-jet proof](../submissions/c749f0dd.md). In [Solve12Head](https://github.com/proximity-prize/proximity-prize/blob/abfd53ebf9d686e3ec83832a383f3244ceb4244a/ProximityPrize/SubmissionLower/Solve12Head.lean#L4-L11) the order of truncation, summation and rounding affects the price. In [Merge03Price.grouped](https://github.com/proximity-prize/proximity-prize/blob/abfd53ebf9d686e3ec83832a383f3244ceb4244a/ProximityPrize/SubmissionLower/Merge03Price.lean#L87-L94) labels are assigned to individual primes. Pick a proposed division in such a counting argument. Record the points where its denominator vanishes, including singular points and intersections between components. Which existing term covers each label? Can it be charged twice?

This is a way to test a proposed improvement. It gives no evidence of a missed point in the submitted proof.

<details>
<summary>Reproduce the field calculation in Python</summary>

```python
from itertools import product
def roots(scaled):
    out = set()
    for x, y in product(range(7), repeat=2):
        f, g = x*x*y - 1, x*y*y - 1
        if scaled:
            f, g = x*f, y*g
        if f % 7 == g % 7 == 0:
            out.add((x, y))
    return out

plain = roots(False)
assert plain == {(1, 1), (2, 2), (4, 4)}
assert roots(True) == plain | {(0, 0)}
assert all((3*x*x*y*y) % 7 for x, y in plain)
```

</details>

## What a proof needs

List the strata on the axes, charge each solution to one stratum, then compare the combined bound to the affine estimate.

**When to stop.** Reject any count that misses an axial solution, double counts an exceptional curve or cannot save a unit after the boundary cost.

## Source trail

- [Roj99](../papers/Roj99.md) · Toric intersection theory for affine root counting
- [PS08](../papers/PS08.md) · A refinement of the Bernštein–Kušnirenko estimate

## Compare these submissions

- [Hasse derivatives and intersection length](../submissions/78870eea.md) · GordoAR · 69.50 bits · accepted
- [Two auxiliary interpolation spaces at different seed degrees](../submissions/efc37876.md) · BitWonka · 69.66 bits · accepted
- [Two restrictions on exceptional factors](../submissions/6cba90ab.md) · gunjoh001 · 69.83 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted

## Concepts

[Mixed volume and coordinate boundaries](../concepts/mixed.md) · [Projection, slopes and seed degrees](../concepts/geometry.md)
