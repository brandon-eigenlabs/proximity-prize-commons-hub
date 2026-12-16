---
id: short-jet
title: Can a shorter jet remove seven powers of the separant?
role: lead
status: active-lead
licence: NOASSERTION
cites:
- BCCD18
- BCD16
- Zem20
- benchmark
- mathlib-deriv
submissions:
- 5f282a0b-5551-473b-87a5-6b7df15cfcbe
- a8a6ea55-1fa8-4b32-9d1a-2dc4e66ec68a
relations:
- rel: cites
  target: papers/BCCD18.md
- rel: cites
  target: papers/BCD16.md
- rel: cites
  target: papers/Zem20.md
- rel: cites
  target: papers/benchmark.md
- rel: cites
  target: papers/mathlib-deriv.md
- rel: extends
  target: concepts/jet-coordinates.md
- rel: derives-from
  target: submissions/a8a6ea55.md
---

[Home](../README.md) · [Concepts](../concepts/README.md) · [Bibliography](../papers/README.md) · [Proof notes](../submissions/README.md) · [Results](../results.md) · [Open questions](README.md) · [Methods](../methods.md)

# Can a shorter jet remove seven powers of the separant?

**Polynomial identity proved in Lean, effect on degree bounds open**

The public four-coordinate recurrence starts with the word. Starting with six times its third Hasse derivative removes seven powers of the separant exactly. The Lean example proves the factorization and the ideal tests away from its zeros.

## First test

The local comparison now covers the simple cut. Find the first global bound on numerator degrees that is established before the ordinary-prime hypothesis becomes available.

## What the numbers or hypotheses say

[The local comparison](local-cut.md) now proves that the shorter tests preserve minimality and cycle length at ordinary primes in the accepted 69.87 source.

A four-coordinate jet already contains the third Hasse derivative. Starting there saves **seven powers of the separant** in the numerator used for higher derivatives. This is a polynomial identity in the [accepted 69.86 source](../submissions/a8a6ea55.md). The Lean proof below checks it for every order from four onward.

## Where the seven powers come from

