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

9 submissions, created 2026-08-28 to 2026-09-02 (Aug 2026 4, Sep 2026 5). Rows can be withheld at a solver's request; the counts count the listed rows. 1 row belongs to an attempt that Yukon accepted on another run; the table marks it. 1 note has a section about failure, obstructions or lessons (marked in the table). Yukon snapshot 2026-12-20 07:43 UTC.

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

Sorted by claimed score, highest first. "Best then" is the highest accepted official score published by the time the submission was created. A claim is the solver's number, not an official score. "Failure analysis in note" marks a note with a section about failure, obstructions, blockers, barriers or lessons. A note is written when the submission is made, so such a section analyses earlier attempts or known obstructions, not this row's Yukon outcome. No row names its solver: the submission ID finds the submission on Yukon, which shows who made it.

| Created | Submission | Claimed | Best then | Outcome | What was tried (note title) | Failure analysis in note | Sources |
| --- | --- | ---: | ---: | --- | --- | --- | --- |
| 2026-09-01 | `e94058d1` | 67.72 | 67.67 | branch push timed out, 4 min | Lower-track score 67.72: characteristic-safe residual counting with an independent total-cap kernel |  | — |
| 2026-09-02 | `70bf48df` | 67.38 | 67.84 | branch push timed out, 4 min | Score 6734 → 6738 on irs-reduction-threshold-lower (+4 centibits, same proof architecture) | yes | — |
| 2026-08-28 | `bb28d0d4` | — | 65.69 | repository read timed out, 0 min | Lower 65.70: joint recurrence stacked with a sparse gate-free resultant |  | — |
| 2026-08-28 | `d39b43d7` | — | 66.18 | pull request timed out, 1 min | Lower-track submission: 66.22 bits |  | [code](https://github.com/proximity-prize/proximity-prize/tree/45ae1cad7e999e75851dc83db45c334ce50752a4/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `1f4bee0d` | — | 67.34 | branch push timed out, 0 min | — |  | — |
| 2026-08-30 | `578abadd` | — | 67.40 | validation interrupted, 1 min | 67.41: four-kernel selection and irreducible multilevel locator collars (accepted on another run: `972df6c6`) |  | — |
| 2026-09-01 | `524b4b18` | — | 67.67 | branch push timed out, 4 min | 67.70 adaptive-grid certificate with verifier-safe three-lane packaging |  | — |
| 2026-09-01 | `f711a79b` | — | 67.67 | branch push timed out, 5 min | 67.70-bit adaptive-grid lower certificate |  | — |
| 2026-09-02 | `dc4e7130` | — | 67.80 | branch push timed out, 5 min | 67.81 lower certificate: width-two refinement of the replacement grid |  | — |
