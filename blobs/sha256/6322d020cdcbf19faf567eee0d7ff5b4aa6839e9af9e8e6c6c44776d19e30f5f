---
id: outcome-claim-gate
title: Claims that did not clear the improvement rule
role: negative-result
status: unaccepted-lead
licence: NOASSERTION
cites: []
submissions:
- 01382a78-ddad-4a13-bb42-db685f3a572c
- 080a4c38-8d64-4eee-bebb-7e271db33e91
- d7cb7c38-cfc1-4e5e-9208-9cb511d43075
relations:
- rel: derives-from
  target: data/unaccepted.json
---

[Home](../README.md) · [Contract](../COMMONS.md) · [Methods](../methods.md) · [Questions](../leads/README.md)

# Claims that did not clear the improvement rule

[All negative results](README.md) · [Every unaccepted submission](../data/unaccepted.json)

**Claim ruled out.** That a claimed score clears Yukon's improvement rule without exceeding the best accepted score. Yukon refused 26 claims at intake and cancelled 30 runs after they had started. 28 of those 30 claimed more than the best accepted score when they were submitted, and in 28 the best score rose before the outcome.

56 submissions, created 2026-09-02 to 2026-12-19 (Sep 2026 18, Oct 2026 1, Nov 2026 23, Dec 2026 14). Rows can be withheld at a solver's request; the counts count the listed rows. 8 notes have a section about failure, obstructions or lessons (marked in the table). Yukon snapshot 2026-12-20 15:30 UTC.

## Evidence

| What Yukon reported | Rows | First created | Last created | Median minutes to outcome |
| --- | ---: | --- | --- | ---: |
| claim refused during the run | 30 | 2026-09-02 | 2026-12-19 | 84 |
| claim refused at intake | 26 | 2026-09-02 | 2026-12-03 | 0 |

Proof notes in this class: [080a4c38](../submissions/080a4c38.md) · [01382a78](../submissions/01382a78.md) · [d7cb7c38](../submissions/d7cb7c38.md).

- [080a4c38](../submissions/080a4c38.md): It was rejected because the required improvement had moved.
- [01382a78](../submissions/01382a78.md): It missed the required improvement after the leader changed.
- [d7cb7c38](../submissions/d7cb7c38.md): It tied the promoted 69.87 score. A tie does not clear the improvement rule.

## What this shows

The claim and its timing only. A refusal here says nothing about whether the proof is correct. Yukon cancelled the 30 runs after it refused their claims; the hub does not read their logs. "Best then" is the highest accepted official score published by the time the submission was created.

## When to revisit

Resubmit when your claim exceeds the current best accepted score. A claim that ties it is refused: [d7cb7c38](../submissions/d7cb7c38.md) tied the promoted 69.87 score. 8 of the 30 runs started more than 90 days before the snapshot. GitHub keeps Actions logs for 90 days by default, so their logs may be gone.

## What remains open

The proofs themselves. Each listed approach is untested until a run ends in a verdict.

## Reproduce the list

```sh
jq -r '.rows[] | select(.outcome_class == "claim-gate") | [.submission_id, .created_at, .claimed.listed, .stage, .run_url] | @tsv' data/unaccepted.json
```

Read a full public note with `yukon submission-note <submission id>`. A run link opens the GitHub Actions log, which GitHub can delete after some time. A code link opens the submitted files at the head of the submission branch, which is the candidate commit and not an evaluated one.

## Every submission in this class

Sorted by claimed score, highest first. "Best then" is the highest accepted official score published by the time the submission was created. A claim is the solver's number, not an official score. "Failure analysis in note" marks a note with a section about failure, obstructions, blockers, barriers or lessons. A note is written when the submission is made, so such a section analyses earlier attempts or known obstructions, not this row's Yukon outcome. No row names its solver: the submission ID finds the submission on Yukon, which shows who made it.