Write $X_0,X_1,X_2,X_3$ for the [four jet coordinates](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Fast017.lean#L202-L207). On a polynomial $S$, the last coordinate evaluates to the third Hasse derivative. Thus $6X_3$ evaluates to the ordinary third derivative. Put $A=\partial g/\partial X_3$. Let $L$ be [flowNumerator](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Fast029.lean#L50-L65) with $g$ fixed. This is a derivation. If the jet of $S$ lies on $g=0$, [evaluating $L(P)$](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Fast029.lean#L174-L185) gives $A$ times the derivative of the evaluated $P$.

The original construction starts at $X_0$. Each step replaces $P$ by

$$C_a(P)= A L(P)-a L(A)P.$$

The product rule gives $C_{a+k}(A^k P)=A^k C_a(P)$. This lets us follow the first four steps **in the polynomial ring**, before substituting any word.

| Order | Original numerator | Starting from the third derivative |
|---|---|---|
| 0 | $X_0$ | |
| 1 | $A^2 X_1$ | |
| 2 | $2 A^4 X_2$ | |
| 3 | $6 A^6 X_3$ | $6 X_3$ |
| 4 | $A^7 L(6X_3)$ | $L(6X_3)$ |

Now define $T_0=L(6X_3)$ and $T_{n+1}=C_{2n+1}(T_n)$. The product rule propagates the same factor through all later orders. For $m=n+4$ the original numerator is exactly $A^7 T_n$. On a jet satisfying the equation, $T_n$ evaluates to $A^{2n+1} S^{(n+4)}$. This polynomial identity uses no division, so it holds at singular points too.

At the [displayed Taylor length](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Fast017.lean#L287-L300) of 133,672, the [original evaluation](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Fast029.lean#L197-L214) carries an exponent of 267,344. The new one carries 267,337. The saving is constant as the order grows. Whether this changes an integer degree threshold depends on the downstream bounds.

## Which conclusions survive?

* A prime ideal missing $A$ contains one numerator exactly when it contains the other. This addresses the [properness condition](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Fast053.lean#L288-L294) after checking the condition on $A$.
* Where $A$ is a unit, the two principal ideals agree. This also lets one compare the resulting local quotients. A global cycle-length statement would need a check at every component it counts.
* At a prime containing $A$, the old numerator automatically belongs to the prime. The factorization alone gives no membership test for the new numerator there. For example, in the ring $K[t]$, the ideal $(t)$ contains $t^7$ and misses $1$. Inspect this case before changing a [membership test](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Fast054.lean#L3893-L3910).

A useful next calculation is the actual change in the joint degree and slope degree of each test polynomial after discarding the common factor. Stop if the target component meets the singular locus in a way that changes its local multiplicity, or if rounding the revised degree gives the same charge.

## How the literature helps

[Zemel, Lemma 1](../papers/Zem20.md) tracks the exponent for an ordinary implicit function. His denominator grows by two after the first derivative. Here the first implicit derivative is the **fourth** derivative of the word. The formal calculation above uses the polynomial product rule and works in the field of the competition.

There is another way to read a chosen coefficient when the series is algebraic. [Bostan, Christol and Dumas](../papers/BCD16.md) use diagonal extraction at a simple root. [Bostan, Caruso, Christol and Dumas](../papers/BCCD18.md) track a bounded numerator over the derivative of a defining equation under section operators. Applying either method would require a suitable algebraic branch and a bound on its defining equation. A differential relation between jet coordinates alone supplies neither bound.

## Reproduce the Lean check

This example imports the public [Fast029 module](https://github.com/proximity-prize/proximity-prize/blob/d64add324f2aba9d24fc0a247d17fa39dd2a4211/ProximityPrize/SubmissionLower/Fast029.lean) in revision `d64add324f2aba9d24fc0a247d17fa39dd2a4211`. Save the following block as `ShortJet.lean` outside the submission directory. From a prepared checkout of that revision, build `ProximityPrize.SubmissionLower.Fast029` and check the saved file with `lake env lean ShortJet.lean`. The five axiom reports at the bottom list only `propext`, `Classical.choice` and `Quot.sound` in the local Lean 4.36.0 check. This isolated example makes no claim about a new benchmark score.

```lean
import ProximityPrize.SubmissionLower.Fast029
set_option autoImplicit false
set_option maxHeartbeats 1400000
noncomputable section
namespace ShortJet
open Polynomial K1_13 K1_13_6

def start : Row 4 := (6 : Row 4) * MvPolynomial.X 3

def numerator (g : Row 4) : ℕ → Row 4
  | 0 => flowNumerator g start
  | n+1 => clearedStep g (2*n+1) (numerator g n)

theorem read_start (S : Polynomial Geom) :
    atJet start S = (derivative (R := Geom))^[3] S := by
  have f := congrFun (Polynomial.factorial_smul_hasseDeriv (R := Geom) 3) S
  rw [← f, LinearMap.smul_apply, nsmul_eq_mul, atJet, start, map_mul,
    MvPolynomial.eval_X, jet]
  norm_num [Nat.factorial]

theorem read (g : Row 4) (S : Polynomial Geom) (h : atJet g S = 0) (n : ℕ) :
    atJet (numerator g n) S =
      atJet (separant g) S ^ (2*n+1) * (derivative (R := Geom))^[n+4] S := by
  induction n with
  | zero =>
    rw [numerator, eval_flowNumerator _ _ _ h, read_start, pow_one]
    rfl
  | succ n ih =>
    let A := atJet (separant g) S
    let V := (derivative (R := Geom))^[n+4] S
    let e := 2*n+1
    have advance :
        A * (A * derivative (A^e * V)) -
          (e : Polynomial Geom) * (A * derivative A) * (A^e * V) =
        A^(e+2) * derivative V := by
      unfold e
      rw [derivative_mul, derivative_pow, Nat.succ_sub_one, pow_add A _ 2,
        pow_succ A (2*n), C_eq_natCast]
      ring
    have step (P : Row 4) :
        atJet (clearedStep g e P) S =
          A * (A * derivative (atJet P S)) -
            (e : Polynomial Geom) * (A * derivative A) * atJet P S := by
      rw [←eval_flowNumerator g P S h, ←eval_flowNumerator g (separant g) S h]
      simp only [atJet, clearedStep, map_sub, map_mul, map_natCast, A]
    rw [numerator, step, ih, show 2*(n+1)+1 = e+2 by unfold e; omega,
      Function.iterate_succ_apply' _ (n+4)]
    exact advance

open MvPolynomial (pderiv)
local notation "V" => MvPolynomial.X (R := Polynomial Geom)

private theorem dcoeff (f : Row 4) (m : Fin 4 →₀ ℕ) :
    (coefficientDerivative f).coeff m = derivative (f.coeff m) := by
  classical
  simp only [coefficientDerivative, MvPolynomial.coeff_sum, MvPolynomial.coeff_monomial,
    Finset.sum_ite_eq']
  by_cases e : m ∈ f.support
  · simp [e]
  · simp [e,MvPolynomial.notMem_support_iff.mp e]

private theorem product (g u v : Row 4) :
    flowNumerator g (u*v) = flowNumerator g u * v + u * flowNumerator g v := by
  have cd : coefficientDerivative (u*v) =
      coefficientDerivative u * v + u * coefficientDerivative v := by
    apply MvPolynomial.ext
    intro m
    simp only [dcoeff, AddMonoidAlgebra.coeff_add, Finsupp.add_apply, MvPolynomial.coeff_mul, map_sum,
      derivative_mul, Finset.sum_add_distrib]
  have pf : partialFlow (u*v) = partialFlow u * v + u * partialFlow v := by
    simp only [partialFlow, cd, Fin.sum_univ_three, MvPolynomial.pderiv_mul]
    ring
  simp only [flowNumerator, pf, separant, MvPolynomial.pderiv_mul]
  ring

private theorem peel (g f : Row 4) (a k : ℕ) :
    clearedStep g (k+a) (separant g ^ k * f) =
      separant g ^ k * clearedStep g a f := by
  induction k with
  | zero => simp
  | succ k ih =>
    rw [pow_succ', mul_assoc, mul_assoc, ←ih, Nat.succ_add, clearedStep,
      product, clearedStep, Nat.cast_succ]
    ring

private theorem initial (g : Row 4) : jetNumerator g 3 = separant g ^ 6 * start := by
  have dc (i : Fin 4) : coefficientDerivative (V i) = 0 := by
    ext m
    rw [dcoeff, MvPolynomial.coeff_X]
    split <;> simp
  have dl (i : Fin 3) :
      flowNumerator g (V i.castSucc) =
        separant g * ((i.val+1 : ℕ) * V i.succ) := by
    fin_cases i <;>
      norm_num [flowNumerator, partialFlow, separant, Fin.sum_univ_three, dc,
        MvPolynomial.pderiv_X, Pi.single_apply]
  have d0 : flowNumerator g (V 0) = separant g * V 1 := by
    simpa using dl 0
  have d1 : flowNumerator g (V 1) = separant g * (2 * V 2) := by
    simpa using dl 1
  have d2 : flowNumerator g (V 2) = separant g * (3 * V 3) := by
    simpa using dl 2
  have z : flowNumerator g 2 = 0 := by
    have ct : (2 : Row 4) = MvPolynomial.C (1 + 1 : Polynomial Geom) := by
      rw [map_add,map_one,one_add_one_eq_two]
    rw [ct]
    have hz : coefficientDerivative (MvPolynomial.C (1 + 1 : Polynomial Geom)) = 0 := by
      ext m
      rw [dcoeff, MvPolynomial.coeff_C]
      split <;> simp only [map_add,derivative_one,add_zero,map_zero,AddMonoidAlgebra.coeff_zero,Finsupp.zero_apply]
    simp only [flowNumerator, partialFlow, separant, hz, MvPolynomial.pderiv_C,
      mul_zero,Finset.sum_const_zero,add_zero,sub_zero]
  have first : jetNumerator g 1 = separant g ^ 2 * V 1 := by
    rw [jetNumerator, jetNumerator, clearedStep, d0]
    simp [sq,mul_assoc]
  have second : jetNumerator g 2 = separant g ^ 4 * (2 * V 2) := by
    rw [jetNumerator, first, peel g _ 0 2, clearedStep, d1]
    push_cast
    ring
  rw [jetNumerator, second, peel g _ 0 4, clearedStep, product, z, d2, start]
  push_cast
  ring

/-- Polynomial identity before evaluating any of the four coordinates. -/
theorem factor (g : Row 4) (n : ℕ) :
    jetNumerator g (n+4) = separant g ^ 7 * numerator g n := by
  induction n with
  | zero =>
    rw [Nat.zero_add, jetNumerator, initial, peel g _ 0 6, numerator, clearedStep]
    push_cast
    ring
  | succ n ih =>
    rw [jetNumerator, ih, show 2*(n+4) = 7+(2*n+1) by omega, peel, numerator]

theorem prime_test {R : Type*} [CommRing R] (f : Row 4 →+* R)
    (I : Ideal R) (prime : I.IsPrime) (g : Row 4) (n : ℕ)
    (outside : f (separant g) ∉ I) :
    f (jetNumerator g (n+4)) ∈ I ↔ f (numerator g n) ∈ I := by
  rw [factor, map_mul, map_pow]
  constructor
  · intro hit
    exact (prime.mem_or_mem hit).resolve_left (fun u => outside (prime.mem_of_pow_mem 7 u))
  · exact fun hit => I.mul_mem_left _ hit

theorem ordinary_ideal {R : Type*} [CommRing R] (f : Row 4 →+* R)
    (g : Row 4) (n : ℕ) (unit : IsUnit (f (separant g))) :
    Ideal.span {f (jetNumerator g (n+4))} = Ideal.span {f (numerator g n)} := by
  rw [factor, map_mul, map_pow]
  ext x
  simp only [Ideal.mem_span_singleton]
  exact (associated_unit_mul_left _ _ (unit.pow 7)).dvd_iff_dvd_left

theorem compare_on_marks (g : Row 4) (S : Polynomial Geom) (n : ℕ) :
    atJet (jetNumerator g (n+4)) S =
      atJet (separant g) S ^ 7 * atJet (numerator g n) S := by
  rw [factor, atJet, map_mul, map_pow]
  rfl

theorem same_zero (g : Row 4) (S : Polynomial Geom)
    (reg : atJet (separant g) S ≠ 0) (n : ℕ) :
    atJet (jetNumerator g (n+4)) S = 0 ↔ atJet (numerator g n) S = 0 := by
  rw [compare_on_marks g S n, mul_eq_zero, or_iff_right (pow_ne_zero 7 reg)]

end ShortJet
end
#print axioms ShortJet.read
#print axioms ShortJet.factor
#print axioms ShortJet.same_zero
#print axioms ShortJet.prime_test
#print axioms ShortJet.ordinary_ideal
```

## What a proof needs

Trace how each degree and order of vanishing enters the final bound. Prove that all counted local quotients survive the cancellation or pay for singular components separately.

**When to stop.** Stop if rounding erases the gain or if a component on the separant costs as much as the saving.

## Source trail

- [Zem20](../papers/Zem20.md) · The Combinatorics of Higher Derivatives of Implicit Functions
- [BCD16](../papers/BCD16.md) · Fast Computation of the Nth Term of an Algebraic Series over a Finite Prime Field
- [BCCD18](../papers/BCCD18.md) · Fast Coefficient Computation for Algebraic Power Series in Positive Characteristic
- [mathlib-deriv](../papers/mathlib-deriv.md) · Differentiating polynomial evaluations in Mathlib
- [benchmark](../papers/benchmark.md) · Proximity Prize — IRS reduction threshold

## Compare these submissions

- [Which seven blocks pay for nine agreements?](../submissions/5f282a0b.md) · gunjoh001 · 69.87 bits · accepted
- [Why misses keep their full multiplicity](../submissions/a8a6ea55.md) · gunjoh001 · 69.86 bits · accepted

## Concepts

[Jet coordinates and implicit derivatives](../concepts/jet-coordinates.md) · [When a root fixes a derivative](../concepts/separability.md)
