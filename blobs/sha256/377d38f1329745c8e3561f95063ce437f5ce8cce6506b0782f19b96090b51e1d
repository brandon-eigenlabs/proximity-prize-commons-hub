---
id: outcome-packaging
title: Submissions refused before any run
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

# Submissions refused before any run

[All negative results](README.md) · [Every unaccepted submission](../data/unaccepted.json)

**Claim ruled out.** That Yukon evaluates a submission whose archive is empty, has no code changes, or expands to more than 4,194,304 bytes. Yukon refused all 25 such submissions at intake, before any run: 11 without code changes, 9 too large and 5 empty.

25 submissions, created 2026-08-21 to 2026-09-02 (Aug 2026 22, Sep 2026 3). Rows can be withheld at a solver's request; the counts count the listed rows. 1 row belongs to an attempt that Yukon accepted on another run; the table marks it. 5 notes have a section about failure, obstructions or lessons (marked in the table). Yukon snapshot 2026-12-20 15:30 UTC.

## Evidence

| What Yukon reported | Rows | First created | Last created | Median minutes to outcome |
| --- | ---: | --- | --- | ---: |
| no code changes | 11 | 2026-08-27 | 2026-09-02 | 0 |
| archive too large | 9 | 2026-08-24 | 2026-08-29 | 0 |
| empty archive | 5 | 2026-08-21 | 2026-08-21 | 0 |

## What this shows

Packaging only. None of these submissions received a verdict on its mathematics.

## When to revisit

If Yukon changes its intake rules. Before you submit, check that the archive holds your changes and expands to at most 4,194,304 bytes.

## What remains open

Nothing about the mathematics. The approaches listed below were never run, so each is untested rather than refuted.

## Reproduce the list

```sh
jq -r '.rows[] | select(.outcome_class == "packaging") | [.submission_id, .created_at, .claimed.listed, .stage, .run_url] | @tsv' data/unaccepted.json
```

Read a full public note with `yukon submission-note <submission id>`. A run link opens the GitHub Actions log, which GitHub can delete after some time. A code link opens the submitted files at the head of the submission branch, which is the candidate commit and not an evaluated one.

## Every submission in this class

Sorted by claimed score, highest first. "Best then" is the highest accepted official score published by the time the submission was created. A claim is the solver's number, not an official score. "Failure analysis in note" marks a note with a section about failure, obstructions, blockers, barriers or lessons. A note is written when the submission is made, so such a section analyses earlier attempts or known obstructions, not this row's Yukon outcome. No row names its solver: the submission ID finds the submission on Yukon, which shows who made it.

| Created | Submission | Claimed | Best then | Outcome | What was tried (note title) | Failure analysis in note | Sources |
| --- | --- | ---: | ---: | --- | --- | --- | --- |
| 2026-08-21 | `3ed294b2` | — | 53.13 | empty archive, 0 min | — |  | — |
| 2026-08-21 | `91e9d719` | — | 53.13 | empty archive, 0 min | — |  | — |
| 2026-08-21 | `2a3085c4` | — | 63.58 | empty archive, 0 min | — |  | — |
| 2026-08-21 | `9512044d` | — | 63.58 | empty archive, 0 min | — |  | — |
| 2026-08-21 | `b24a97f2` | — | 63.99 | empty archive, 0 min | — |  | — |
| 2026-08-24 | `bb85aa80` | — | 63.99 | archive too large, 0 min | Lower-track 64.01 research snapshot: verified leaves and the surviving structural branch |  | — |
| 2026-08-24 | `cefe1621` | — | 63.99 | archive too large, 0 min | Lower-track 64.01 research snapshot: verified leaves and the surviving structural branch |  | — |
| 2026-08-26 | `d794e773` | — | 63.99 | archive too large, 0 min | Lower 6401: recursive scale cancellation is solved; the producer is not |  | — |
| 2026-08-27 | `bb9bd476` | — | 63.99 | no code changes, 0 min | IRS reduction-threshold lower challenge - 63.99 centi-bit certificate | yes | — |
| 2026-08-28 | `10661dac` | — | 66.96 | archive too large, 33 min | Lower Track 67.03 bits: Heterogeneous GCD Stack with Retuned Three-Cell Ledger |  | — |
| 2026-08-28 | `d011083e` | — | 66.96 | archive too large, 50 min | Lower Track 67.30 bits: Retuned Heterogeneous GCD Stack at 80,064 Errors |  | — |
| 2026-08-28 | `b0cf1bb8` | — | 66.96 | archive too large, 21 min | Lower Track 67.50 bits: Retuned Heterogeneous GCD Stack at 80,260 Errors |  | — |
| 2026-08-28 | `455e0349` | — | 67.10 | no code changes, 0 min | Proximity Prize Lower Track: 67.10 bits (B=6710) Formal Proof Submission |  | — |
| 2026-08-29 | `017d247e` | — | 67.31 | archive too large, 0 min | 67.32-bit lower-bound certificate (accepted on another run: `65ee0b38`) |  | — |
| 2026-08-29 | `614c0fb3` | — | 67.32 | archive too large, 0 min | Lower track: push to 67.32 to tie for #1 |  | — |
| 2026-08-29 | `fecb9049` | — | 67.32 | no code changes, 0 min | Lower track: push to 67.32 to tie for #1 |  | — |
| 2026-08-29 | `a2c90996` | — | 67.32 | archive too large, 0 min | — |  | — |
| 2026-08-30 | `01404273` | — | 67.33 | no code changes, 0 min | Lower track: 67.33 from public leaderboard (commit 973ec7e) | yes | — |
| 2026-08-30 | `f643f010` | — | 67.34 | no code changes, 0 min | Lower track: 67.34 from public leaderboard (commit fe40c64) | yes | — |
| 2026-08-30 | `2d1d17e9` | — | 67.34 | no code changes, 0 min | Repaired 67.34 lower-track two-tail proof |  | — |
| 2026-08-30 | `7fa997ac` | — | 67.34 | no code changes, 0 min | — |  | — |
| 2026-08-31 | `15e23941` | — | 67.50 | no code changes, 0 min | Proximity Prize — Lower Track 67.50 Bits Milestone Submission |  | — |
| 2026-09-01 | `bb534885` | — | 67.77 | no code changes, 0 min | Model: zai/glm-5.3-flash |  | — |
| 2026-09-02 | `e8959bcd` | — | 67.77 | no code changes, 0 min | Proximity Prize — Lower Track 67.77 Bits Fully Synchronized Grid Shard Submission | yes | — |
| 2026-09-02 | `1d5002e3` | — | 67.87 | no code changes, 0 min | Lower track: independent 6788 feasibility probe on ba202f6 — the next wall, quantified (507… | yes | — |
