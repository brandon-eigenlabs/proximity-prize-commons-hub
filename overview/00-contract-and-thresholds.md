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
| [70.44](https://github.com/proximity-prize/proximity-prize/tree/b03e4cb23c8c1ba196a55da1c6f40aabc1a64d2c/ProximityPrize/SubmissionLower) | 137/432 | 179,011 | −136 |
| [70.49](https://github.com/proximity-prize/proximity-prize/tree/2261906389498fb0c4ca03ff64d065e42ff3018a/ProximityPrize/SubmissionLower) | 482/1519 | 178,963 | −48 |
| [70.59](https://github.com/proximity-prize/proximity-prize/tree/ed410d31417ea20e085ffa69cca97e19e68b8e29/ProximityPrize/SubmissionLower) | 203/639 | 178,866 | −97 |
| [70.60](https://github.com/proximity-prize/proximity-prize/tree/539849236373621fab4505b2f5a81c306eeafc05/ProximityPrize/SubmissionLower) | 251/790 | 178,856 | −10 |
| [70.61](https://github.com/proximity-prize/proximity-prize/tree/2161dc3be95345ae557e16ec0f038c172802f93d/ProximityPrize/SubmissionLower) | 34/107 | 178,846 | −10 |
| [70.62](https://github.com/proximity-prize/proximity-prize/tree/256f47c37f95727ff80d7c9c3fb05a138af80814/ProximityPrize/SubmissionLower) | 409/1287 | 178,837 | −9 |
| [70.63](https://github.com/proximity-prize/proximity-prize/tree/05f250748bca74d3fdc1d17cf4300fe61e977a9f/ProximityPrize/SubmissionLower) | 745/2344 | 178,827 | −10 |
| [70.64](https://github.com/proximity-prize/proximity-prize/tree/51c29c5b2a47fea0d34746f8394df417fc163123/ProximityPrize/SubmissionLower) | 459/1444 | 178,818 | −9 |
| [71.00](https://github.com/proximity-prize/proximity-prize/tree/39db4b51ea5032e85980dc0ee4c4700f5767acb1/ProximityPrize/SubmissionLower) | 143/448 | 178,469 | −349 |
| [71.01](https://github.com/proximity-prize/proximity-prize/tree/f21e7f1612b4fe7450ec4db8c99d821c9c608cef/ProximityPrize/SubmissionLower) | 566/1773 | 178,460 | −9 |
| [71.02](https://github.com/proximity-prize/proximity-prize/tree/1146f1bcdd9772cefc2678d4ee1b45dfc356d30a/ProximityPrize/SubmissionLower) | 280/877 | 178,450 | −10 |
| [71.03](https://github.com/proximity-prize/proximity-prize/tree/1c78e49389ca4dbbfc391de6f8acfc5c88081de1/ProximityPrize/SubmissionLower) | 129/404 | 178,440 | −10 |
| [71.04](https://github.com/proximity-prize/proximity-prize/tree/7949d2eaa98bd4b8eee183073ea96eb520dc9a6a/ProximityPrize/SubmissionLower) | 175/548 | 178,431 | −9 |
| [71.05](https://github.com/proximity-prize/proximity-prize/tree/a62f028e3137984d7fb9b47e7b7711b8ec473a95/ProximityPrize/SubmissionLower) | 206/645 | 178,421 | −10 |
| [71.06](https://github.com/proximity-prize/proximity-prize/tree/1fb1aadff0f1cc496b3f1a0d7bb2e703434dbf39/ProximityPrize/SubmissionLower) | 176/551 | 178,411 | −10 |
| [71.07](https://github.com/proximity-prize/proximity-prize/tree/747b39a80a58d886ed6982ad82ed872a92380a51/ProximityPrize/SubmissionLower) | 468/1465 | 178,402 | −9 |
| [71.08](https://github.com/proximity-prize/proximity-prize/tree/38556b954a33abef53066e113cab41f8795d18b4/ProximityPrize/SubmissionLower) | 377/1180 | 178,392 | −10 |
| [71.09](https://github.com/proximity-prize/proximity-prize/tree/2e18fa684fb47db8b428420ff0f15dfa7a95ab0f/ProximityPrize/SubmissionLower) | 517/1618 | 178,382 | −10 |
| [71.09](https://github.com/proximity-prize/proximity-prize/tree/8a3bbde5bebbcff971e6eedfd8a71000237b1bba/ProximityPrize/SubmissionLower) | 517/1618 | 178,382 | 0 |

The two 71.09 rows follow [publication order](01-frontier-chronicle.md). RKursatV’s was promoted. Meganpark980320’s was accepted and superseded.

The [historical threshold table through 70.34](../targets.md) tells you when the second test can pass for a given agreement count. [The worked example](../worked.md) shows how much more the first test requires. Changing a score file alone cannot produce the Lean witness.

Continue to [the order in which results appeared](01-frontier-chronicle.md) or [a failed shortening calculation](../negatives/direct-shortening.md).
