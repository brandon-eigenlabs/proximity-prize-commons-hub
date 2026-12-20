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
| [69.88](https://github.com/proximity-prize/proximity-prize/tree/45f45f840b1b6676b75fc7469edbad557142b63a/ProximityPrize/SubmissionLower) | 316/1003 | 179,555 | −10 |
| [69.92](https://github.com/proximity-prize/proximity-prize/tree/bddd19ea54ab6e7bc3d43ce37fd911525cefce78/ProximityPrize/SubmissionLower) | 226/717 | 179,516 | −39 |
| [69.93](https://github.com/proximity-prize/proximity-prize/tree/32d1f3fe59db8d120eb7da37498cf262457d62d7/ProximityPrize/SubmissionLower) | 151/479 | 179,506 | −10 |
| [69.94](https://github.com/proximity-prize/proximity-prize/tree/89e287405c81ceb0629358a23d81bd384b9a67ea/ProximityPrize/SubmissionLower) | 518/1643 | 179,497 | −9 |
| [70.00](https://github.com/proximity-prize/proximity-prize/tree/0bf297b63b5d48f85c5fe11ab54419a7be41395d/ProximityPrize/SubmissionLower) | 230/729 | 179,438 | −59 |
| [70.03](https://github.com/proximity-prize/proximity-prize/tree/f3d608f15e498d0ab04f78647d86b71547bc1c0b/ProximityPrize/SubmissionLower) | 279/884 | 179,409 | −29 |
| [70.04](https://github.com/proximity-prize/proximity-prize/tree/31892c841e53c8f825f8eda9243ac7bea22fb844/ProximityPrize/SubmissionLower) | 1517/4806 | 179,400 | −9 |
| [70.11](https://github.com/proximity-prize/proximity-prize/tree/7209582134889526a4a1cb34b59cfd51bd6631aa/ProximityPrize/SubmissionLower) | 2417/7651 | 179,332 | −68 |
| [70.14](https://github.com/proximity-prize/proximity-prize/tree/39dda5a09c52ba9ad76d59401cea2efff010742b/ProximityPrize/SubmissionLower) | 432/1367 | 179,302 | −30 |
| [70.15](https://github.com/proximity-prize/proximity-prize/tree/fc1f097b58ce07bf0f3a9451e2cefc648c439cec/ProximityPrize/SubmissionLower) | 439/1389 | 179,293 | −9 |
| [70.17](https://github.com/proximity-prize/proximity-prize/tree/745d3cb4ce609d8ba606fdfa6257b275ac22f837/ProximityPrize/SubmissionLower) | 49/155 | 179,273 | −20 |
| [70.18](https://github.com/proximity-prize/proximity-prize/tree/4bac2eae29ce258bd86b2306ee397f0226555e24/ProximityPrize/SubmissionLower) | 1725/5456 | 179,264 | −9 |
| [70.19](https://github.com/proximity-prize/proximity-prize/tree/f9d6775150c05a6500b3af6e79496e7b9b68679b/ProximityPrize/SubmissionLower) | 443/1401 | 179,254 | −10 |
| [70.20](https://github.com/proximity-prize/proximity-prize/tree/6cbac7e3636e46c09562dcd5fefe60df0bb3be37/ProximityPrize/SubmissionLower) | 956/3023 | 179,244 | −10 |
| [70.24](https://github.com/proximity-prize/proximity-prize/tree/61a6733d3e3d84827c0a419e343c57a056280c24/ProximityPrize/SubmissionLower) | 305/964 | 179,205 | −39 |
| [70.29](https://github.com/proximity-prize/proximity-prize/tree/527f77c6ae2c657d4485e94a15766319c6c25610/ProximityPrize/SubmissionLower) | 170/537 | 179,157 | −48 |
| [70.30](https://github.com/proximity-prize/proximity-prize/tree/d175073200059716389dfa8b7e36c2adfd62595d/ProximityPrize/SubmissionLower) | 284/897 | 179,147 | −10 |

The [threshold table](../targets.md) tells you when the second test can pass for a given agreement count. [The worked example](../worked.md) shows how much more the first test requires. Changing a score file alone cannot produce the Lean witness.

Continue to [the order in which results appeared](01-frontier-chronicle.md) or [a failed shortening calculation](../negatives/direct-shortening.md).
