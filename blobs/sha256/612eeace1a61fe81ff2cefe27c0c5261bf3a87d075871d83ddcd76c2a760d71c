---
id: scalar-blocks
title: Which blocks cover ten fewer agreements?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- DK14
- DKLP20
- benchmark
submissions:
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- be03bbed-d82a-47f2-b06f-199d027593f5
relations:
- rel: cites
  target: papers/DK14.md
- rel: cites
  target: papers/DKLP20.md
- rel: cites
  target: papers/benchmark.md
- rel: extends
  target: concepts/nullspace.md
- rel: extends
  target: submissions/5f282a0b.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Which blocks cover ten fewer agreements?

**Fourteen predictions matched in a later source, full proof unjudged**

**Update for edition 023** (Yukon snapshot 2026-12-20 15:30 UTC): the accepted frontier is now [70.30 bits](../results.md). This page describes the state at 69.87.

Which individual scalar blocks can pay for ten fewer agreements? Compare the caps in the 69.87 submission with the ranks over the challenge field. Account for an existing witness before adding its replacement.

## First test

Start with block (67,15). Compute the rank and compare the nine-dimensional left nullspace with the single direction already used. Then check all eight proposed changes to the prefix sum.

## What the numbers or hypotheses say

The [later 69.89 attempt](../submissions/8991a39f.md) includes all fourteen blocks below. The [new calculation](rank-sweep.md) checks the 76-unit prediction and locates the remaining slack.

The [accepted 69.87 proof](../submissions/5f282a0b.md) saves 67 units in a bound on the rank of the first 106 groups of scalar interpolation constraints. That puts the scalar step just above zero. There is a further saving of **76** in eight blocks of the same matrix. At the agreement count for 69.88, that leaves **256,029** units of dimension. Dropping one of the 76 would leave a deficit of **6,115**.

This calculation concerns the scalar step alone. A 69.88 proof would still need the rank certificates in Lean, a radius, and the remaining extraction and counting arguments at the new agreement count.

## What one rank unit buys

