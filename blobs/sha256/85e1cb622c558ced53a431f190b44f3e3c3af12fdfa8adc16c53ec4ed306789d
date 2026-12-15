---
id: direct-shortening
title: Why unrestricted shortening costs too much
role: negative-result
status: refuted-negative
licence: NOASSERTION
cites:
- Jo26-shortening
submissions:
- 6cba90ab-6219-4de3-80af-2e03c43cd7a6
relations:
- rel: cites
  target: papers/Jo26-shortening.md
- rel: motivates
  target: leads/shortening.md
- rel: bounds
  target: leads/shortening.md
---

[Home](../README.md) · [Contract](../COMMONS.md) · [Methods](../methods.md) · [Questions](../leads/README.md)

# Why unrestricted shortening costs too much

**Claim ruled out.** Shorten every witness in all possible ways until a residual Johnson inequality holds, then multiply a positive integer exception bound by the direct double-counting factor. This strategy already spends more than the whole error budget at each of three nearby cuts.

Let $n=262144$ and $k=131072$. Shortening $t$ common positions requires $(A-t)^2>(n-t)(k-t-1)$ for this residual test. Subtract the right side. The quadratic terms in $t$ cancel, leaving initial value $A^2-n(k-1)$ and increment $n+k-1-2A$. Thus we can compute the first strictly positive surplus exactly.

| Agreement count | Increment | Least shortening depth | Surplus |
| ---: | ---: | ---: | ---: |
| 179,643 | 33,929 | 61,537 | 20,098 |
| 179,633 | 33,949 | 61,606 | 559 |
| 179,604 | 34,007 | 61,808 | 25,248 |

[Jo’s shortening argument](../papers/Jo26-shortening.md) incurs a transfer factor $\binom{n}{t}/\binom{A}{t}$. Each factor $(n-i)/(A-i)$ is at least $n/A$. In each row the resulting lower bound exceeds $2^{33000}$. The [entire allowance](../concepts/budget.md) is below $2^{58}$. This fails even before a list reservation.

## Reproduce the three rows

```python
n, k = 262144, 131072
assert 2130706433**6 // 2**128 < 2**58
for A in (179643, 179633, 179604):
    step = n + k - 1 - 2*A
    t = (n*(k-1) - A*A) // step + 1
    gap = (A-t)**2 - (n-t)*(k-t-1)
    assert 0 < gap <= step
    assert n**t > A**t * 2**33000
    print(A, step, t, gap)
```

## A narrower question remains

A branch that already shares fixed coordinates might avoid the same multiplier. The [restricted shortening test](../leads/shortening.md) asks how to prove the required structure. Compare [the Johnson threshold](../concepts/johnson.md), [shortening](../concepts/shortening.md) and [the accepted 69.83 example](../submissions/6cba90ab.md).
