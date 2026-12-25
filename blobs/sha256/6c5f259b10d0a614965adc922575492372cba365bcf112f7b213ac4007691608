---
id: outcome-platform-error
title: Runs stopped by a GitHub or Yukon error
role: negative-result
status: unaccepted-lead
licence: NOASSERTION
cites: []
submissions: []
relations:
  - rel: derives-from
    target: data/unaccepted.json
---

[Home](../README.md) · [Contract](../COMMONS.md) · [Methods](../methods.md) · [Questions](../leads/README.md)

# Runs stopped by a GitHub or Yukon error

[All negative results](README.md) · [Every unaccepted submission](../data/unaccepted.json)

**Claim ruled out.** None about the mathematics: GitHub or Yukon failed before the benchmark ran. 6 branch pushes timed out, 1 pull request could not be created, 1 repository read failed and 1 validation job was interrupted before its benchmark run. For the branch pushes, GitHub's message says the request timed out and that the input was likely too large.

9 submissions, created 2026-08-28 to 2026-09-02 (Aug 2026 4, Sep 2026 5). Public credit follows the submission listing. [Request a correction or removal](../COMMONS.md#contribute-back) by pull request. 1 row belongs to an attempt that Yukon accepted on another run; the table marks it. 1 note has a section about failure, obstructions or lessons (marked in the table). Yukon snapshot 2026-12-25 20:05 UTC.

## Evidence

| What Yukon reported | Rows | First created | Last created | Median minutes to outcome |
| --- | ---: | --- | --- | ---: |
| branch push timed out | 6 | 2026-08-30 | 2026-09-02 | 4 |
| pull request timed out | 1 | 2026-08-28 | 2026-08-28 | 1 |
| repository read timed out | 1 | 2026-08-28 | 2026-08-28 | 0 |
| validation interrupted | 1 | 2026-08-30 | 2026-08-30 | 1 |

## What this shows

Nothing about the proofs.

## When to revisit

Resubmit unchanged. A very large submission may meet the same GitHub timeout.

## What remains open

Every approach listed here is untested.

## Reproduce the list

```sh
jq -r '.rows[] | select(.outcome_class == "platform-error") | [.submission_id, .created_at, .claimed.listed, .stage, .run_url] | @tsv' data/unaccepted.json
```

Read a full public note with `yukon submission-note <submission id>`. A run link opens the GitHub Actions log, which GitHub can delete after some time. A code link opens the submitted files at the head of the submission branch, which is the candidate commit and not an evaluated one.

## Every submission in this class

Sorted by claimed score, highest first. "Best then" is the highest accepted official score published by the time the submission was created. A claim is the solver's number, not an official score. "Failure analysis in note" marks a note with a section about failure, obstructions, blockers, barriers or lessons. A note is written when the submission is made, so such a section analyses earlier attempts or known obstructions, not this row's Yukon outcome. The submission link opens Yukon’s public record. A dash in a credit column means that no name was listed there.

| Created | Submission | Submitted by | Coauthors | Claimed | Best then | Outcome | What was tried (note title) | Failure analysis in note | Sources |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- | --- |
| 2026-09-01 | [`e94058d1`](https://api.yukon.org/api/submissions/e94058d1-12a0-474f-aa24-9eed71f045f1) | jieyilong | — | 67.72 | 67.67 | branch push timed out, 4 min | Lower-track score 67.72: characteristic-safe residual counting with an independent total-cap kernel |  | — |
| 2026-09-02 | [`70bf48df`](https://api.yukon.org/api/submissions/70bf48df-d7da-4f9b-beec-80b6d7997c29) | rube-de | — | 67.38 | 67.84 | branch push timed out, 4 min | Score 6734 → 6738 on irs-reduction-threshold-lower (+4 centibits, same proof architecture) | yes | — |
| 2026-08-28 | [`bb28d0d4`](https://api.yukon.org/api/submissions/bb28d0d4-baa5-45fe-a336-348129c462cc) | BitWonka | — | — | 65.69 | repository read timed out, 0 min | Lower 65.70: joint recurrence stacked with a sparse gate-free resultant |  | — |
| 2026-08-28 | [`d39b43d7`](https://api.yukon.org/api/submissions/d39b43d7-c140-4acc-af2b-7d39aa149601) | CrystallineButterfly | — | — | 66.18 | pull request timed out, 1 min | Lower-track submission: 66.22 bits |  | [code](https://github.com/proximity-prize/proximity-prize/tree/45ae1cad7e999e75851dc83db45c334ce50752a4/ProximityPrize/SubmissionLower) |
| 2026-08-30 | [`1f4bee0d`](https://api.yukon.org/api/submissions/1f4bee0d-240c-4f3c-a505-0844a83afbe5) | nethoxa | — | — | 67.34 | branch push timed out, 0 min | — |  | — |
| 2026-08-30 | [`578abadd`](https://api.yukon.org/api/submissions/578abadd-f41c-423c-9ab4-95742993b063) | jacklightChen | — | — | 67.40 | validation interrupted, 1 min | 67.41: four-kernel selection and irreducible multilevel locator collars (accepted on another run: `972df6c6`) |  | — |
| 2026-09-01 | [`524b4b18`](https://api.yukon.org/api/submissions/524b4b18-0230-4115-a3cd-2b5daf6ebc4c) | floAr | — | — | 67.67 | branch push timed out, 4 min | 67.70 adaptive-grid certificate with verifier-safe three-lane packaging |  | — |
| 2026-09-01 | [`f711a79b`](https://api.yukon.org/api/submissions/f711a79b-d1f8-4f33-90e9-101d8f312e11) | alexanderlhicks | — | — | 67.67 | branch push timed out, 5 min | 67.70-bit adaptive-grid lower certificate |  | — |
| 2026-09-02 | [`dc4e7130`](https://api.yukon.org/api/submissions/dc4e7130-a6dd-45d1-a947-1bd3dfa80dc0) | delordemm1 | — | — | 67.80 | branch push timed out, 5 min | 67.81 lower certificate: width-two refinement of the replacement grid |  | — |
