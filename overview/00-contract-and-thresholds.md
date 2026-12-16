[Home](../README.md) · [Contract](../COMMONS.md) · [Methods](../methods.md) · [Questions](../leads/README.md)

# Which bound is being improved?

A solver supplies one rational radius $P/Q$ and an integer $B$ in centibits. The [Lean contract](../concepts/contract.md) requires an admissible radius, an extractor bound and a spot-check bound at that same radius. The protocol parameters and reduction are [fixed](../concepts/profile.md).

For $n=262144$, compute $A=n-\lfloor nP/Q\rfloor$. There are two distinct numerical tests.

1. With exceptional count $E$ and list bound $L$, the [joint budget](../concepts/budget.md) is $2^{128}(E+L)\le 2130706433^6$.
2. For 128 repetitions, the target score requires $(Q-P)^{12800}2^B\le Q^{12800}$. This part uses integer powers alone.

| Accepted result | Radius | Required agreements | Change from the preceding row |
| --- | --- | ---: | ---: |
| [69.79](../submissions/be03bbed.md) | 1843/5856 | 179,643 | — |
| [69.80](../submissions/c749f0dd.md) | 305/969 | 179,633 | −10 |
| [69.82](../submissions/c76a4242.md) | 295/937 | 179,613 | −20 |
| [69.83](../submissions/6cba90ab.md) | 108/343 | 179,604 | −9 |
| [69.85](../submissions/5b6723c7.md) | 314/997 | 179,584 | −20 |
| [69.86](../submissions/a8a6ea55.md) | 246/781 | 179,574 | −10 |
| [69.87](../submissions/5f282a0b.md) | 751/2384 | 179,565 | −9 |

The [threshold table](../targets.md) tells you when the second test can pass for a given agreement count. [The worked example](../worked.md) shows how much more the first test requires. Changing a score file alone cannot produce the Lean witness.

Continue to [the order in which results appeared](01-frontier-chronicle.md) or [a failed shortening calculation](../negatives/direct-shortening.md).
