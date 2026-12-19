---
id: degree-support
title: Charge attainable degrees together
role: lead
status: active-lead
licence: NOASSERTION
cites:
- BCHKS25
- DKT26
- GS99
- Jer26
submissions:
- 01382a78-ddad-4a13-bb42-db685f3a572c
- 18a870ff-52b7-4710-90d0-b71f040bb425
- 225ab0c1-2fe6-4e2c-8a7e-679c99255b1e
- 3ce55748-4ef8-495d-9ea9-4e0a0a980b3e
- 3e5312a2-8066-449b-8f84-e982aba4a916
- 4c648bf4-da57-4806-a1fd-ad1c8ca1b6c8
- 582e3790-36db-40df-8926-8dc9a00e9558
- 597caa19-0eab-456f-ace9-7b86d53d06c5
- 5b6723c7-88c1-4778-9a21-06d1214ccc01
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 61206c71-82cd-45b9-92da-808fe3282bc1
- 6cba90ab-6219-4de3-80af-2e03c43cd7a6
- 77f6590e-28a6-480e-b540-bccd544cf54a
- 78870eea-f2c7-46bf-990f-c2d7c9d44bfc
- 7c653bba-3e00-45cc-b35b-879422265b70
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- 951b57b7-c811-414f-bb32-66ed65af8790
- a4fbcd5d-a03b-40e2-957b-6a87e166c17b
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
- ba241ea9-2b2a-4050-bdc1-7dc048d2e49e
- c106f49f-c3d1-4c4d-ac21-3598ec4a674c
- c749f0dd-e9f6-4c22-922f-825cca413a4b
- d3c18418-814b-493e-ad03-baf29dad2120
- d48e9844-0958-4985-b7df-d5e0adb8992b
- d7cb7c38-cfc1-4e5e-9208-9cb511d43075
- ea8ee432-4524-45f7-b282-d931cf514264
- efc37876-0811-4612-a92e-0e61e7988f02
relations:
- rel: cites
  target: papers/BCHKS25.md
- rel: cites
  target: papers/DKT26.md
- rel: cites
  target: papers/GS99.md
- rel: cites
  target: papers/Jer26.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Charge attainable degrees together

**Research lead**

A jet interpolation estimate can lose precision when different components maximize different degrees. Group components by attainable degree tuples before applying a single maximum.

## First test

Check the finite support and divisibility constraints for each degree group, then prove that the grouped bounds cover the same exceptional set without double counting.

## What the numbers or hypotheses say

Fix one irreducible factor and record the degrees it consumes in each variable. Repeat after each division. A bound obtained by summing the remaining dimensions layer by layer may be strictly sharper than multiplying a worst layer by the number of layers. Check that both putative cuts survive and that the remaining rows are still independent.

Compare [the asymmetric seed construction](../submissions/efc37876.md) with [the order-by-order contact argument](../submissions/78870eea.md). These are examples of how to use the information. Neither implies a new radius by itself.

## What a proof needs

Prove coverage for each group and bound the sum of the actual case costs after removal of shared factors.

**When to stop.** Stop if some admissible tuple is uncovered or the largest combined charge still exceeds the residual budget.

## Source trail

- [DKT26](../papers/DKT26.md) · Reed-Solomon Codes Beyond Johnson: Efficient Decoding and Smaller Cryptographic Proofs
- [Jer26](../papers/Jer26.md) · Algorithmic List Decoding at Capacity and Optimal Proximity Gaps for Reed–Solomon Codes
- [GS99](../papers/GS99.md) · Improved Decoding of Reed-Solomon and Algebraic-Geometry Codes
- [BCHKS25](../papers/BCHKS25.md) · On Proximity Gaps for Reed–Solomon Codes

## Compare these submissions

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Hasse derivatives and intersection length](../submissions/78870eea.md) · GordoAR · 69.50 bits · accepted
- [Two coprime cuts on the low-height range](../submissions/7c653bba.md) · BitWonka · 69.61 bits · accepted
- [Two auxiliary interpolation spaces at different seed degrees](../submissions/efc37876.md) · BitWonka · 69.66 bits · accepted
- [Paired lists and the same marked family](../submissions/951b57b7.md) · BitWonka · 69.69 bits · accepted
- [Grouping factors by their first cut](../submissions/3ce55748.md) · using-system · 69.73 bits · accepted
- [Height boundaries hidden by historical module names](../submissions/a4fbcd5d.md) · SinatrasC · 69.76 bits · accepted
- [Repairing multiplicity tables at a new agreement threshold](../submissions/d3c18418.md) · Mahmoud514 · 69.77 bits · accepted
- [Reusing a four-jet descent across a new window boundary](../submissions/18a870ff.md) · SinatrasC · 69.78 bits · accepted
- [Quadratic maxima and scheduling large imports](../submissions/582e3790.md) · Mahmoud514 · 69.82 bits · accepted
- [What changed between two 69.85 attempts?](../submissions/5b6723c7.md) · gunjoh001 · 69.85 bits · accepted
- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Two restrictions on exceptional factors](../submissions/6cba90ab.md) · gunjoh001 · 69.83 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Four-jet descent at agreement 179,633](../submissions/225ab0c1.md) · SinatrasC · failed · 69.80 claimed
- [Joining the seed argument to a height-2,380 cutoff](../submissions/61206c71.md) · Mahmoud514 · failed · 69.81 claimed
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [Comparing short and long transition windows](../submissions/4c648bf4.md) · RKursatV · failed · 69.82 claimed
- [Shrinking the quotient space at each multiplicity](../submissions/597caa19.md) · Mahmoud514 · failed · 69.82 claimed
- [Extending the low window with a pole-polynomial power](../submissions/ba241ea9.md) · gopikannappan · failed · 69.82 claimed
- [Separating proof reorganization from a mathematical gain](../submissions/c106f49f.md) · Mahmoud514 · cancelled · 69.82 claimed
- [Reducing repeated checking in a large multiplicity proof](../submissions/d48e9844.md) · RKursatV · cancelled · 69.82 claimed
- [Which Taylor coefficients can be read directly?](../submissions/01382a78.md) · patternrecognition9-del · rejected · 69.84 claimed
- [Moving the first height boundary to 2,418](../submissions/ea8ee432.md) · gunjoh001 · failed · 69.85 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed
- [When can the pole degree exceed the overhead?](../submissions/d7cb7c38.md) · patternrecognition9-del · rejected · 69.87 claimed

## Concepts

[Projection, slopes and seed degrees](../concepts/geometry.md) · [Interpolation and local rank](../concepts/interpolation.md) · [Multiplicity and common factors](../concepts/multiplicity.md) · [Covering the overhead intervals](../concepts/heights.md)
