---
id: rank-sweep
title: Can ten blocks pay for nine fewer agreements?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- DKLP20
- DPS15
- DPS17
- benchmark
submissions:
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
relations:
- rel: cites
  target: papers/DKLP20.md
- rel: cites
  target: papers/DPS15.md
- rel: cites
  target: papers/DPS17.md
- rel: cites
  target: papers/benchmark.md
- rel: extends
  target: leads/scalar-blocks.md
- rel: extends
  target: concepts/rank-profile.md
- rel: derives-from
  target: submissions/8991a39f.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Can ten blocks pay for nine fewer agreements?

**Two numerical checks, Lean certificates open**

**Update for edition 022** (Yukon snapshot 2026-12-20 07:43 UTC): the accepted frontier is now [70.29 bits](../results.md). This page describes the state at 69.87.

Ten blocks save 67 rank units beyond the public 69.89 estimate. This clears the scalar inequality at 179,536 agreements. The full scan identifies a limit of the same source at 69.93.

## First test

Generate the eight independent relations for (58,20) and verify their products and free coordinates before reading the result for the other nine blocks.

## What the numbers or hypotheses say

The [69.89 source](../submissions/8991a39f.md) assigns 580,189 units to its scalar prefix. A scan over its 5,989 blocks gives **579,910**, a difference of **279**. The ten blocks below account for the 67 units needed to move this particular inequality to 69.90.

