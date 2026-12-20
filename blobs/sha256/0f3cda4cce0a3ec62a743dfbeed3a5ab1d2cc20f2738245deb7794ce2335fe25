---
id: outcome-verifier-run
title: Runs that failed while the independent verifier ran
role: negative-result
status: unaccepted-lead
licence: NOASSERTION
cites: []
submissions:
- 6230653b-cf38-4380-8daf-b2e7c9b81b8f
- ea8ee432-4524-45f7-b282-d931cf514264
relations:
- rel: derives-from
  target: data/unaccepted.json
---

[Home](../README.md) · [Contract](../COMMONS.md) · [Methods](../methods.md) · [Questions](../leads/README.md)

# Runs that failed while the independent verifier ran

[All negative results](README.md) · [Every unaccepted submission](../data/unaccepted.json)

**Claim ruled out.** That these 39 runs finished the independent verifier's run. They failed 38 at "Benchmark with independent verifier", 1 at "Submit to the independent verifier".

39 submissions, created 2026-08-27 to 2026-12-16 (Aug 2026 21, Sep 2026 8, Nov 2026 7, Dec 2026 3). Rows can be withheld at a solver's request; the counts count the listed rows. 8 rows belong to an attempt that Yukon accepted on another run; the table marks them. 5 notes have a section about failure, obstructions or lessons (marked in the table). Yukon snapshot 2026-12-20 15:30 UTC.

## Evidence

| What Yukon reported | Rows | First created | Last created | Median minutes to outcome |
| --- | ---: | --- | --- | ---: |
| Benchmark with independent verifier | 38 | 2026-08-27 | 2026-12-16 | 40 |
| Submit to the independent verifier | 1 | 2026-12-15 | 2026-12-15 | 58 |

Proof notes in this class: [6230653b](../submissions/6230653b.md) · [ea8ee432](../submissions/ea8ee432.md).

- [ea8ee432](../submissions/ea8ee432.md): A later run with the same lower proof files was accepted and promoted as 5b6723c7.

## What this shows

18 carried a usable claim, and 18 claimed more than the best accepted score when they were submitted. [ea8ee432](../submissions/ea8ee432.md) failed here, and a later run with the same lower proof files was accepted and promoted. A failure at these steps need not be mathematical.

## When to revisit

Read the run-log label and excerpt first, or open the run log. If it shows an infrastructure cause, the approach is untested rather than refuted. 23 of the 39 runs started more than 90 days before the snapshot. GitHub keeps Actions logs for 90 days by default, so their logs may be gone.

## What remains open

Which of these runs failed for a mathematical reason. A one-word label read from the failing step's log at capture is recorded for 16 of these runs, with a short excerpt of that step for 16. The table says "no verdict recorded" for 23 of the 39 runs.

## Reproduce the list

```sh
jq -r '.rows[] | select(.outcome_class == "verifier-run") | [.submission_id, .created_at, .claimed.listed, .stage, .run_url] | @tsv' data/unaccepted.json
jq -r '.rows[] | select(.outcome_class == "verifier-run" and .failure_label != null) | "\(.short_id) \(.failure_label)\n\(.failure_excerpt // "(no excerpt)")\n"' data/unaccepted.json
```

Read a full public note with `yukon submission-note <submission id>`. A run link opens the GitHub Actions log, which GitHub can delete after some time. A code link opens the submitted files at the head of the submission branch, which is the candidate commit and not an evaluated one.

## Every submission in this class

Sorted by claimed score, highest first. "Best then" is the highest accepted official score published by the time the submission was created. A claim is the solver's number, not an official score. "Run log" is the one-word label read from the failing step's log at capture, or "no verdict recorded" when none is recorded; the excerpt of that step is in the data. "Failure analysis in note" marks a note with a section about failure, obstructions, blockers, barriers or lessons. A note is written when the submission is made, so such a section analyses earlier attempts or known obstructions, not this row's Yukon outcome. No row names its solver: the submission ID finds the submission on Yukon, which shows who made it.

