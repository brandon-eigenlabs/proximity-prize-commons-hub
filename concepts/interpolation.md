[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Interpolation and local rank

**How does a surplus of coefficients constrain the list?**

An interpolation space supplies unknown coefficients. Local vanishing requirements impose linear conditions. Count the rank of these conditions tightly enough and there is a nonzero auxiliary equation. A separate degree or divisibility argument must then force the intended messages to satisfy it identically.

Dependencies among local constraints matter. Jet coordinates record derivative information. Monomials carrying different derivative orders may have different usable degrees. One uniform rectangular support can discard the margin needed at the last admissible height.

## Try this

Try to identify the largest loss in the rank inequality at the first failing height. Record the number of unused coefficients after each family of conditions and test that a nonzero equation survives all of them.

## Sources

- [GS99](../papers/GS99.md) · Improved Decoding of Reed-Solomon and Algebraic-Geometry Codes
- [KV03](../papers/KV03.md) · Algebraic Soft-Decision Decoding of Reed–Solomon Codes
- [DKT26](../papers/DKT26.md) · Reed-Solomon Codes Beyond Johnson: Efficient Decoding and Smaller Cryptographic Proofs
- [Jer26](../papers/Jer26.md) · Algorithmic List Decoding at Capacity and Optimal Proximity Gaps for Reed–Solomon Codes
- [BCIKS20](../papers/BCIKS20.md) · Proximity Gaps for Reed-Solomon Codes
- [GT17](../papers/GT17.md) · More results on the number of zeros of multiplicity at least r

## Competition examples

- [Interpolation by local contact blocks](../submissions/3e5312a2.md) · GordoAR · 69.45 bits · accepted
- [Two auxiliary interpolation spaces at different seed degrees](../submissions/efc37876.md) · BitWonka · 69.66 bits · accepted
- [Module grouping and gate search](../submissions/4e0fab13.md) · yukonautominer · 69.70 bits · accepted
- [Grouping factors by their first cut](../submissions/3ce55748.md) · using-system · 69.73 bits · accepted
- [Repairing multiplicity tables at a new agreement threshold](../submissions/d3c18418.md) · Mahmoud514 · 69.77 bits · accepted
- [Reusing a four-jet descent across a new window boundary](../submissions/18a870ff.md) · SinatrasC · 69.78 bits · accepted
- [Quadratic maxima and scheduling large imports](../submissions/582e3790.md) · Mahmoud514 · 69.82 bits · accepted
- [Two restrictions on exceptional factors](../submissions/6cba90ab.md) · gunjoh001 · 69.83 bits · accepted
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Four-jet descent at agreement 179,633](../submissions/225ab0c1.md) · SinatrasC · failed · 69.80 claimed
- [Joining the seed argument to a height-2,380 cutoff](../submissions/61206c71.md) · Mahmoud514 · failed · 69.81 claimed
- [Shrinking the quotient space at each multiplicity](../submissions/597caa19.md) · Mahmoud514 · failed · 69.82 claimed
- [Extending the low window with a pole-polynomial power](../submissions/ba241ea9.md) · gopikannappan · failed · 69.82 claimed
- [Which Taylor coefficients can be read directly?](../submissions/01382a78.md) · patternrecognition9-del · validating · 69.84 claimed
- [What changed between two 69.85 attempts?](../submissions/5b6723c7.md) · gunjoh001 · validating · 69.85 claimed
- [Moving the first height boundary to 2,418](../submissions/ea8ee432.md) · gunjoh001 · failed · 69.85 claimed

## Research questions

- [Charge attainable degrees together](../leads/degree-support.md)
- [What does a change of coordinates cost?](../leads/shift.md)
- [Which seeds lose rank?](../leads/folded.md)
- [How many triples survive both degree tests?](../leads/joint-caps.md)
- [How much do two excluded regions overlap?](../leads/two-boxes.md)

## Related concepts

[Multiplicity and common factors](multiplicity.md) · [Covering the overhead intervals](heights.md) · [Projection, slopes and seed degrees](geometry.md) · [Bounding the doubled list](lists.md) · [Footprints and high-order zeros](footprint.md) · [Polynomial translation in interpolation](shift.md) · [Mixed volume and coordinate boundaries](mixed.md) · [Which way does a rank bound go?](rank.md)
