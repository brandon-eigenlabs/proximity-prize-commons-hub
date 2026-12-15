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
- [One four-jet source and a mixed-volume estimate](../submissions/c749f0dd.md) · tianhanz · 69.80 bits · accepted
- [Four-jet descent at agreement 179,633](../submissions/225ab0c1.md) · SinatrasC · failed · 69.80 claimed
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed
- [Shrinking the quotient space at each multiplicity](../submissions/597caa19.md) · Mahmoud514 · failed · 69.82 claimed
- [Reducing repeated checking in a large multiplicity proof](../submissions/d48e9844.md) · RKursatV · cancelled · 69.82 claimed
- [Which Taylor coefficients can be read directly?](../submissions/01382a78.md) · patternrecognition9-del · validating · 69.84 claimed
- [Moving the first height boundary to 2,418](../submissions/ea8ee432.md) · gunjoh001 · failed · 69.85 claimed

## Research questions

- [Charge attainable degrees together](../leads/degree-support.md)
- [How many double zeros fit in nine points?](../leads/fibre-count.md)
- [How many triples survive both degree tests?](../leads/joint-caps.md)

## Related concepts

[Interpolation and local rank](interpolation.md) · [Projection, slopes and seed degrees](geometry.md) · [Covering the overhead intervals](heights.md) · [Footprints and high-order zeros](footprint.md) · [Polynomial translation in interpolation](shift.md) · [Which way does a rank bound go?](rank.md)
