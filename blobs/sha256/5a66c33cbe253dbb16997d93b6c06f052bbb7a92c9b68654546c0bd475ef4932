---
id: pole-minors
title: Do the highest grades give a nonzero minor?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- AK11
- Goem15
- JNSV16
- JNSV16P
- benchmark
submissions:
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- be03bbed-d82a-47f2-b06f-199d027593f5
relations:
- rel: cites
  target: papers/AK11.md
- rel: cites
  target: papers/Goem15.md
- rel: cites
  target: papers/JNSV16.md
- rel: cites
  target: papers/JNSV16P.md
- rel: cites
  target: papers/benchmark.md
- rel: extends
  target: concepts/weighted-columns.md
- rel: derives-from
  target: submissions/a8a6ea55.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Do the highest grades give a nonzero minor?

**Exact small examples checked, formal transfer open**

A degree bound selects the largest column grades. Some choices force the determinant to vanish. For the pole matrix the best nonzero minor can be found by counting ranks at successive grade thresholds.

## First test

Take B = 10, J = 4 and offset 13. Verify that the first ten columns in descending grade have rank eight, then check that one grade-eight column completes the basis.

## What the numbers or hypotheses say

At $B=10$, $J=4$, offset $t=13$, the nine highest-grade columns can score 68 after the row weights are deducted. They are dependent. The best nonzero minor scores **67**.

