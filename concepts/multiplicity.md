---
id: multiplicity
title: Multiplicity and common factors
role: concept
status: verified
licence: NOASSERTION
cites:
- DKSS13
- DKT26
- GMP19
- GS99
- Jer26
- KV03
submissions:
- 01382a78-ddad-4a13-bb42-db685f3a572c
- 18a870ff-52b7-4710-90d0-b71f040bb425
- 225ab0c1-2fe6-4e2c-8a7e-679c99255b1e
- 3e5312a2-8066-449b-8f84-e982aba4a916
- 597caa19-0eab-456f-ace9-7b86d53d06c5
- 6cba90ab-6219-4de3-80af-2e03c43cd7a6
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 78870eea-f2c7-46bf-990f-c2d7c9d44bfc
- 7c653bba-3e00-45cc-b35b-879422265b70
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- c749f0dd-e9f6-4c22-922f-825cca413a4b
- d3c18418-814b-493e-ad03-baf29dad2120
- d48e9844-0958-4985-b7df-d5e0adb8992b
- ea8ee432-4524-45f7-b282-d931cf514264
- efc37876-0811-4612-a92e-0e61e7988f02
relations:
- rel: motivates
  target: leads/degree-support.md
- rel: motivates
  target: leads/determinant-order.md
- rel: motivates
  target: leads/fibre-count.md
- rel: motivates
  target: leads/joint-caps.md
- rel: motivates
  target: leads/line-rank.md
- rel: motivates
  target: leads/local-cut.md
- rel: motivates
  target: leads/pole-moment.md
- rel: motivates
  target: leads/residual-rank.md
- rel: cites
  target: papers/DKSS13.md
- rel: cites
  target: papers/DKT26.md
- rel: cites
  target: papers/GMP19.md
- rel: cites
  target: papers/GS99.md
- rel: cites
  target: papers/Jer26.md
- rel: cites
  target: papers/KV03.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Multiplicity and common factors

**When do two equations give independent cuts?**

Local contact controls how often a component can occur. Hasse derivatives express multiplicity without dividing by factorials. A useful second cut must still impose a condition after common factors are removed. Otherwise both equations can vanish on the same component without providing two independent pieces of information.

Tracking the residual support after division can save much more than subtracting the final degree once. In a power filtration the available width changes at each layer, and different seed axes can have different costs.

## Try this

At each layer check the residual coefficient box, the drop in local order and the cost of points already on the removed factor. The last nonzero layer is a common place for an off-by-one error.

## Sources

- [GS99](../papers/GS99.md) · Improved Decoding of Reed-Solomon and Algebraic-Geometry Codes
- [KV03](../papers/KV03.md) · Algebraic Soft-Decision Decoding of Reed–Solomon Codes
- [DKT26](../papers/DKT26.md) · Reed-Solomon Codes Beyond Johnson: Efficient Decoding and Smaller Cryptographic Proofs
- [Jer26](../papers/Jer26.md) · Algorithmic List Decoding at Capacity and Optimal Proximity Gaps for Reed–Solomon Codes
- [DKSS13](../papers/DKSS13.md) · Extensions to the Method of Multiplicities, with Applications to Kakeya Sets and Mergers
- [GMP19](../papers/GMP19.md) · Bounding the Number of Common Zeros of Multivariate Polynomials and Their Consecutive Derivatives

## Competition examples

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Hasse derivatives and intersection length](../submissions/78870eea.md) · GordoAR · 69.50 bits · accepted
- [Two coprime cuts on the low-height range](../submissions/7c653bba.md) · BitWonka · 69.61 bits · accepted
- [Two auxiliary interpolation spaces at different seed degrees](../submissions/efc37876.md) · BitWonka · 69.66 bits · accepted
- [Repairing multiplicity tables at a new agreement threshold](../submissions/d3c18418.md) · Mahmoud514 · 69.77 bits · accepted
- [Reusing a four-jet descent across a new window boundary](../submissions/18a870ff.md) · SinatrasC · 69.78 bits · accepted
- [Two restrictions on exceptional factors](../submissions/6cba90ab.md) · gunjoh001 · 69.83 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Four-jet descent at agreement 179,633](../submissions/225ab0c1.md) · SinatrasC · failed · 69.80 claimed
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [Shrinking the quotient space at each multiplicity](../submissions/597caa19.md) · Mahmoud514 · failed · 69.82 claimed
- [Reducing repeated checking in a large multiplicity proof](../submissions/d48e9844.md) · RKursatV · cancelled · 69.82 claimed
- [Which Taylor coefficients can be read directly?](../submissions/01382a78.md) · patternrecognition9-del · rejected · 69.84 claimed
- [Moving the first height boundary to 2,418](../submissions/ea8ee432.md) · gunjoh001 · failed · 69.85 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Research questions

- [Charge attainable degrees together](../leads/degree-support.md)
- [How many double zeros fit in nine points?](../leads/fibre-count.md)
- [How many triples survive both degree tests?](../leads/joint-caps.md)
- [What does a double root of the resultant buy?](../leads/determinant-order.md)
- [What does one division by a graph save?](../leads/residual-rank.md)
- [Which line coefficients add information?](../leads/line-rank.md)
- [Does cancellation preserve the local length?](../leads/local-cut.md)
- [How much does a raw Taylor test save?](../leads/pole-moment.md)

## Related concepts

[Interpolation and local rank](interpolation.md) · [Projection, slopes and seed degrees](geometry.md) · [Covering the overhead intervals](heights.md) · [Footprints and high-order zeros](footprint.md) · [Polynomial translation in interpolation](shift.md) · [Which way does a rank bound go?](rank.md) · [How many roots does a resultant count?](resultant.md) · [What survives division by a graph?](residuals.md) · [Directional derivatives and rank](directions.md) · [When a root fixes a derivative](separability.md) · [Jet coordinates and implicit derivatives](jet-coordinates.md) · [Local length and ordinary components](local-length.md)
