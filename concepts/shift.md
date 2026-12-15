---
id: shift
title: Polynomial translation in interpolation
role: concept
status: verified
licence: NOASSERTION
cites:
- GS99
- KMV11
- NZ14
submissions:
- 6cba90ab-6219-4de3-80af-2e03c43cd7a6
- 77f6590e-28a6-480e-b540-bccd544cf54a
relations:
- rel: motivates
  target: leads/shift.md
- rel: cites
  target: papers/GS99.md
- rel: cites
  target: papers/KMV11.md
- rel: cites
  target: papers/NZ14.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Polynomial translation in interpolation

**When does moving points onto an axis simplify a contact condition?**

Suppose a set of points has distinct first coordinates. Interpolate a polynomial R through the points. The substitution Y = Z + R(X) places all of them on the Z = 0 axis. The inverse subtracts R(X), so the order of vanishing at each corresponding point is preserved.

After translation, a zero of order m at (a, 0) forces the coefficient of each Zʲ with j < m to contain (X − a) to exponent at least m − j. For different a these factors are coprime. The divisibility conditions on the translated coefficients therefore separate.

The shape of the original coefficient space still matters. When Y has weight w and X has weight one, a shift of degree at most w preserves every weighted degree bound in both directions. A rectangular bound on the two exponents can change under the same shift. The [three-point calculation](../leads/shift.md) exhibits the lost dimension. A separate check is needed for rescaling by a polynomial that vanishes at some abscissas.

## Try this

Expand two successive powers of Z + R. Check the largest possible X exponent in each resulting coefficient, including contributions from higher powers. Verify which polynomial terms can cancel before charging them independently.

## Sources

- [KMV11](../papers/KMV11.md) · The Re-Encoding Transformation in Algebraic List-Decoding of Reed–Solomon Codes
- [NZ14](../papers/NZ14.md) · Multi-trial Guruswami–Sudan decoding for generalised Reed–Solomon codes
- [GS99](../papers/GS99.md) · Improved Decoding of Reed-Solomon and Algebraic-Geometry Codes

## Competition examples

- [Two restrictions on exceptional factors](../submissions/6cba90ab.md) · gunjoh001 · 69.83 bits · accepted
- [Common-divisor tests on the two seed coordinates](../submissions/77f6590e.md) · RKursatV · failed · 69.81 claimed

## Research questions

- [What does a change of coordinates cost?](../leads/shift.md)

## Related concepts

[Multiplicity and common factors](multiplicity.md) · [Interpolation and local rank](interpolation.md) · [Projection, slopes and seed degrees](geometry.md) · [Mixed volume and coordinate boundaries](mixed.md) · [What survives division by a graph?](residuals.md)
