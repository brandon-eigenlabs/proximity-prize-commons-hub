---
id: shift
title: What does a change of coordinates cost?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- GS99
- KMV11
- NZ14
submissions:
- 225ab0c1-2fe6-4e2c-8a7e-679c99255b1e
- 3ce55748-4ef8-495d-9ea9-4e0a0a980b3e
- 582e3790-36db-40df-8926-8dc9a00e9558
- 597caa19-0eab-456f-ace9-7b86d53d06c5
- 5b6723c7-88c1-4778-9a21-06d1214ccc01
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 6cba90ab-6219-4de3-80af-2e03c43cd7a6
- 77f6590e-28a6-480e-b540-bccd544cf54a
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- ba241ea9-2b2a-4050-bdc1-7dc048d2e49e
- c749f0dd-e9f6-4c22-922f-825cca413a4b
- ea8ee432-4524-45f7-b282-d931cf514264
- efc37876-0811-4612-a92e-0e61e7988f02
relations:
- rel: cites
  target: papers/GS99.md
- rel: cites
  target: papers/KMV11.md
- rel: cites
  target: papers/NZ14.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# What does a change of coordinates cost?

**Worked example and transfer question**

Moving points onto an axis makes their contact conditions independent by coefficient. The allowed monomials can change under the same substitution. This example isolates the cost of that change.

## First test

Over the field of five elements, impose double zeros at (0, 0), (1, 1) and (2, 4) on a polynomial A(X) + B(X)Y. Fix deg B ≤ 3. How does the dimension change when the cap on deg A drops from 5 to 4?

## What the numbers or hypotheses say

Write $G=X(X-1)(X-2)$ and $R=X^2$. The three points have the form $(x,R(x))$. For $Q=A+BY$, put $Y=Z+R(X)$ so the transformed polynomial is $(A+BR)+BZ$.

After the change of coordinates, a double zero at $(x,0)$ forces $(X-x)^2$ to divide the constant coefficient and $X-x$ to divide the coefficient of $Z$. Distinct abscissas let us multiply these factors. [Koetter, Ma and Vardy, Lemma 4 and Corollary 5](../papers/KMV11.md) give the general statement. Here the conditions become

$$
G^2 \mid A+BR,\qquad G\mid B.
$$

The degree of $B$ is at most three, so $B=cG$ for some scalar $c$. Both choices of the cap on $A$ leave $\deg(A+BR)\leq 5$. A nonzero multiple of $G^2$ has degree at least six. Therefore $A=-cGR$.

| Maximum degree of A | Number of coefficients before constraints | Rank of double-zero conditions | Dimension left |
| --- | --- | --- | --- |
| 5 | 10 | 9 | 1 |
| 4 | 9 | 9 | 0 |

At cap five a basis is $G(Y-X^2)$. At cap four its constant term has degree one too high. The leading-coefficient condition $G\mid B$ is unchanged. Counting just that coefficient misses the last restriction.

## Where a shortcut breaks

For the nonzero example, $G^2$ does **not** divide $A=-GX^2$. Cancellation with $BR$ is essential. When applying [Nielsen and Zeh, Lemma 3](../papers/NZ14.md), use the actual highest nonzero index. Shifting all the way to the axis yields a condition on every **transformed** coefficient.

## Connect this calculation to a proof

In [gunjoh001’s public tree](../submissions/6cba90ab.md), compare the [gain bound for a primitive graph](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/R6966ProofPadeRank.lean#L673-L697) with the [joint count of coefficient positions](https://github.com/proximity-prize/proximity-prize/blob/9c7c362a582c7106bd85640fba438f18586a3d84/ProximityPrize/SubmissionLower/Link09Pole.lean#L1889-L1935). The graph estimate has a contact hypothesis. The position count has separate degree and index cutoffs. To combine ideas from the two arguments, identify a common vector space, prove injectivity of the change of variables and bound the support of its image. A rational graph can have poles, and two different ordinates over the same abscissa cannot both be shifted to zero this way.

An open test is to choose a two-row degree region from an actual graph argument. Compute its image after translation. Does intersecting the image with the coefficient divisibility constraints save a dimension over a rectangular enclosure once the original caps are imposed?

<details>
<summary>Check both ranks with Python 3.8 or newer</summary>

```python

"""Check the dimension at three double points over F_5, using elementary row operations."""
def rank_mod_five(columns):
    rows = [list(row) for row in zip(*columns)]
    pivot = 0
    for j in range(len(columns)):
        i = next((i for i in range(pivot, len(rows)) if rows[i][j] % 5), None)
        if i is None:
            continue
        rows[i], rows[pivot] = rows[pivot], rows[i]
        inv = pow(rows[pivot][j], -1, 5)
        for k in range(pivot + 1, len(rows)):
            scale = inv * rows[k][j]
            rows[k] = [(v - scale*w) % 5 for v, w in zip(rows[k], rows[pivot])]
        pivot += 1
    return pivot

def column(i, j):
    values = []
    for x in range(3):
        y = x*x % 5
        values.extend([x**i*y**j, i*x**max(i-1, 0)*y**j, j*x**i])
    return values

for bound in [4, 5]:
    columns = [column(i, 0) for i in range(bound+1)] + [column(i, 1) for i in range(4)]
    rank = rank_mod_five(columns)
    print(bound, len(columns), rank, len(columns) - rank)
    assert rank == 9 and len(columns) - rank == bound - 4


```

</details>

## What a proof needs

Prove the transformation is invertible on the relevant space or give a one-way inclusion sufficient for the rank inequality.

**When to stop.** Reject a dimension claim if the transformed support exceeds the claimed cap or the saving disappears after undoing the substitution.

## Source trail

- [KMV11](../papers/KMV11.md) · The Re-Encoding Transformation in Algebraic List-Decoding of Reed–Solomon Codes
- [NZ14](../papers/NZ14.md) · Multi-trial Guruswami–Sudan decoding for generalised Reed–Solomon codes
- [GS99](../papers/GS99.md) · Improved Decoding of Reed-Solomon and Algebraic-Geometry Codes

## Compare these submissions

- [Two auxiliary interpolation spaces at different seed degrees](../submissions/efc37876.md) · BitWonka · 69.66 bits · accepted
- [Grouping factors by their first cut](../submissions/3ce55748.md) · using-system · 69.73 bits · accepted
- [Quadratic maxima and scheduling large imports](../submissions/582e3790.md) · Mahmoud514 · 69.82 bits · accepted
- [What changed between two 69.85 attempts?](../submissions/5b6723c7.md) · gunjoh001 · 69.85 bits · accepted
- [Two restrictions on exceptional factors](../submissions/6cba90ab.md) · gunjoh001 · 69.83 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Four-jet descent at agreement 179,633](../submissions/225ab0c1.md) · SinatrasC · failed · 69.80 claimed
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [Shrinking the quotient space at each multiplicity](../submissions/597caa19.md) · Mahmoud514 · failed · 69.82 claimed
- [Extending the low window with a pole-polynomial power](../submissions/ba241ea9.md) · gopikannappan · failed · 69.82 claimed
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · validating · 69.87 claimed
- [Moving the first height boundary to 2,418](../submissions/ea8ee432.md) · gunjoh001 · failed · 69.85 claimed

## Concepts

[Polynomial translation in interpolation](../concepts/shift.md) · [Projection, slopes and seed degrees](../concepts/geometry.md) · [Interpolation and local rank](../concepts/interpolation.md)