This is a way to tighten one estimate in the [accepted 69.86 proof](../submissions/a8a6ea55.md). Its [pole matrix](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/HighCore82258Source.lean#L2270-L2301) has a special form. Every term in a fixed full-size minor carries the same power of the polynomial variable. We can decide whether that power survives by testing a matrix of field elements.

## A nine-row example

Think of a column's grade as its value. To maximize the total, scan the grades from high to low and keep a column only if it increases the rank. This is the [linear matroid greedy algorithm](../papers/Goem15.md). At each threshold it keeps exactly the rank of all columns seen so far.

| Grades available | Columns seen | Rank | Newly kept |
|---|---:|---:|---:|
| 10 | 5 | 5 | 5 |
| 10 and 9 | 10 | 8 | 3 |
| 10, 9 and 8 | 15 | 9 | 1 |

The nine row grades sum to 18. Ignoring dependence gives $5\cdot10+4\cdot9-18=68$. Taking the ranks into account gives $5\cdot10+3\cdot9+8-18=67$. At offset 10 the same caps give twenty rows and both calculations give 100.

## Counting the rank without elimination

Here is a derivation for the [specific matrix in the source](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/HighCore82258Source.lean#L2026-L2040). Use integers $B\ge 2J\ge2$ and $0\le t<B+2J$. Write

$$M=B+2J-t,\quad L=\max(0,J-t),\quad U=\min(J,M-1).$$

Columns have indices $(q,j)$ with $L\le j\le\min(q,U)$ and $q\le B$. For row grade $L\le r\le\min(B,M-1)$ let $h_r=\min(r,U)$ and $u_r=\min(h_r-L+1,M-r)$. There are $u_r$ rows $(r,i)$, numbered from zero. The matrix entry when $j\le r\le q$ is

$$\binom ji\binom{q-j}{r-j}\,z^{q-r}.$$

Other entries vanish. Every nonzero determinant term has exponent $\sum q-\sum r$, so evaluating at $z=1$ detects precisely the nonzero full-size minors.

1. **Record the coefficients.** At $z=1$ the entry is the coefficient of $x^{r-i}y^i$ in $(1+x)^{q-j}(x+y)^j$. Keep monomials of ordinary degree at most $B$, weighted degree less than $M$ with weights 1 and 2, and $y$-degree at most $U$. For this step also keep the redundant rows at each grade. When $L=0$ these are already the specified rows. When $L>0$, rows with $r<L$ vanish. At each remaining $r$, the coefficients as functions of $j$ contain the factors $\binom ji$. Restricted to $L\le j\le h_r$, the first $h_r-L+1$ such functions form a basis by the consecutive Pascal determinant. Additional rows give no rank.
2. **Reverse the grades.** Divide every column by the unit $(1+x)^B$. Set $s=(1+x)^{-1}-1$ and $v=y/(1+x)$. This invertible substitution preserves the three truncations. Its inverse is $x=-s/(1+s)$ and $y=v/(1+s)$. The columns become $(1+s)^{B-q}(v-s)^j$.
3. **Take the highest $n$ grades.** For fixed $j$, the exponents $B-q$ run from 0 through $\min(n-1,B-j)$. The unitriangular binomial transform replaces these powers by $s^\ell$ over the same interval. Now each column $s^\ell(v-s)^j$ has a single ordinary degree $r=\ell+j$. In that block $j$ runs consecutively from $\max(L,r-n+1)$ to $h_r$.
4. **Count independent columns.** Up to row and column signs the block entries are $\binom ji$. The first $d$ rows and any $d$ consecutive columns have determinant 1 before those signs. Subtract neighboring columns and apply Pascal's identity inductively. Thus a block contributes the smaller of its row and column counts. This also works in positive characteristic.

Write $(a)_+=\max(0,a)$. The resulting rank for the highest $n$ grades is

$$R_n=\sum_r \min\{u_r,(n-r+h_r)_+\}.$$

At full rank, block $r$ has first contributed at column grade $B-r+h_r$ and has contributed once at each of $u_r$ consecutive grades. Subtract the original row weights. The largest degree of a nonzero full-size minor is therefore

$$D=\sum_r\left[u_r(B-r+h_r)-\binom{u_r}{2}-ru_r\right].$$

The [existing upper bound](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/HighCore82258Source.lean#L2508-L2536) remains valid. It allows the largest grades without asking whether their columns are independent. The change of variables and the closed sum above are a proposed refinement for this matrix. They are separate from the cited algorithms for polynomial module bases.

## Size of the effect

A [public interpolation request](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Mid80_OrdSources.lean#L105-L107) uses $B=4102$ and $J=900$. Summing the two formulas over 5,902 offsets gives the following comparison.

| Quantity | Value |
|---|---:|
| Existing moment | 7,853,838,208,996 |
| Proposed sum of maximal minor degrees | 7,849,383,791,304 |
| Difference | 4,454,417,692 |
| Offsets with a strict saving | 1,793 |

That is about 0.057% of the moment. It does **not** give a corresponding percentage gain in soundness. A transfer would have to use the smaller bound specifically where a minor is known to be nonzero, carry it through the local pole tests, and check the final budget. The large calculation evaluates the formulas. It does not row-reduce matrices of that size.

<details>
<summary>Reproduce the checks with Python 3.8 or later</summary>

For $2\le B\le12$, $1\le J\le\lfloor B/2\rfloor$ and every offset, this script compares exact column elimination with the formula at every grade threshold. Across the three prime fields there are 1,467 instances. All agreed, with 57 strict improvements over the grade-only bound. Set `LARGE = True` and rerun the script to evaluate the larger example.

```python
"""Check pole matrix suffix ranks over prime fields. No external packages."""
from math import comb


def check(B, J, M, p):
    assert 1 <= J <= B // 2 and 1 <= M <= B + 2 * J
    L, U = max(0, M - B - J), min(J, M - 1)
    # Offset t = B + 2J - M. L and U bound the second column index.
    rows = [(r, i) for r in range(L, min(B + 1, M))
            for i in range(min(min(r, U) - L + 1, M - r))]
    basis = {}

    def insert(v):
        for a, c in enumerate(v):
            if c == 0:
                continue
            if a not in basis:
                basis[a] = [(u * pow(c, -1, p)) % p for u in v]
                return True
            v[:] = [(u - c * w) % p for u, w in zip(v, basis[a])]
        return False

    predicted = []
    got = []
    degrees = []
    for n in range(1, B + 2 * J + 1):
        q = B + 1 - n
        for j in range(L, min(q, U) + 1):
            v = [comb(j, i) * comb(q - j, r - j) % p
                 if j <= r <= q else 0 for r, i in rows]
            if insert(v):
                degrees.append(q)
        count = sum(min(M - r, max(0, min(r, U) - max(L, r - n + 1) + 1))
                    for r in range(L, min(M, B + 1)))
        predicted.append(count)
        got.append(len(basis))
    assert got == predicted and got[-1] == len(rows), (B, J, M, p)
    naive, exact = closed(B, J, M)
    shift = sum(r for r, _ in rows)
    assert exact == sum(degrees) - shift <= naive
    if M >= 2 * J:
        assert naive == exact
    return len(rows), got[:M // 2 + 1], naive, exact


def closed(B, J, M):
    L, U = max(0, M - B - J), min(J, M - 1)
    need = exact = row_weight = 0
    for r in range(L, min(B + 1, M)):
        h = min(r, U)
        u = min(h - L + 1, M - r)
        need += u
        row_weight += r * u
        exact += u * (B - (r - h)) - u * (u - 1) // 2
    naive = 0
    for q in range(B, L - 1, -1):
        size = min(need, min(q, U) - L + 1)
        naive += size * q
        need -= size
        if not need:
            break
    assert need == 0
    return naive - row_weight, exact - row_weight


for M in (5, 8):
    print(M, check(10, 4, M, 17))
tests = gaps = 0
for p in (17, 101, 2130706433):
    for B in range(2, 13):
        for J in range(1, B // 2 + 1):
            for M in range(1, B + 2 * J + 1):
                _, _, bound, degree = check(B, J, M, p)
                tests += 1
                gaps += (degree < bound)
print(tests, "tests,", gaps, "strict gaps")

# Optional larger example. This evaluates the two sums, without elimination.
LARGE = False
if LARGE:
    B, J = 4102, 900
    pairs = [closed(B, J, M) for M in range(1, B + 2 * J + 1)]
    a, b = map(sum, zip(*pairs))
    print(a, b, a - b, sum(x > y for x, y in pairs))
```

</details>

## What a proof needs

Prove the rank formula under the actual offset limits. Apply the sharper estimate only to minors with a nonzero determinant. Measure the effect on the full interpolation inequality.

**When to stop.** If the greedy basis achieves the original degree at a given offset, no improvement can come from changing just the column choice there.

## Source trail

- [Goem15](../papers/Goem15.md) · Matroid optimization
- [AK11](../papers/AK11.md) · A parametric approach to list decoding of Reed-Solomon codes using interpolation
- [JNSV16](../papers/JNSV16.md) · Computing minimal interpolation bases
- [JNSV16P](../papers/JNSV16P.md) · Fast Computation of Minimal Interpolation Bases in Popov Form for Arbitrary Shifts
- [benchmark](../papers/benchmark.md) · Proximity Prize — IRS reduction threshold

## Compare these submissions

- [Extending the transition with a fixed low-height endpoint](../submissions/be03bbed.md) · Meganpark980320 · 69.79 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · validating · 69.87 claimed

## Concepts

[Choosing independent columns of maximum weight](../concepts/weighted-columns.md) · [Which way does a rank bound go?](../concepts/rank.md)
