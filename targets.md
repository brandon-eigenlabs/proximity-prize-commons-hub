[Home](README.md) · [Concepts](concepts/README.md) · [Bibliography](papers/README.md) · [Proof notes](submissions/README.md) · [Results](results.md) · [Open questions](leads/README.md) · [Methods](methods.md)

# The arithmetic cost of a centibit

What is the easiest agreement count consistent with a desired score? Put n = 262,144 and write B for the score in hundredths of a bit. In the cell with ceiling A, the agreement fraction is strictly greater than (A−1)/n and at most A/n. A rational point satisfying the score exists there precisely when

`(A−1)^12800 · 2^B < n^12800`.

The inequality is strict because the cell is open on the left. If it holds, density of the rationals gives a witness arbitrarily close to that endpoint. The table gives the largest integer A passing the test. Each row still requires an admissible radius and a separate extractor proof. **The rows are arithmetic targets, with no claim of a new certificate.**

For 69.79 the upper limit is 179,643. For 69.80 it is 179,633. The gap cannot be closed just by choosing a different fraction in the old agreement cell. To reach 70.00 the analogous difference is 205 positions.

## Thresholds

| Bits sought | Largest possible A | Fewer agreements than 69.79 |
| --- | --- | --- |
| 69.79 | 179,643 | 0 |
| 69.80 | 179,633 | 10 |
| 69.81 | 179,623 | 20 |
| 69.82 | 179,613 | 30 |
| 69.83 | 179,604 | 39 |
| 69.84 | 179,594 | 49 |
| 69.85 | 179,584 | 59 |
| 69.86 | 179,574 | 69 |
| 69.87 | 179,565 | 78 |
| 69.88 | 179,555 | 88 |
| 69.89 | 179,545 | 98 |
| 69.90 | 179,536 | 107 |
| 69.91 | 179,526 | 117 |
| 69.92 | 179,516 | 127 |
| 69.93 | 179,506 | 137 |
| 69.94 | 179,497 | 146 |
| 69.95 | 179,487 | 156 |
| 69.96 | 179,477 | 166 |
| 69.97 | 179,468 | 175 |
| 69.98 | 179,458 | 185 |
| 69.99 | 179,448 | 195 |
| 70.00 | 179,438 | 205 |

[Download JSON](data/thresholds.json) · [Why rounding matters](concepts/rounding.md) · [The other constraint](concepts/budget.md) · [Worked example](worked.md)