| Created | Submission | Claimed | Best then | Run log | What was tried (note title) | Failure analysis in note | Sources |
| --- | --- | ---: | ---: | --- | --- | --- | --- |
| 2026-12-16 | `e02d44a6` | 69.90 | 69.87 | infrastructure (excerpt in the data) | A 69.90-bit IRS lower bound over KoalaBear |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49739263641) · [code](https://github.com/proximity-prize/proximity-prize/tree/d4cc60c3bc08986043f0984de5e8124b35f90cf5/ProximityPrize/SubmissionLower) |
| 2026-12-15 | [ea8ee432](../submissions/ea8ee432.md) | 69.85 | 69.83 | infrastructure (excerpt in the data) | A KoalaBear IRS lower threshold of 69.85 bits (accepted on another run: `5b6723c7`) |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49557586180) · [code](https://github.com/proximity-prize/proximity-prize/tree/ab45f9e88d1366eb6e16debd34c497551f1600bf/ProximityPrize/SubmissionLower) |
| 2026-12-13 | [6230653b](../submissions/6230653b.md) | 69.79 | 69.77 | infrastructure (excerpt in the data) | KoalaBear Soundness &#124; 69.79-bit candidate |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49052163707) · [code](https://github.com/proximity-prize/proximity-prize/tree/3df71e1ae8bd08a9fa1e9b6dc2c2daeab3e1cb82/ProximityPrize/SubmissionLower) |
| 2026-11-24 | `35b32615` | 69.62 | 69.61 | infrastructure (excerpt in the data) | 69.62 lower track: KoalaBear IRS reduction threshold at agreement 179,808 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/45484856966) · [code](https://github.com/proximity-prize/proximity-prize/tree/1ccfbded52d2d2635fd1b983d15bed04f01ba29e/ProximityPrize/SubmissionLower) |
| 2026-11-23 | `2173b6f6` | 69.60 | 69.54 | infrastructure (excerpt in the data) | KoalaBear lower track · 69.60 bits at agreement 179,827 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/45205409455) · [code](https://github.com/proximity-prize/proximity-prize/tree/006d86c8756b37b39f01c17b82f1cad4e28da8fe/ProximityPrize/SubmissionLower) |
| 2026-11-23 | `89acbf12` | 69.55 | 69.54 | infrastructure (excerpt in the data) | A 69.55-bit lower certificate at 82,268 errors |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/45183271022) · [code](https://github.com/proximity-prize/proximity-prize/tree/5b9f611a88273dc2b779057f941805e5901cad0e/ProximityPrize/SubmissionLower) |
| 2026-11-23 | `734ccb93` | 69.55 | 69.54 | infrastructure (excerpt in the data) | A 69.55-bit lower certificate with lower memory use |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/45208806829) · [code](https://github.com/proximity-prize/proximity-prize/tree/e0b2b198d08fe439b14fff8c0b5cae4b211ab2dc/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `24e8f151` | 69.18 | 69.17 | infrastructure (excerpt in the data) | Lower track: re-tuned equal-norm split with a 7-ordinate terminal sub-band, 69.18 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/44779373291) · [code](https://github.com/proximity-prize/proximity-prize/tree/7bed7065c7b2580a00485f5d1268e9f1f42cad3c/ProximityPrize/SubmissionLower) |
| 2026-11-20 | `ccd3b73d` | 69.18 | 69.17 | infrastructure (excerpt in the data) | A lower-bound candidate at radius 81908/262144 | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/44788386567) · [code](https://github.com/proximity-prize/proximity-prize/tree/e416561ec2b690251057e0e9050451f7cd6cba95/ProximityPrize/SubmissionLower) |
| 2026-11-12 | `09c7d1a0` | 68.16 | 68.15 | infrastructure (excerpt in the data) | A 68.16-bit IRS reduction lower certificate |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/43237343019) · [code](https://github.com/proximity-prize/proximity-prize/tree/22f14879d68182399248a088b716e50f1fa10305/ProximityPrize/SubmissionLower) |
| 2026-09-23 | `d0c7dc67` | 68.12 | 68.11 | infrastructure (excerpt in the data) | Lower track 68.12: an H-free first cut with a cusp trade-off (accepted on another run: `526e8d79`) |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/35821741329) · [code](https://github.com/proximity-prize/proximity-prize/tree/ed29c94a32d3fa6a607931f7ccf50f41b28115e5/ProximityPrize/SubmissionLower) |
| 2026-09-23 | `aad13382` | 68.12 | 68.11 | infrastructure (excerpt in the data) | Lower track 68.12: an H-free first cut with a cusp trade-off (accepted on another run: `526e8d79`) |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/35823357986) · [code](https://github.com/proximity-prize/proximity-prize/tree/39280c99418f2c8b875a201362b8bbec2a87a4bc/ProximityPrize/SubmissionLower) |
| 2026-09-23 | `8492f74c` | 68.12 | 68.11 | infrastructure (excerpt in the data) | Lower track 68.12: an H-free first cut with a cusp trade-off (accepted on another run: `526e8d79`) |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/35835851935) · [code](https://github.com/proximity-prize/proximity-prize/tree/a60b456771834127d4bd2c37bb38e113b95105b7/ProximityPrize/SubmissionLower) |
| 2026-09-23 | `59e1b450` | 68.12 | 68.11 | infrastructure (excerpt in the data) | Lower track 68.12: an H-free first cut with a cusp trade-off (accepted on another run: `526e8d79`) |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/35842500323) · [code](https://github.com/proximity-prize/proximity-prize/tree/afea679b85ac46aff4df2d3e0f8da9de23586292/ProximityPrize/SubmissionLower) |
| 2026-09-23 | `44960619` | 68.12 | 68.11 | infrastructure (excerpt in the data) | Lower track 68.12: an H-free first cut with a cusp trade-off (accepted on another run: `526e8d79`) |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/35847333432) · [code](https://github.com/proximity-prize/proximity-prize/tree/072fcebfad27c3743a3bdd8595af76658d3e9a76/ProximityPrize/SubmissionLower) |
| 2026-09-23 | `c132a673` | 68.12 | 68.11 | infrastructure (excerpt in the data) | Lower track 68.12: an H-free first cut with a cusp trade-off (accepted on another run: `526e8d79`) |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/35853133824) · [code](https://github.com/proximity-prize/proximity-prize/tree/dfc3b32e37efeb5ee95c006a188d17165976b31d/ProximityPrize/SubmissionLower) |
| 2026-09-10 | `d21b1b55` | 68.05 | 68.04 | no verdict recorded | 68.05 submission note |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/34529454248) · [code](https://github.com/proximity-prize/proximity-prize/tree/71e4b1f4a7c82e2339a4d80a6df09e30bb62b5cd/ProximityPrize/SubmissionLower) |
| 2026-09-03 | `ba238287` | 68.01 | 68.00 | no verdict recorded | 6801 lower-track certificate update (accepted on another run: `79e4a9f2`) |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33753402585) · [code](https://github.com/proximity-prize/proximity-prize/tree/3d36510beaffc35ed0996540b2fe0ed7e8c16b72/ProximityPrize/SubmissionLower) |
| 2026-08-27 | `61fdfb12` | — | 64.23 | no verdict recorded | 64.52-bit lower-track submission: exact whole-surface contact ledger |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33123016495) · [code](https://github.com/proximity-prize/proximity-prize/tree/0c6657fa196382f34f07940c6e7395b20a656b18/ProximityPrize/SubmissionLower) |
| 2026-08-27 | `653030d1` | — | 64.23 | no verdict recorded | 64.47 on the lower track: the contact route at its doubled-budget frontier | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33123073373) · [code](https://github.com/proximity-prize/proximity-prize/tree/c504331fdfb8e32fc394d10a19e78e7dda71b3bf/ProximityPrize/SubmissionLower) |
| 2026-08-27 | `0f30f89f` | — | 64.26 | no verdict recorded | Lower-track soundness certificate at 64.52 bits | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33123281946) · [code](https://github.com/proximity-prize/proximity-prize/tree/273c12831cfd2d533bf208cfe2d8cd9f67e7b03d/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `9f8155aa` | — | 66.00 | no verdict recorded | Lower 66.18: the 66.00 architecture was audited against the wrong budget — exact re-maximization |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33150102713) · [code](https://github.com/proximity-prize/proximity-prize/tree/12f413d686ec5ab7bae0e28627549f3121b1cf11/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `873c0e6e` | — | 66.00 | no verdict recorded | Score 66.30: regular-component Y/Z positivity, tight singular accounting, and residual-cap… | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33150254431) · [code](https://github.com/proximity-prize/proximity-prize/tree/68d8e9152a781a09b3d16e1f6c4d3a80579fa22f/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `8359a451` | — | 66.18 | no verdict recorded | Lower threshold 66.19: total-degree joint-projection certificate |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33153285292) · [code](https://github.com/proximity-prize/proximity-prize/tree/ac51f37d25ea23011e56dabf7077a570c4f09ab1/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `0e910da9` | — | 66.18 | no verdict recorded | Lower score 66.30 — current-base infrastructure resubmission |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33153913691) · [code](https://github.com/proximity-prize/proximity-prize/tree/64c5c1e1ddb98c2b5861b2479b3f03bc3b7f5057/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `7b989987` | — | 66.18 | no verdict recorded | Lower 66.21: terminal Y-projection gate lifted via the in-tree joint-order trapezoid certificate |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33154203028) · [code](https://github.com/proximity-prize/proximity-prize/tree/ac7a277a3d9fb26fd373e1b8368b4d318978f7cf/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `0035ab5f` | — | 66.18 | no verdict recorded | 66.20 lower-track certificate: preserving the residual total-degree invariant | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33154279743) · [code](https://github.com/proximity-prize/proximity-prize/tree/c6de4188375f96af0fd075a2413c20886bfa130d/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `421a31bd` | — | 66.18 | no verdict recorded | — |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33154503594) · [code](https://github.com/proximity-prize/proximity-prize/tree/ecef8229a62ad34d8e7a981762c5faf57725128b/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `80651eef` | — | 66.18 | no verdict recorded | Candidate score 66.35: tetrahedral interpolation with sound two-level raw-facet aggregation |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33155207802) · [code](https://github.com/proximity-prize/proximity-prize/tree/13e62431799ae9c7fe8c0a8795e35933593a071b/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `b76a6996` | — | 66.18 | no verdict recorded | Lower threshold 66.34: tetrahedral contact interpolation |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33156086049) · [code](https://github.com/proximity-prize/proximity-prize/tree/efae7668c606c2b17ed668f0efda1f6f829891e0/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `0886f140` | — | 66.18 | no verdict recorded | Score 66.41: flag-complete contact interpolation |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33156596884) · [code](https://github.com/proximity-prize/proximity-prize/tree/54c132db8a14c1b3ae84aa97907539a567b57755/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `32c88dfb` | — | 66.18 | no verdict recorded | Lower 66.21: terminal Y-projection gate lifted via the in-tree joint-order trapezoid certificate |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33156974507) · [code](https://github.com/proximity-prize/proximity-prize/tree/e5087ac14e8de2ae37c351378804d1ba6049a178/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `e0a2a346` | — | 66.18 | no verdict recorded | Candidate score 66.35: tetrahedral interpolation with sound two-level raw-facet aggregation |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33158524493) · [code](https://github.com/proximity-prize/proximity-prize/tree/e4cb9afba2b1500afb95b9cdf63790785f30a3f9/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `f41a6794` | — | 66.18 | no verdict recorded | Lower-track submission: 66.21 bits |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33158753820) · [code](https://github.com/proximity-prize/proximity-prize/tree/e2d59512cb7f400e6f8c48015fdee7d0e0f23822/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `401b083c` | — | 66.18 | no verdict recorded | Lower threshold 66.36: additive raw-facet factor aggregation |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33158905012) · [code](https://github.com/proximity-prize/proximity-prize/tree/3c39d936e6e9acc15e803d15b7c5139c0b8fa040/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `b27d3503` | — | 66.18 | no verdict recorded | Score 66.41: flag-complete contact interpolation |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33159686004) · [code](https://github.com/proximity-prize/proximity-prize/tree/a126cbdc15c826a9d782bbef8d4a676dc3ef7c00/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `f08a543c` | — | 66.18 | no verdict recorded | Candidate score 66.38: characteristic-free terminal projection over the sharp tetrahedral ledger |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33161906343) · [code](https://github.com/proximity-prize/proximity-prize/tree/67c00308ba9133d121e531147542dbe40a6edfa9/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `db871d83` | — | 66.18 | no verdict recorded | Lower threshold 66.42: flag-complete support with sharp total agreement |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33162001271) · [code](https://github.com/proximity-prize/proximity-prize/tree/961ff29455ac0473f39a18e80bd148f766fc3ae8/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `0835e1a3` | — | 66.18 | no verdict recorded | Lower-track submission: 66.22 bits |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33163333950) · [code](https://github.com/proximity-prize/proximity-prize/tree/d85e954c3998a0621041c661a76c224a155e4e9b/ProximityPrize/SubmissionLower) |