The [public verifier](https://github.com/proximity-prize/proximity-prize/actions/runs/49702502116) stopped when Lean could not create a thread. There was no mathematical verdict. The two programs below test finite-field matrices independently. Neither program checks the full soundness claim.

## A ten-block experiment

The [scalar step](https://github.com/proximity-prize/proximity-prize/blob/d4f404e5fa811582f0cb36d64e233d9683f368dc/ProximityPrize/SubmissionLower/ScalarSource6978.lean#L32-L42) requires a strictly positive surplus. Write A for agreements and R for the sum of the block bounds. In this source the surplus equals

```text
77 × A × 25,580 + 523,510 − 262,144 × R − 131,071 × 1,537,715.
```

At A = 179,536 the submitted cap gives −17,506,711. Recovering 66 units leaves −205,207. With 67 units the surplus is **56,937**. A rank unit is worth 262,144 here.

| Block (q,u) | Rows × columns | Old cap | New cap | Side of kernel | Vectors | Net saving |
| --- | --- | ---: | ---: | --- | ---: | ---: |
| 51, 26 | 272 × 273 | 272 | 264 | left | 8 | 8 |
| 52, 25 | 272 × 269 | 269 | 261 | right | 8 | 8 |
| 53, 24 | 272 × 265 | 265 | 258 | right | 7 | 7 |
| 54, 24 | 256 × 265 | 256 | 249 | left | 7 | 7 |
| 58, 20 | 256 × 243 | 242 | 235 | right | 8 | 7 |
| 50, 27 | 272 × 276 | 272 | 266 | left | 6 | 6 |
| 54, 23 | 272 × 260 | 260 | 254 | right | 6 | 6 |
| 57, 22 | 240 × 255 | 240 | 234 | left | 6 | 6 |
| 59, 19 | 256 × 236 | 236 | 230 | right | 6 | 6 |
| 60, 20 | 225 × 243 | 225 | 219 | left | 6 | 6 |

Why 68 vectors for 67 units? [Block (58,20)](https://github.com/proximity-prize/proximity-prize/blob/d4f404e5fa811582f0cb36d64e233d9683f368dc/ProximityPrize/SubmissionLower/Rank87E58_20.lean#L24) already has a one-unit improvement. Replace its certificate with eight independent directions. Combining the two certificates without verifying independence would double count the first direction.

For the smaller side of each block the program constructs a basis of the kernel by eliminating columns in order. It checks both a zero product and an identity submatrix. These are the mathematical conditions behind [rank_of_dots](https://github.com/proximity-prize/proximity-prize/blob/d4f404e5fa811582f0cb36d64e233d9683f368dc/ProximityPrize/SubmissionLower/Rank87Core.lean#L62-L84). Every check uses integer arithmetic modulo 2,130,706,433. Run the snippets separately under Python 3.10 or later, with assertions enabled.

```python
from math import comb

p = 2130706433

def matrix(q,u):
    rows,cols = [],[]
    for b in range(q+1):
        for c in range(q-b+1):
            a = q-b-c
            if 32-u <= b+2*c+3*a < 109-u:
                rows.append((a,b,c))
            if c <= 14 and 32-u <= b+2*c <= 32 and b+c <= min(32,79-q//2):
                cols.append((a,b,c))
    def coef(a,b,c,A,B,C):
        return 0 if b<B or c<C else (-1)**(c-C)*comb(A,b-B)*comb(A-b+B,c-C)
    m = [[coef(*r,*s) for s in cols] for r in rows]
    return m if len(rows)>=len(cols) else list(zip(*m))

def witnesses(m):
    # Use the smaller side for columns. The free coordinates form an identity block.
    rows = [[x%p for x in r] for r in m]
    basis = {}
    for j in range(len(rows[0])):
        pos = next((i for i,r in enumerate(rows) if r[j]),None)
        if pos is None:
            continue
        v = rows.pop(pos)
        a = pow(v[j],-1,p)
        v = [x*a%p for x in v]
        basis[j] = v
        for i,r in enumerate(rows):
            if r[j]:
                s = r[j]
                rows[i][j:] = [(x-s*y)%p for x,y in zip(r[j:],v[j:])]
    free = [j for j in range(len(m[0])) if j not in basis]
    vec = []
    for j in free:
        x = [0]*len(m[0])
        x[j] = 1
        for i in reversed(basis):
            x[i] = -sum(t*u for t,u in zip(basis[i],x))%p
        assert all(x[i]==int(i==j) for i in free)
        assert all(sum(t*u for t,u in zip(r,x))%p==0 for r in m)
        vec.append(x)
    return free,vec

targets = [(51,26),(52,25),(53,24),(54,24),(58,20),
           (50,27),(54,23),(57,22),(59,19),(60,20)]
gain = 0
for q,u in targets:
    m = matrix(q,u)
    free,vec = witnesses(m)
    bound = len(m[0])-len(free)
    old = 242 if (q,u)==(58,20) else len(m[0])
    gain += old-bound
    print(q,u,'new cap',bound,'vectors',len(vec),'saving',old-bound)
assert gain == 67
def margin(A,cap):
    return 77*A*25580+523510-262144*cap-131071*1537715
assert margin(179536,580189-gain) == 56937
assert margin(179536,580189-gain+1)<0
```

For a Lean test, map triples back to the ordered axes in [ScalarCore6978](https://github.com/proximity-prize/proximity-prize/blob/d4f404e5fa811582f0cb36d64e233d9683f368dc/ProximityPrize/SubmissionLower/ScalarCore6978.lean#L36-L67) before exporting residues. This script numbers triples by increasing b, then c. The Lean row index groups by c first. A dot product certificate must use the same permutation on the retained coordinates and the free ones.

## One matrix for each q

Fix q and form the matrix before choosing u. A row is a triple (a,b,c) with sum q. Write t = b + 2c + 3a. A column is a triple (A,B,C) with the same sum and weight w = B + 2C. Keep C ≤ 14, w ≤ 32 and B + C ≤ min(32, 79 − ⌊q/2⌋). This last cut first matters at q = 96.

At index u the row test is 32 − u ≤ t < 109 − u. Columns satisfy w ≥ 32 − u. Sort the rows by increasing t and the columns by decreasing w. There are two cases.

* If q + u ≥ 32, the lower row test is automatic because t ≥ q. Each block is a leading rectangle of this one matrix. Ties in a weight are always taken together.
* If q + u < 32, match each selected column to the row with its own triple. That row passes the lower test because t ≥ w, and the upper test follows from t ≤ 3q and u < 32 − q. On those rows and columns the diagonal is one. Off the diagonal, nonzero entries require b ≥ B and c ≥ C, so ordering both axes by b + c gives a triangular matrix. All selected columns are independent.

The [rank profile matrix](../concepts/rank-profile.md) records the rank of each leading rectangle by counting pivots. In this implementation every incoming row loses its earlier pivot entries using only preceding rows. Restricting to a column prefix preserves those row operations. A pivot beyond the prefix leaves a zero row there. The remaining rows have distinct leftmost nonzero positions, hence are independent. This also explains why sorting the two axes in the specified directions matters.

## Audit all 106 grades

The following scan includes the 120 exceptions in the [allowance table](https://github.com/proximity-prize/proximity-prize/blob/d4f404e5fa811582f0cb36d64e233d9683f368dc/ProximityPrize/SubmissionLower/ScalarGrade6978.lean#L40-L163), in source order. It compares the computed rank with the assigned cap on every block, including those with a Hall cut. Allow about a minute for the full scan.

```python
from math import comb

p = 2130706433

def profile(q):
    points = [(q-b-c,b,c) for c in range(q+1) for b in range(q-c+1)]
    # List of weighted rows and columns. Retain the source cut at q >= 96.
    rows = sorted((b+2*c+3*a,a,b,c) for a,b,c in points if b+2*c+3*a<109)
    cols = sorted(((B+2*C,A,B,C) for A,B,C in points
                   if C<=14 and B+2*C<=32 and B+C<=min(32,79-q//2)), reverse=True)
    basis = {}
    piv = []
    for t,a,b,c in rows:
        if len(basis) == len(cols):
            break
        x = [((-1)**(c-C)*comb(A,a)*comb(A-a,b-B)) % p
             if B<=b and C<=c else 0 for _,A,B,C in cols]
        for i in range(len(x)):
            if not x[i]:
                continue
            if i not in basis:
                inv = pow(x[i],-1,p)
                basis[i] = [(v*inv) % p for v in x[i:]]
                piv.append((t,cols[i][0]))
                break
            scale = x[i]
            x[i:] = [(v-scale*z) % p for v,z in zip(x[i:],basis[i])]
    for u in range(109-q):
        r = sum(32-u<=t<109-u for t,*_ in rows)
        c = sum(w>=32-u for w,*_ in cols)
        if q+u < 32:
            # Each selected column has a triangular witness at the same triple.
            rank = c
        else:
            rank = sum(t<109-u and w>=32-u for t,w in piv)
        assert 0 <= rank <= min(r,c)
        yield (q,u,r,c,rank)

data = list(profile(58))
assert len(data) == 51
assert data[20] == (58,20,256,243,235)
assert data[21] == (58,21,240,249,231)
print(data[20:22])

# (q, u, cap) in the order of the 120 exceptions at d4f404e5.
exc = [
    (68,14,184), (65,16,198), (70,13,173), (63,17,209), (66,15,194), (62,18,213),
    (67,15,187), (60,19,224), (75,10,148), (59,20,228), (72,12,163), (64,17,201),
    (56,22,243), (73,11,159), (61,19,216), (69,14,176), (64,16,205), (61,18,220),
    (71,12,170), (57,21,239), (74,11,152), (58,21,231), (55,23,246), (66,16,190),
    (69,13,180), (58,20,242), (99,1,13), (98,1,15), (95,2,30), (94,2,33),
    (92,3,44), (91,3,48), (89,4,60), (100,1,9), (86,5,78), (97,1,19),
    (96,2,26), (88,4,65), (104,0,0), (103,0,2), (102,1,3), (101,1,7),
    (93,3,40), (93,2,36), (90,4,55), (87,5,72), (84,6,91), (102,0,3),
    (96,1,21), (90,3,52), (103,1,2), (101,0,5), (100,2,9), (98,2,18),
    (97,2,23), (105,0,0), (104,1,0), (102,2,3), (100,0,6), (95,1,24),
    (94,3,36), (92,2,39), (91,4,50), (88,5,66), (85,6,84), (82,7,104),
    (101,2,7), (99,2,15), (99,0,8), (87,4,70), (85,5,84), (83,6,98),
    (105,1,0), (104,2,0), (103,2,2), (98,0,9), (95,3,32), (94,1,26),
    (92,4,45), (89,5,60), (89,3,56), (86,6,77), (83,7,96), (81,7,112),
    (80,8,117), (102,3,3), (100,3,9), (98,3,17), (97,0,11), (96,3,27),
    (91,2,42), (79,8,126), (105,2,0), (104,3,0), (103,3,2), (101,3,7),
    (99,3,14), (97,3,23), (96,0,12), (93,4,40), (93,1,28), (90,5,54),
    (87,6,70), (84,7,88), (81,8,108), (78,9,130), (105,3,0), (104,4,0),
    (102,4,3), (100,4,8), (98,4,15), (96,4,24), (95,0,14), (94,4,35),
    (91,5,48), (88,6,63), (85,7,80), (82,8,99), (79,9,120), (77,9,140),
]
given = {(q,u):k for q,u,k in exc}
assert len(given)==120
raw = cap = exact = count = 0
gains = []
for q in range(106):
    for _,u,r,c,z in profile(q):
        count += 1
        k = given.get((q,u),min(r,c))
        assert z <= k <= min(r,c)
        raw += min(r,c)
        cap += k
        exact += z
        if k>z:
            gains.append((k-z,q,u,k,z))
assert (count,raw,cap,exact)==(5989,580894,580189,579910)
assert len(gains)==117 and sum(v[0] for v in gains)==279
print(count,raw,cap,exact,len(gains))
print(sorted(gains,key=lambda t:-t[0])[:10])
for bits,A in [(6989,179545),(6990,179536),(6991,179526),(6992,179516),(6993,179506)]:
    assert ((A-1)**12800 << bits) < 262144**12800 <= (A**12800 << bits)
    s = 77*A*25580+523510-262144*cap-131071*1537715
    need = max(0,1+(-s)//262144)
    print(bits,A,need,s+262144*(cap-exact))
```

| Quantity | Units |
| --- | ---: |
| Sum of smaller dimensions | 580,894 |
| After the 94 Hall cuts | 580,407 |
| After the 26 explicit kernel caps | 580,189 |
| Sum of ranks from the sweep | 579,910 |
| Blocks with slack | 117 |

The additional savings are concentrated. Eight units occur in two blocks and seven in three. Six more occur in each of seven blocks. The best nine blocks together save 61, so ten is the minimum number of improved blocks for 67 units if all other estimates stay fixed.

| Target | Agreements | Further units needed | Surplus with R = 579,910 |
| --- | ---: | ---: | ---: |
| 69.89 | 179,545 | 0 | 73,358,405 |
| 69.90 | 179,536 | 67 | 55,631,465 |
| 69.91 | 179,526 | 142 | 35,934,865 |
| 69.92 | 179,516 | 218 | 16,238,265 |
| 69.93 | 179,506 | 293 | −3,458,335 |

The last line gives a stopping point. Squeezing the ranks of these exact blocks has a ceiling. To reach 69.93 with this scalar argument, change the source or the other terms. Even for 69.90 the proof still needs a certified radius, the remaining degree estimates and every height interval.

## What changed since 69.87

The [previous calculation](scalar-blocks.md) singled out fourteen blocks for 76 extra rank units. The first 26 allowances at this revision include all fourteen and realize all 76. Their total gain over the seven earlier caps is 151. Of those 26 allowances, 25 agree with dense elimination. The exception is (58,20).

<details>
<summary>Reproduce the 26-block comparison in both orientations</summary>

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

# The first 26 allowances in ScalarGrade6978.lean at d4f404e5.
caps = {
    (55,23):246, (56,22):243, (57,21):239, (58,20):242, (58,21):231,
    (59,20):228, (60,19):224, (61,18):220, (61,19):216, (62,18):213,
    (63,17):209, (64,16):205, (64,17):201, (65,16):198, (66,15):194,
    (66,16):190, (67,15):187, (68,14):184, (69,13):180, (69,14):176,
    (70,13):173, (71,12):170, (72,12):163, (73,11):159, (74,11):152,
    (75,10):148
}
prior = {(62,18):213,(63,17):209,(65,16):198,(66,15):194,
         (67,15):195,(68,14):184,(70,13):173}
test14 = set(prior) | {(55,23),(56,22),(57,21),(59,20),
                        (60,19),(64,16),(74,11)}
assert test14 <= set(caps) and len(caps) == 26
used = gain = carry = 0
for q,u in sorted(caps):
    rows,cols = axes(q,u)
    assert all(b+c <= min(32,79-q//2) for a,b,c in cols)
    m = [[entry(x,y) for y in cols] for x in rows]
    r = rank(m)
    assert r == rank(list(zip(*m)))
    top = min(len(rows),len(cols))
    cap = caps[q,u]
    assert r <= cap <= top
    used += top-cap
    gain += cap-r
    if (q,u) in test14:
        carry += prior.get((q,u),top)-cap
    print(q,u,len(rows),len(cols),top,cap,r,cap-r)
print(used,gain,carry)
for bits,A in [(6989,179545),(6990,179536),(6991,179526)]:
    assert ((A-1)**12800 << bits) < 262144**12800 <= (A**12800 << bits)
    margin = slack(A,580407-used)
    need = max(0,1+(-margin)//262144)
    print(bits,A,margin,need)
```

</details>

## What a proof needs

Export the 68 vectors with the correct coordinate order and prove the zero products and independence in Lean. Replace the old (58,20) allowance. Recheck the entire prefix, the radius and the height budgets.

**When to stop.** End this search at an improvement of 279 units for the fixed source. A target needing 293 units requires another change.

## Source trail

- [DPS15](../papers/DPS15.md) · Computing the Rank Profile Matrix
- [DPS17](../papers/DPS17.md) · Fast Computation of the Rank Profile Matrix and the Generalized Bruhat Decomposition
- [DKLP20](../papers/DKLP20.md) · Elimination-based certificates for triangular equivalence and rank profiles
- [benchmark](../papers/benchmark.md) · Proximity Prize — IRS reduction threshold

## Compare these submissions

- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Concepts

[Rank profile matrices](../concepts/rank-profile.md) · [Rank bounds from null vectors](../concepts/nullspace.md) · [Which way does a rank bound go?](../concepts/rank.md)
