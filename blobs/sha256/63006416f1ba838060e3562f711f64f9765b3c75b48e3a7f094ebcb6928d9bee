---
id: nullspace
title: Rank bounds from null vectors
role: concept
status: verified
licence: NOASSERTION
cites:
- DK14
- DKLP20
submissions:
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
relations:
- rel: motivates
  target: leads/rank-sweep.md
- rel: motivates
  target: leads/scalar-blocks.md
- rel: cites
  target: papers/DK14.md
- rel: cites
  target: papers/DKLP20.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Rank bounds from null vectors

**What does a verifier have to check to save a row or a column?**

Let M have m rows and n columns over a field. Suppose V has n rows and k columns, MV is zero, and k rows of V form an identity matrix. The identity guarantees that its columns are independent. They all lie in the kernel of M, so the rank is at most n − k.

For a wider matrix the row count may already be below n − k. In that case apply the same test to the transpose. Its rank agrees with the original rank. Taking the smaller side often saves work because fewer independent vectors are needed to improve the existing bound.

A 196 × 204 block with a cap of 195 illustrates the accounting. Nine independent left null vectors lower the cap to 187. One of the nine rank units was already present, so the improvement is eight. In the scalar source, multiplying that improvement by the code length gives the additional dimension budget.

A rank profile records the positions of the earliest independent columns or rows. It can help select a basis during a search. A certificate for the upper bound only needs the null identities and an independence witness.

## Try this

Try two identical vectors in a claimed two-column certificate. Their products still vanish. Find the failed independence check.

## Sources

- [DK14](../papers/DK14.md) · Essentially optimal interactive certificates in linear algebra
- [DKLP20](../papers/DKLP20.md) · Elimination-based certificates for triangular equivalence and rank profiles

## Competition examples

- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Research questions

- [Which blocks cover ten fewer agreements?](../leads/scalar-blocks.md)
- [Can ten blocks pay for nine fewer agreements?](../leads/rank-sweep.md)

## Related concepts

[Which way does a rank bound go?](rank.md) · [Interpolation and local rank](interpolation.md) · [Reading a verification result](replay.md) · [Choosing independent columns of maximum weight](weighted-columns.md) · [Rank profile matrices](rank-profile.md)
