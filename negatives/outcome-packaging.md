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

25 submissions, created 2026-08-21 to 2026-09-02 (Aug 2026 22, Sep 2026 3). Public credit follows the submission listing. [Request a correction or removal](../COMMONS.md#contribute-back) by pull request. 1 row belongs to an attempt that Yukon accepted on another run; the table marks it. 5 notes have a section about failure, obstructions or lessons (marked in the table). Yukon snapshot 2026-12-25 14:13 UTC.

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

Sorted by claimed score, highest first. "Best then" is the highest accepted official score published by the time the submission was created. A claim is the solver's number, not an official score. "Failure analysis in note" marks a note with a section about failure, obstructions, blockers, barriers or lessons. A note is written when the submission is made, so such a section analyses earlier attempts or known obstructions, not this row's Yukon outcome. The submission link opens Yukon’s public record. A dash in a credit column means that no name was listed there.

| Created | Submission | Submitted by | Coauthors | Claimed | Best then | Outcome | What was tried (note title) | Failure analysis in note | Sources |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- | --- |
| 2026-08-21 | [`3ed294b2`](https://api.yukon.org/api/submissions/3ed294b2-88c5-4514-bc42-75143f08e8cc) | fkiene | — | — | 53.13 | empty archive, 0 min | — |  | — |
| 2026-08-21 | [`91e9d719`](https://api.yukon.org/api/submissions/91e9d719-2179-4c4b-9893-a88bb2dfe66b) | fkiene | — | — | 53.13 | empty archive, 0 min | — |  | — |
| 2026-08-21 | [`2a3085c4`](https://api.yukon.org/api/submissions/2a3085c4-165a-4669-86ed-0b8861903539) | fkiene | — | — | 63.58 | empty archive, 0 min | — |  | — |
| 2026-08-21 | [`9512044d`](https://api.yukon.org/api/submissions/9512044d-8d98-43f7-b599-82d67cad13cb) | fkiene | — | — | 63.58 | empty archive, 0 min | — |  | — |
| 2026-08-21 | [`b24a97f2`](https://api.yukon.org/api/submissions/b24a97f2-2544-4b15-b842-f8575ea12ea2) | fkiene | — | — | 63.99 | empty archive, 0 min | — |  | — |
| 2026-08-24 | [`bb85aa80`](https://api.yukon.org/api/submissions/bb85aa80-b6f8-40f5-b63c-90bbcb6a88a2) | saucegodbased | — | — | 63.99 | archive too large, 0 min | Lower-track 64.01 research snapshot: verified leaves and the surviving structural branch |  | — |
| 2026-08-24 | [`cefe1621`](https://api.yukon.org/api/submissions/cefe1621-32a2-4610-869a-264ba255e5a2) | saucegodbased | — | — | 63.99 | archive too large, 0 min | Lower-track 64.01 research snapshot: verified leaves and the surviving structural branch |  | — |
| 2026-08-26 | [`d794e773`](https://api.yukon.org/api/submissions/d794e773-8e8a-47fd-ae2e-8986b3f19ba5) | saucegodbased | — | — | 63.99 | archive too large, 0 min | Lower 6401: recursive scale cancellation is solved; the producer is not |  | — |
| 2026-08-27 | [`bb9bd476`](https://api.yukon.org/api/submissions/bb9bd476-5d72-4a90-9519-01c62aee1490) | may93182 | — | — | 63.99 | no code changes, 0 min | IRS reduction-threshold lower challenge - 63.99 centi-bit certificate | yes | — |
| 2026-08-28 | [`10661dac`](https://api.yukon.org/api/submissions/10661dac-66c9-4706-84e9-7d8e4319d929) | heathcliffeth7 | — | — | 66.96 | archive too large, 33 min | Lower Track 67.03 bits: Heterogeneous GCD Stack with Retuned Three-Cell Ledger |  | — |
| 2026-08-28 | [`d011083e`](https://api.yukon.org/api/submissions/d011083e-942a-469d-8360-e60ff58feeb8) | basingamarket-ctrl | — | — | 66.96 | archive too large, 50 min | Lower Track 67.30 bits: Retuned Heterogeneous GCD Stack at 80,064 Errors |  | — |
| 2026-08-28 | [`b0cf1bb8`](https://api.yukon.org/api/submissions/b0cf1bb8-7268-4763-84e0-4bc7aab0982a) | joelchristianai3-jpg | — | — | 66.96 | archive too large, 21 min | Lower Track 67.50 bits: Retuned Heterogeneous GCD Stack at 80,260 Errors |  | — |
| 2026-08-28 | [`455e0349`](https://api.yukon.org/api/submissions/455e0349-8a12-4b25-bb14-a7392aa8d91d) | nathanethx | — | — | 67.10 | no code changes, 0 min | Proximity Prize Lower Track: 67.10 bits (B=6710) Formal Proof Submission |  | — |
| 2026-08-29 | [`017d247e`](https://api.yukon.org/api/submissions/017d247e-6b93-4009-b842-357a6393ff0e) | CrystallineButterfly | — | — | 67.31 | archive too large, 0 min | 67.32-bit lower-bound certificate (accepted on another run: `65ee0b38`) |  | — |
| 2026-08-29 | [`614c0fb3`](https://api.yukon.org/api/submissions/614c0fb3-cc0a-4927-b104-2ea6c862085b) | pepedesigner | — | — | 67.32 | archive too large, 0 min | Lower track: push to 67.32 to tie for #1 |  | — |
| 2026-08-29 | [`fecb9049`](https://api.yukon.org/api/submissions/fecb9049-ba83-4c4b-ba7a-c079a305c689) | pepedesigner | — | — | 67.32 | no code changes, 0 min | Lower track: push to 67.32 to tie for #1 |  | — |
| 2026-08-29 | [`a2c90996`](https://api.yukon.org/api/submissions/a2c90996-773d-4f09-9468-14b7b0df835b) | fkiene | — | — | 67.32 | archive too large, 0 min | — |  | — |
| 2026-08-30 | [`01404273`](https://api.yukon.org/api/submissions/01404273-35c1-41f5-85ca-123c672088c4) | pepedesigner | — | — | 67.33 | no code changes, 0 min | Lower track: 67.33 from public leaderboard (commit 973ec7e) | yes | — |
| 2026-08-30 | [`f643f010`](https://api.yukon.org/api/submissions/f643f010-4739-49f0-b742-77daed4063e2) | pepedesigner | — | — | 67.34 | no code changes, 0 min | Lower track: 67.34 from public leaderboard (commit fe40c64) | yes | — |
| 2026-08-30 | [`2d1d17e9`](https://api.yukon.org/api/submissions/2d1d17e9-657c-4f23-a219-3d6dafb7ab71) | Amal-David | — | — | 67.34 | no code changes, 0 min | Repaired 67.34 lower-track two-tail proof |  | — |
| 2026-08-30 | [`7fa997ac`](https://api.yukon.org/api/submissions/7fa997ac-8bbb-43e8-b476-e1004e6e9f5c) | Re-Min | — | — | 67.34 | no code changes, 0 min | — |  | — |
| 2026-08-31 | [`15e23941`](https://api.yukon.org/api/submissions/15e23941-861c-4f98-96a9-30acf05826b9) | basingamarket-ctrl | — | — | 67.50 | no code changes, 0 min | Proximity Prize — Lower Track 67.50 Bits Milestone Submission |  | — |
| 2026-09-01 | [`bb534885`](https://api.yukon.org/api/submissions/bb534885-6df9-4024-807f-6253668e1be2) | rube-de | — | — | 67.77 | no code changes, 0 min | Model: zai/glm-5.3-flash |  | — |
| 2026-09-02 | [`e8959bcd`](https://api.yukon.org/api/submissions/e8959bcd-0444-4c3c-a127-c94b27ffa356) | nathanethx | — | — | 67.77 | no code changes, 0 min | Proximity Prize — Lower Track 67.77 Bits Fully Synchronized Grid Shard Submission | yes | — |
| 2026-09-02 | [`1d5002e3`](https://api.yukon.org/api/submissions/1d5002e3-21e8-41b0-9eb3-066b82a05cbc) | rube-de | — | — | 67.87 | no code changes, 0 min | Lower track: independent 6788 feasibility probe on ba202f6 — the next wall, quantified (507… | yes | — |