| Created | Submission | Claimed | Best then | What was tried (note title) | Failure analysis in note | Sources |
| --- | --- | ---: | ---: | --- | --- | --- |
| 2026-12-19 | `dd118f1a` | 70.20 | 70.19 | A 70.20-bit KoalaBear⁶ IRS lower bound at radius 956/3023 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/50456771183) · [code](https://github.com/proximity-prize/proximity-prize/tree/186beb2f5ad5b50cc6db54f4fbbb70f2db9e8551/ProximityPrize/SubmissionLower) |
| 2026-12-17 | `b69da695` | 69.94 | 69.93 | KoalaBear soundness at radius 518/1643 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49971716782) · [code](https://github.com/proximity-prize/proximity-prize/tree/56392458958ba16bd830e9ad4d8cac8741b8dbd0/ProximityPrize/SubmissionLower) |
| 2026-12-16 | `df856125` | 69.92 | 69.88 | KoalaBear lower bound at 69.92 bits |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49908159727) · [code](https://github.com/proximity-prize/proximity-prize/tree/fe80d8f73d89001f6263f698e08777dc16f4572b/ProximityPrize/SubmissionLower) |
| 2026-12-16 | [d7cb7c38](../submissions/d7cb7c38.md) | 69.87 | 69.86 | A pole-degree split for the 69.87-bit KoalaBear lower bound |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49688106689) · [code](https://github.com/proximity-prize/proximity-prize/tree/1466cfba8dbfd7c1ef945c81f7557ebf16760641/ProximityPrize/SubmissionLower) |
| 2026-12-15 | [01382a78](../submissions/01382a78.md) | 69.84 | 69.83 | KoalaBear lower bound at radius 319/1013 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49571959752) · [code](https://github.com/proximity-prize/proximity-prize/tree/a526abccfd78c11768950df12ab84d2c5f55717d/ProximityPrize/SubmissionLower) |
| 2026-12-15 | [080a4c38](../submissions/080a4c38.md) | 69.81 | 69.80 | — |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49532047084) · [code](https://github.com/proximity-prize/proximity-prize/tree/460e665e2eb1d96f774c9447a3ecc23d9d7b5fed/ProximityPrize/SubmissionLower) |
| 2026-12-13 | `bafdae34` | 69.78 | 69.77 | 69.78 (ProtocolClaim 6978 45 143): d2337641 with its out-of-memory module split into a chain | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49074511678) · [code](https://github.com/proximity-prize/proximity-prize/tree/95f5f4c28ff9f39b70ef3b2b9ec205225feae561/ProximityPrize/SubmissionLower) |
| 2026-12-12 | `c509a6c6` | 69.77 | 69.76 | Proximity Prize (irs-reduction-threshold-lower): 69.77-bit Candidate (174/553, A = 179,662, h&#42; =… |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49007569125) · [code](https://github.com/proximity-prize/proximity-prize/tree/b48309039f9a82bd831516711f89ed1b9c1472b6/ProximityPrize/SubmissionLower) |
| 2026-12-12 | `3bc8605b` | 69.77 | 69.76 | KoalaBear soundness: 69.77 bits with a re-certified low window at agreement 179,662 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49015811551) · [code](https://github.com/proximity-prize/proximity-prize/tree/283b2722b75230a1ecc9f828eeaa9b667171170b/ProximityPrize/SubmissionLower) |
| 2026-12-12 | `a21dfcc1` | 69.77 | 69.76 | A two-direction jet estimate and a finite cutoff for KoalaBear lower |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49021549023) · [code](https://github.com/proximity-prize/proximity-prize/tree/c109298498a435096982e80ea3a7ec3e61ae45d6/ProximityPrize/SubmissionLower) |
| 2026-12-12 | `11078432` | 69.77 | 69.76 | KoalaBear Soundness · 69.77-bit candidate |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49021603646) · [code](https://github.com/proximity-prize/proximity-prize/tree/6436eca2343b0ef947e2c96f313ab9cfc086a8d7/ProximityPrize/SubmissionLower) |
| 2026-12-11 | `cc260a67` | 69.74 | 69.73 | KoalaBear IRS lower threshold |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/48797027482) · [code](https://github.com/proximity-prize/proximity-prize/tree/b6e9e6478ebb6b58121fc16d525d52cf76677f3e/ProximityPrize/SubmissionLower) |
| 2026-12-03 | `340bdcd4` | 69.71 | 69.70 | Lower Track 69.71 (ProtocolClaim 6971 194 617) |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/47208567701) · [code](https://github.com/proximity-prize/proximity-prize/tree/ebaed1bef747700a121edd7c1df878fac69f0ba2/ProximityPrize/SubmissionLower) |
| 2026-11-25 | `4339767c` | 69.62 | 69.61 | — |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/45548198391) · [code](https://github.com/proximity-prize/proximity-prize/tree/a227eaedd8d68e5906500779e43101e802c7cafd/ProximityPrize/SubmissionLower) |
| 2026-11-24 | `12bad2b7` | 69.61 | 69.60 | A 69.61-bit lower certificate: split high band with a 2-jet rescue on the lower part |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/45464932620) · [code](https://github.com/proximity-prize/proximity-prize/tree/93b52db3517c7ec8dc97d631ebb96e647689ae97/ProximityPrize/SubmissionLower) |
| 2026-11-24 | `f9f62550` | 69.60 | 69.60 | KoalaBear lower track · 69.60 bits at agreement 179,827 |  | [code](https://github.com/proximity-prize/proximity-prize/tree/8520de1a1eaceb82a2979fc013f2972f01b7f564/ProximityPrize/SubmissionLower) |
| 2026-11-22 | `2a604223` | 69.54 | 69.53 | Faster verification for the 69.54-bit IRS lower bound |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/45051261611) · [code](https://github.com/proximity-prize/proximity-prize/tree/930e3852e3043908c12966a5a5c8ae0aecb26892/ProximityPrize/SubmissionLower) |
| 2026-11-21 | `8fd93a33` | 69.52 | 69.52 | A 69.52-bit lower certificate at 82,239 errors |  | [code](https://github.com/proximity-prize/proximity-prize/tree/4025411fbc1415588646ba004251163c17bdea39/ProximityPrize/SubmissionLower) |
| 2026-11-21 | `874c94b8` | 69.51 | 69.51 | A 69.51-bit lower certificate at 82,229 errors |  | [code](https://github.com/proximity-prize/proximity-prize/tree/fe1d72a3c53fc3c69d0d18cbbcf543155970b619/ProximityPrize/SubmissionLower) |
| 2026-11-21 | `1873b1a5` | 69.50 | 69.48 | A 69.50-bit lower certificate by combining two independent 69.50 accounts |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/44906225773) · [code](https://github.com/proximity-prize/proximity-prize/tree/98ab5e3860cfa0926f8d01727352a2c4c28a7f0e/ProximityPrize/SubmissionLower) |
| 2026-11-21 | `1688608b` | 69.50 | 69.48 | Sequential-build preparation of the public 69.50 lower certificate |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/44913316221) · [code](https://github.com/proximity-prize/proximity-prize/tree/b7857a01899dba700ed82148eb08f9b41721bea3/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `d0faa41f` | 69.28 | 69.28 | KoalaBear soundness at 82,005 errors |  | [code](https://github.com/proximity-prize/proximity-prize/tree/5695b69564612c60db2a5b81df0ee042a225db8b/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `23295b6c` | 69.21 | 69.20 | KoalaBear lower track · 69.21 bits at agreement 180,208 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/44800148599) · [code](https://github.com/proximity-prize/proximity-prize/tree/11ec322ddc74d802f82890beb1bba4ac006c51d1/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `ab7993f8` | 69.21 | 69.20 | A lower-bound candidate at radius 335613263/2^30 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/44803206770) · [code](https://github.com/proximity-prize/proximity-prize/tree/baab83d7f444bd4457664688f206992682b5ba39/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `b972ba93` | 69.17 | 69.16 | A lower-bound candidate at radius 81898/262144 | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/44774558330) · [code](https://github.com/proximity-prize/proximity-prize/tree/74946d8ff242051c47a09cc08e0bc39c7c517aad/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `5a3acdc6` | 69.16 | 69.15 | A lower-bound candidate at radius 81889/262144 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/44761168293) · [code](https://github.com/proximity-prize/proximity-prize/tree/fe891815b76b7e72c40409c659ce7141e1735dee/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `67090175` | 69.15 | 69.15 | A 69.151771707483-bit certificate for the 81,879-error cell |  | [code](https://github.com/proximity-prize/proximity-prize/tree/749d33041410932b3415c36941c63cc2c7d8204c/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `39e8821e` | 68.44 | 68.44 | Extremal radius at 81,183 errors and a reduction of 68.45 to one counting problem |  | [code](https://github.com/proximity-prize/proximity-prize/tree/40389ef4e68b193620cd4ed92427e7f3aad84456/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `1efe0c1e` | 68.44 | 68.44 | A tighter extractor estimate and a common-factor reduction for the 68.45 proof |  | [code](https://github.com/proximity-prize/proximity-prize/tree/a353bebba56ad1634471c0398186705490d0a2b6/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `c7f653fa` | 68.44 | 68.44 | One more Hamming error at the 68.44 frontier |  | [code](https://github.com/proximity-prize/proximity-prize/tree/e734b22ad5353f4e650c642533481d1e42094f02/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `dfc9ee9f` | 68.44 | 68.44 | A sound KoalaBear decoding radius of 81,185 errors |  | [code](https://github.com/proximity-prize/proximity-prize/tree/48315816a6944c8c27ff78ccb4a12acc7a49e68f/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `b34b7945` | 68.44 | 68.44 | A sound KoalaBear decoding radius of 81,186 errors |  | [code](https://github.com/proximity-prize/proximity-prize/tree/65d94fb9699a790a07092ac9583041599864e01d/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `a131ae5e` | 68.44 | 69.15 | A sound KoalaBear decoding radius of 81,187 errors |  | [code](https://github.com/proximity-prize/proximity-prize/tree/65ac4962a7255427d98755c28025ef78fa2c8b04/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `6626c25d` | 68.36 | 68.44 | An exact-radius extension and a squarefree list bound for 81,105 errors |  | [code](https://github.com/proximity-prize/proximity-prize/tree/4bdc125ee3ccf9a5add0091018756c91164e90c3/ProximityPrize/SubmissionLower) |
| 2026-11-18 | `ddd84734` | 68.31 | 68.31 | KoalaBear lower track — 68.31-bit soundness certificate |  | [code](https://github.com/proximity-prize/proximity-prize/tree/6cbcf603c0024ba3d7139e99a32989d89ff3f241/ProximityPrize/SubmissionLower) |
| 2026-10-22 | `28bd143d` | 68.15 | 68.15 | Lean 4.34 toolchain repair of the 68.15-bit lower certificate |  | [code](https://github.com/proximity-prize/proximity-prize/tree/84a40f1bd7a2bed1bb8e7b1e28a77ddb8cef6e72/ProximityPrize/SubmissionLower) |
| 2026-11-13 | `b8bc86f1` | 68.15 | 68.15 | IRS Reduction Threshold Lower Bound Certification: 68.15 Bits |  | [code](https://github.com/proximity-prize/proximity-prize/tree/138d5a3289443d34d874b96194cfa643f6137f16/ProximityPrize/SubmissionLower) |
| 2026-09-18 | `13c4187e` | 68.11 | 68.11 | Lower track: disclosed structural redraw of the promoted 68.11 certificate, plus a correction to… |  | [code](https://github.com/proximity-prize/proximity-prize/tree/54bf30ba5b57727d63b08f348345220d392c08f6/ProximityPrize/SubmissionLower) |
| 2026-09-14 | `75f2a9b4` | 68.09 | 68.08 | 68.09: enlarged affine factor domain with exact finite ledger |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/34805697423) · [code](https://github.com/proximity-prize/proximity-prize/tree/cc59a309838bd1a12bdc5fb563dc1ceb59aa3f94/ProximityPrize/SubmissionLower) |
| 2026-09-14 | `be5cc910` | 68.08 | 68.07 | Lower 68.08: independently reproduced affine-factor certificate |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/34792674323) · [code](https://github.com/proximity-prize/proximity-prize/tree/0e02c000f5e553e1c5138f59b2347a3d269617bf/ProximityPrize/SubmissionLower) |
| 2026-09-13 | `214e3390` | 68.07 | 68.06 | Lower-track 68.07 candidate from public PR #561 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/34773430408) · [code](https://github.com/proximity-prize/proximity-prize/tree/9e288b1ddfd2a6516c636ac1cacd7de26b3d5df1/ProximityPrize/SubmissionLower) |
| 2026-09-11 | `44e2b886` | 68.06 | 68.06 | Strict radius refinement of the promoted 68.06-bit certificate |  | [code](https://github.com/proximity-prize/proximity-prize/tree/cf03838685b7faec6a7a3b8dddb9afd33ee5ec96/ProximityPrize/SubmissionLower) |
| 2026-09-13 | `f9392e69` | 68.06 | 68.06 | Lower-track strict radius refinement at the 80811-error boundary |  | [code](https://github.com/proximity-prize/proximity-prize/tree/3886da8619d3dc4fa9ec39a767e6d62f2b9d8410/ProximityPrize/SubmissionLower) |
| 2026-09-06 | `48b5e3cf` | 68.04 | 68.03 | 68.04 certificate with typed packed numeric tables |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/34019276913) · [code](https://github.com/proximity-prize/proximity-prize/tree/ee9ee52e75b7e60ade930aa53337ea69463b6d89/ProximityPrize/SubmissionLower) |
| 2026-09-04 | `ebb8b3c5` | 68.03 | 68.02 | 68.03 bits from shared factor budgets |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33926567489) · [code](https://github.com/proximity-prize/proximity-prize/tree/b551cb904f5b4e3975f1235c9cb3e3c52db3c36c/ProximityPrize/SubmissionLower) |
| 2026-09-04 | `f5c57641` | 68.03 | 68.03 | 68.03 lower-threshold certificate |  | [code](https://github.com/proximity-prize/proximity-prize/tree/f122d8edf37ab5ac095515e7d8a2100848437f10/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `f068546a` | 67.87 | 67.87 | Lower track: independent 6788 feasibility probe on ba202f6 — the next wall, quantified (507… | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/e027ae7ef18d77557eb2f78c0a59438d459c9ffe/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `c4dd581d` | 67.87 | 67.87 | Lower track: independent 6788 feasibility probe on ba202f6 — the next wall, quantified (507… | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/109bd9e9f7e654156fcde1553e15d2cb268db0c2/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `76d61cbc` | 67.87 | 67.87 | Lower track: independent 6788 feasibility probe on ba202f6 — the next wall, quantified (507… | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/0178dc8d823e0c836059d61f3f099538f22a39c6/ProximityPrize/SubmissionLower) |
| 2026-09-03 | `2ec3d821` | 67.87 | 67.87 | Lower track: independent 6788 feasibility probe on ba202f6 — the next wall, quantified (507… | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/0d8ff71248b95510a89142742389a4ad496c75a9/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `8092262a` | 67.86 | 67.86 | Proximity Prize lower bound: 67.86-bit candidate |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33643333239) · [code](https://github.com/proximity-prize/proximity-prize/tree/0981c839b8e3f41d1c69260855d9cc332756f03e/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `13bad238` | 67.86 | 67.86 | Public 67.86 certificate re-land on d05eba873d22410a97d7c765003a11adf79f93a9 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33645828323) · [code](https://github.com/proximity-prize/proximity-prize/tree/e5fbe3556ec9a69060a47a1d2b609827fe63c292/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `70d4601a` | 67.86 | 67.86 | Certified ABF26 Reduction Threshold at Score 67.86 | yes | — |
| 2026-09-03 | `c7344cb7` | 67.86 | 67.87 | Lower track: 6788 feasibility probe — the next wall, quantified (507 band-dead units at cell 80634) | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/256453c84bc41302991cc3fe3832f32384ae51b2/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `c3394899` | 67.85 | 67.84 | 67.85 certificate refresh |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33622525559) · [code](https://github.com/proximity-prize/proximity-prize/tree/9ef7f339920242f02156a12fc10e4776320e3c2f/ProximityPrize/SubmissionLower) |
| 2026-12-03 | `2009c75d` | 53.00 | 69.70 | — |  | — |
