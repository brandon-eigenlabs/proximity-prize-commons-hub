---
id: jet-coordinates
title: Jet coordinates and implicit derivatives
role: concept
status: verified
licence: NOASSERTION
cites:
- BCCD18
- BCD16
- Zem20
- mathlib-deriv
submissions:
- 01382a78-ddad-4a13-bb42-db685f3a572c
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- 8991a39f-a753-47cb-aeb3-6ecbe7f1583e
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
relations:
- rel: motivates
  target: leads/local-cut.md
- rel: motivates
  target: leads/pole-moment.md
- rel: motivates
  target: leads/short-jet.md
- rel: cites
  target: papers/BCCD18.md
- rel: cites
  target: papers/BCD16.md
- rel: cites
  target: papers/Zem20.md
- rel: cites
  target: papers/mathlib-deriv.md
- rel: derives-from
  target: papers/Zem20.md
---

[Home](../README.md) · [Concepts](README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](../leads/README.md) · [Methods](../methods.md)

# Jet coordinates and implicit derivatives

**Which derivatives are already present in a four-coordinate jet?**

Expand a polynomial S(X + T) in powers of T. Its coefficient of T to the i is the ith Hasse derivative. The first four coefficients form the jet of order three. Multiply each coefficient by the corresponding factorial to get an ordinary derivative. This direction always works. To recover a Hasse derivative from an ordinary one the factorial must be invertible.

On the relation g(X₀,X₁,X₂,X₃) = 0 the derivative of X₃ has coefficient ∂g/∂X₃, called the separant A. Where A is invertible, solve the differentiated relation for that derivative. The lower coordinates differentiate by shifting right and multiplying by 1, 2 or 3. This explains why the ordinary fourth derivative is the first one that needs an implicit step.

A polynomial identity obtained after clearing denominators can still be checked at A = 0. Cancelling A inside an ideal requires separate justification. A prime ideal missing A allows a membership test after cancellation. Equality of the principal ideals holds after making A a unit.

Series methods ask a different question. A section operator picks a residue class of exponents and rescales the index. If the series satisfies a suitable separable algebraic equation, the resulting sections can be represented by fractions of bounded degree. One must exhibit that equation and the branch before using this approach.

## Try this

For S(X) = X⁵ over the field of five elements, which Hasse derivatives of positive order survive? Which ordinary derivatives survive?

## Sources

- [Zem20](../papers/Zem20.md) · The Combinatorics of Higher Derivatives of Implicit Functions
- [BCD16](../papers/BCD16.md) · Fast Computation of the Nth Term of an Algebraic Series over a Finite Prime Field
- [BCCD18](../papers/BCCD18.md) · Fast Coefficient Computation for Algebraic Power Series in Positive Characteristic
- [mathlib-deriv](../papers/mathlib-deriv.md) · Differentiating polynomial evaluations in Mathlib

## Competition examples

- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted
- [Which Taylor coefficients can be read directly?](../submissions/01382a78.md) · patternrecognition9-del · rejected · 69.84 claimed
- [How much slack is left after 26 kernel bounds?](../submissions/8991a39f.md) · gunjoh001 · failed · 69.89 claimed

## Research questions

- [Can a shorter jet remove seven powers of the separant?](../leads/short-jet.md)
- [Does cancellation preserve the local length?](../leads/local-cut.md)
- [How much does a raw Taylor test save?](../leads/pole-moment.md)

## Related concepts

[When a root fixes a derivative](separability.md) · [Multiplicity and common factors](multiplicity.md) · [Projection, slopes and seed degrees](geometry.md) · [How many roots does a resultant count?](resultant.md) · [Local length and ordinary components](local-length.md)