For the parameters of [this source](https://github.com/proximity-prize/proximity-prize/blob/30f6cea9f729d98393a08bd5c4e77d5e91a79d31/ProximityPrize/SubmissionLower/ScalarSource6978.lean#L30-L45), the surplus at agreement A and prefix rank bound R is

```text
77 × A × 25,580 + 523,510 − 262,144 × R − 131,071 × 1,537,715.
```

It must be positive. Lowering A by one costs 1,969,660. Lowering R by one recovers 262,144. The ratio explains why 67 units suffice for the last nine agreements but ten more agreements require 76.

| Agreements | Prefix bound | Surplus | Meaning |
| ---: | ---: | ---: | --- |
| 179,574 | 580,407 | 192,977 | Earlier parameters |
| 179,565 | 580,407 | −17,533,963 | Old estimate at the new cut |
| 179,565 | 580,340 | 29,685 | Submitted seven-block improvement |
| 179,555 | 580,340 | −19,666,915 | Keep the same source at 69.88 |
| 179,555 | 580,265 | −6,115 | A saving of 75 falls short |
| 179,555 | 580,264 | 256,029 | A saving of 76 suffices for this step |

## Where the 76 come from

A block has indices q and u. Its signed grade in the [definition of the matrix](https://github.com/proximity-prize/proximity-prize/blob/30f6cea9f729d98393a08bd5c4e77d5e91a79d31/ProximityPrize/SubmissionLower/PortFoundation.lean#L600-L609) is u − 32. The coefficient field has prime order 2,130,706,433. For these q, the [extra column cut](https://github.com/proximity-prize/proximity-prize/blob/30f6cea9f729d98393a08bd5c4e77d5e91a79d31/ProximityPrize/SubmissionLower/ScalarCore6978.lean#L19-L26) retains the entire block. The program checks this for every column.

The [submitted table](https://github.com/proximity-prize/proximity-prize/blob/30f6cea9f729d98393a08bd5c4e77d5e91a79d31/ProximityPrize/SubmissionLower/ScalarGrade6978.lean#L23-L125) uses the smaller dimension unless an explicit entry applies. This table lists every proposed change to that bound. There is one overlap with the seven submitted certificates.

| q | u | Rows × columns | Submitted cap | Computed rank | Additional saving |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 55 | 23 | 256 × 260 | 256 | 246 | 10 |
| 56 | 22 | 256 × 255 | 255 | 243 | 12 |
| 57 | 21 | 256 × 249 | 249 | 239 | 10 |
| 59 | 20 | 240 × 243 | 240 | 228 | 12 |
| 60 | 19 | 240 × 236 | 236 | 224 | 12 |
| 64 | 16 | 225 × 213 | 213 | 205 | 8 |
| 67 | 15 | 196 × 204 | 195 | 187 | 8 |
| 74 | 11 | 156 × 164 | 156 | 152 | 4 |
| | | | | **Total** | **76** |

[Block (67,15)](https://github.com/proximity-prize/proximity-prize/blob/30f6cea9f729d98393a08bd5c4e77d5e91a79d31/ProximityPrize/SubmissionLower/Rank87E67_15.lean) already has one certified left null vector. A basis of the left kernel has nine elements. Replacing the existing proof by a nine-vector certificate earns eight more units. Counting all nine again would double count the first saving. The other six submitted caps equal the computed ranks.

## Reproduce the rank calculation

Run this with Python 3.9 or later. It constructs the triples from the row and column predicates, evaluates each entry by binomial coefficients and performs elimination modulo the prime in both orientations. The first seven output rows correspond to the submitted certificates. The remaining seven are new blocks. Each line gives q, u, row count, column count, cap, rank and extra saving.

```python
from math import comb

p = 2130706433

def axes(q, u):
    g = u - 32
    triples = [(q-b-c,b,c) for c in range(q+1) for b in range(q-c+1)]
    rows = [(a,b,c) for a,b,c in triples if 0 <= g+b+2*c+3*a < 77]
    cols = [(a,b,c) for a,b,c in triples
            if q<=105 and c<=14 and b+2*c<=32 and 0<=g+b+2*c]
    return rows,cols

def entry(row,col):
    a,b,c = row
    A,B,C = col
    if b<B or c<C or a+(b-B)+(c-C)!=A:
        return 0
    return (-1)**(c-C)*comb(A,a)*comb(A-a,b-B)

def rank(matrix):
    basis = {}
    for row in matrix:
        while True:
            i = next((i for i,x in enumerate(row) if x % p), None)
            if i is None:
                break
            if i not in basis:
                c = pow(row[i], -1, p)
                basis[i] = [(x*c) % p for x in row]
                break
            c = row[i]
            row = [(x-c*y) % p for x,y in zip(row,basis[i])]
    return len(basis)

def slack(agreement, bound):
    return 77*agreement*25580+523510-262144*bound-131071*1537715

# Caps are the entries in ScalarGrade at the pinned revision.
caps = {(62,18):213,(63,17):209,(65,16):198,(66,15):194,
        (67,15):195,(68,14):184,(70,13):173}
extra = [(55,23),(56,22),(57,21),(59,20),(60,19),(64,16),(74,11)]
used = gain = 0
for q,u in list(caps)+extra:
    rows,cols = axes(q,u)
    assert all(b+c <= min(32,79-q//2) for a,b,c in cols)
    # Full and cut column sets coincide in this range.
    m = [[entry(x,y) for y in cols] for x in rows]
    r = rank(m)
    assert r == rank(list(zip(*m)))
    ceiling = min(len(rows),len(cols))
    cap = caps.get((q,u),ceiling)
    assert r <= cap <= ceiling
    used += ceiling-cap
    gain += cap-r
    print(q,u,len(rows),len(cols),cap,r,cap-r)
assert (used,gain)==(67,76)
assert slack(179565,580340) == 29685
assert slack(179565,580341) == -232459
assert slack(179564,580340) == -1939975
for bits,A in [(6987,179565),(6988,179555)]:
    assert ((A-1)**12800 << bits) < 262144**12800 <= (A**12800 << bits)
assert slack(179555,580340-gain)>0>=slack(179555,580341-gain)
print(slack(179555,580340),slack(179555,580340-gain),slack(179555,580341-gain))
```

## Turning the calculation into evidence for a proof

For each matrix with m rows and n columns choose the smaller side. If m ≤ n, exhibit m − r independent vectors on the left. If n < m, exhibit n − r on the right. Eliminate once more on the chosen kernel basis so a square submatrix is the identity. Then check the matrix products and the identity submatrix over the prime field. The [rank lemma](https://github.com/proximity-prize/proximity-prize/blob/30f6cea9f729d98393a08bd5c4e77d5e91a79d31/ProximityPrize/SubmissionLower/Rank87Core.lean#L62-L84) uses exactly these two facts. An upper bound suffices even when the verifier never proves equality of ranks.

[Interactive rank certificates](../papers/DK14.md) and [rank profiles](../papers/DKLP20.md) offer other ways to organize the search. Their randomized verification steps would need a separate argument to give a closed proof. Here the table can be checked by fixed finite identities. A useful comparison is the number of nonzero field elements and the kernel replay time for two bases of the same nullspace.

## What a proof needs

Exhibit full-rank matrices of null vectors for the eight blocks. Verify their products, their pivot submatrices and the new prefix sum over the specified prime. Account separately for every interval of the extraction proof.

**When to stop.** If any cap changes, recompute the total. A net gain of 75 rank units fails by 6,115 at this cut with these parameters.

## Source trail

- [DK14](../papers/DK14.md) · Essentially optimal interactive certificates in linear algebra
- [DKLP20](../papers/DKLP20.md) · Elimination-based certificates for triangular equivalence and rank profiles
- [benchmark](../papers/benchmark.md) · Proximity Prize — IRS reduction threshold

## Compare these submissions

- [Extending the transition with a fixed low-height endpoint](../submissions/be03bbed.md) · Meganpark980320 · 69.79 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Concepts

[Rank bounds from null vectors](../concepts/nullspace.md) · [Which way does a rank bound go?](../concepts/rank.md) · [One budget for two errors](../concepts/budget.md)
