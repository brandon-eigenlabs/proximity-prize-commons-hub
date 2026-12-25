---
id: worked
title: "How the 69.79 proof closes"
role: guide
---

[Home](README.md) · [Concepts](concepts/README.md) · [Bibliography](papers/README.md) · [Proof notes](submissions/README.md) · [Results](results.md) · [Open questions](leads/README.md) · [Methods](methods.md)

# How the 69.79 proof closes

Meganpark980320’s accepted [submission](submissions/be03bbed.md) discharges `ProtocolClaim 6979 1843 5856`. The [protected target](https://github.com/proximity-prize/proximity-prize/blob/8c47b284a04af36952bd7e4cdd90063ee1e0a503/ProximityPrize/Benchmark/TargetLower.lean#L27-L56) asks for three simultaneous facts at this fraction. The calculation below follows the [Solution.lean](https://github.com/proximity-prize/proximity-prize/blob/3a002a1df96490e5f5429b11f9f104dddb0e3a29/ProximityPrize/SubmissionLower/Solution.lean#L25-L45) split at the public revision `3a002a1df96490e5f5429b11f9f104dddb0e3a29`.

## 1. Check admissibility and spot checks

At radius 1,843/5,856 the agreement fraction is 4,013/5,856. It lies in the cell with A = ⌈262,144 · 4,013/5,856⌉ = 179,643. The radius is strictly positive and smaller than 131,073/262,144.

The score needs `4013^12800 · 2^6979 ≤ 5856^12800`. It holds. Raising the exponent of two by one fails. Even at the limiting edge of this cell, [69.80 would be out of reach](targets.md).

## 2. Inspect the two error terms

The field size is 2,130,706,433⁶. Dividing by 2¹²⁸ and rounding down gives 274,980,728,111,395,087. The proof in [MasterBridge6978.lean](https://github.com/proximity-prize/proximity-prize/blob/3a002a1df96490e5f5429b11f9f104dddb0e3a29/ProximityPrize/SubmissionLower/MasterBridge6978.lean#L40-L60) allocates 74,222,142,547,080 to the doubled list and 274,906,505,968,848,007 to the exceptional challenges. Adding the two reservations recovers the full allowance.

For the positive overhead windows, remove 72,292,738,613,828 for the rank estimate. At a lower endpoint w also remove

`2,130,706,433 · floor((33,929 − w) / 2) + 33,929 + 262,144 + 1`.

This yields a different available count at each endpoint. The proof can use less than the full allowance.

## 3. Read the interval cover

The value tested against the model overhead determines which result applies. A model with overhead 2,449 goes into the third row even though the imported theorem still says Band2429.

| Overhead | Argument | Count used | Available at start | Unused |
| --- | --- | --- | --- | --- |
| 1–2,344 | LowBelow2324 | 274,798,067,926,008,693 | 274,798,067,926,008,693 | 0 |
| 2,345–2,448 | Band78A1 | 274,800,565,113,948,169 | 274,800,565,113,948,169 | 0 |
| 2,449–2,600 | Band2429 | 274,800,654,603,618,355 | 274,800,675,910,682,685 | 21,307,064,330 |
| 2,601–2,753 | Band2581 | 274,800,816,537,307,263 | 274,800,837,844,371,593 | 21,307,064,330 |
| 2,754–33,929 | Far argument | 274,801,001,908,766,934 | 274,801,001,908,766,934 | 0 |

The final row uses the model height cap as its endpoint. Nonpositive overhead is handled separately. The unused amounts apply only within the relevant case. They cannot be added and spent on a different case.

## 4. Locate the next obstruction

In this accounting the first transition meets its bound exactly. The later two transitions have 21,307,064,330 counts to spare in their own intervals. For a new A, first recompute the list, the rank reserve and the height cap. Only then decide whether changing the interval boundary frees enough room.

[Explore the budget](concepts/budget.md) · [Read the geometry](concepts/geometry.md) · [Compare accepted scores](results.md)
