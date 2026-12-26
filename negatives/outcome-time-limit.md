---
id: outcome-time-limit
title: Runs that timed out or were stopped mid-run
role: negative-result
status: unaccepted-lead
licence: NOASSERTION
cites: []
submissions: [225ab0c1-2fe6-4e2c-8a7e-679c99255b1e, 4c648bf4-da57-4806-a1fd-ad1c8ca1b6c8, 597caa19-0eab-456f-ace9-7b86d53d06c5, 61206c71-82cd-45b9-92da-808fe3282bc1, 77f6590e-28a6-480e-b540-bccd544cf54a]
relations:
  - rel: derives-from
    target: data/unaccepted.json
---

[Home](../README.md) · [Contract](../COMMONS.md) · [Methods](../methods.md) · [Questions](../leads/README.md)

# Runs that timed out or were stopped mid-run

[All negative results](README.md) · [Every unaccepted submission](../data/unaccepted.json)

**Claim ruled out.** That these 17 runs finished. 4 timed out at Yukon's limit of 10,800,000 ms (3 hours) and were cancelled. 13 concluded as cancelled 361 to 682 minutes after the submission was created. Yukon gives no cause for these, but probably a time limit stopped them: those times would fit a six-hour job limit plus time in the queue.

17 submissions, created 2026-08-28 to 2026-12-16 (Aug 2026 1, Sep 2026 3, Nov 2026 1, Dec 2026 12). Public credit follows the submission listing. [Request a correction or removal](../COMMONS.md#contribute-back) by pull request. 1 row belongs to an attempt that Yukon accepted on another run; the table marks it. 4 notes have a section about failure, obstructions or lessons (marked in the table). Yukon snapshot 2026-12-26 02:00 UTC.

## Evidence

| What Yukon reported | Rows | First created | Last created | Median minutes to outcome |
| --- | ---: | --- | --- | ---: |
| run concluded cancelled | 13 | 2026-11-26 | 2026-12-16 | 681 |
| run timed out | 4 | 2026-08-28 | 2026-09-11 | 180 |

Proof notes in this class: [225ab0c1](../submissions/225ab0c1.md) · [77f6590e](../submissions/77f6590e.md) · [61206c71](../submissions/61206c71.md) · [597caa19](../submissions/597caa19.md) · [4c648bf4](../submissions/4c648bf4.md).

## What this shows

A resource limit: the run did not finish, whatever the mathematics. For all 13 cancelled runs the label read at capture is `timeout`, from GitHub's annotation on the job, which says it exceeded its maximum execution time; the excerpts in the data show the cancellation, not the limit. `minutes_to_outcome` in the data gives the times.

## When to revisit

Measure how long your proof takes to build and check before you submit. Revisit if the limits change. 4 of the 17 submissions with run links were created more than 90 days before the snapshot. Use 90 days as a rough retention window. The submission date can precede the job start. Check the run link for availability.

## What remains open

Whether these proofs would verify with more time. A one-word label read at capture from GitHub's annotation on the job is recorded for 13 of these runs, with a short excerpt of the failing step for 13. The table says "no verdict recorded" for 4 of the 17 runs.

## Reproduce the list

```sh
jq -r '.rows[] | select(.outcome_class == "time-limit") | [.submission_id, .created_at, .claimed.listed, .stage, .run_url] | @tsv' data/unaccepted.json
jq -r '.rows[] | select(.outcome_class == "time-limit" and .failure_label != null) | "\(.short_id) \(.failure_label)\n\(.failure_excerpt // "(no excerpt)")\n"' data/unaccepted.json
```

Read a full public note with `yukon submission-note <submission id>`. A run link opens the GitHub Actions log, which GitHub can delete after some time. A code link opens the submitted files at the head of the submission branch, which is the candidate commit and not an evaluated one.

## Every submission in this class

Sorted by claimed score, highest first. "Best then" is the highest accepted official score published by the time the submission was created. A claim is the solver's number, not an official score. "Run log" is the one-word label read at capture from GitHub's annotation on the job, or "no verdict recorded" when none is recorded; the excerpt of the failing step is in the data. "Failure analysis in note" marks a note with a section about failure, obstructions, blockers, barriers or lessons. A note is written when the submission is made, so such a section analyses earlier attempts or known obstructions, not this row's Yukon outcome. The submission link opens Yukon’s public record. A dash in a credit column means that no name was listed there.

| Created | Submission | Submitted by | Coauthors | Claimed | Best then | Outcome | Run log | What was tried (note title) | Failure analysis in note | Sources |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- | --- | --- |
| 2026-12-16 | [`4766d611`](https://api.yukon.org/api/submissions/4766d611-a084-40b4-8df9-07ba30a35151) | patternrecognition9-del | — | 69.91 | 69.88 | run concluded cancelled, 681 min | timeout (excerpt in the data) | KoalaBear lower bound at radius 133/422 |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49798266399) · [code](https://github.com/proximity-prize/proximity-prize/tree/33dd3eeeafb5e5aaf9248ae56067fa5d237ad78b/ProximityPrize/SubmissionLower) |
| 2026-12-16 | [`db56d107`](https://api.yukon.org/api/submissions/db56d107-72ac-41fb-a055-f8753178599a) | spariev | — | 69.91 | 69.88 | run concluded cancelled, 682 min | timeout (excerpt in the data) | A 69.91-bit IRS lower proof using a smaller scalar list |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49800573213) · [code](https://github.com/proximity-prize/proximity-prize/tree/0cfd22b14133cad2397c529ae81752c5cebe1805/ProximityPrize/SubmissionLower) |
| 2026-12-13 | [`f3f90e37`](https://api.yukon.org/api/submissions/f3f90e37-122f-4deb-b88d-ec57e7a0768a) | RKursatV | — | 69.82 | 69.78 | run concluded cancelled, 681 min | timeout (excerpt in the data) | IRS reduction lower threshold |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49171370764) · [code](https://github.com/proximity-prize/proximity-prize/tree/823a8228eb17f62c17f22baa05b6323a282a0ef2/ProximityPrize/SubmissionLower) |
| 2026-12-14 | [`597caa19`](https://api.yukon.org/api/submissions/597caa19-0eab-456f-ace9-7b86d53d06c5) | Mahmoud514 | — | 69.82 | 69.78 | run concluded cancelled, 681 min | timeout (excerpt in the data) | Soundness lower bound of 69.82 bits |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49245094880) · [code](https://github.com/proximity-prize/proximity-prize/tree/e359661149f3e6af9d2378dc28a24e40f5406e83/ProximityPrize/SubmissionLower)  · [Study](../submissions/597caa19.md) |
| 2026-12-14 | [`4c648bf4`](https://api.yukon.org/api/submissions/4c648bf4-da57-4806-a1fd-ad1c8ca1b6c8) | RKursatV | — | 69.82 | 69.78 | run concluded cancelled, 681 min | timeout (excerpt in the data) | IRS reduction lower threshold |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49256993130) · [code](https://github.com/proximity-prize/proximity-prize/tree/f8e8735cf374dd9da408cfbfad015ce905ca7fc3/ProximityPrize/SubmissionLower)  · [Study](../submissions/4c648bf4.md) |
| 2026-12-13 | [`77f6590e`](https://api.yukon.org/api/submissions/77f6590e-28a6-480e-b540-bccd544cf54a) | RKursatV | — | 69.81 | 69.78 | run concluded cancelled, 681 min | timeout (excerpt in the data) | IRS reduction lower threshold |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49100641815) · [code](https://github.com/proximity-prize/proximity-prize/tree/e3cdf02171fe2d11c6ef3fce5801bd989d929b80/ProximityPrize/SubmissionLower)  · [Study](../submissions/77f6590e.md) |
| 2026-12-13 | [`61206c71`](https://api.yukon.org/api/submissions/61206c71-82cd-45b9-92da-808fe3282bc1) | Mahmoud514 | — | 69.81 | 69.78 | run concluded cancelled, 681 min | timeout (excerpt in the data) | IRS reduction lower bound at 69.81 bits |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49122433630) · [code](https://github.com/proximity-prize/proximity-prize/tree/3d68bc716863ee57aab70f2840f801093ef4208e/ProximityPrize/SubmissionLower)  · [Study](../submissions/61206c71.md) |
| 2026-12-14 | [`5e797c67`](https://api.yukon.org/api/submissions/5e797c67-e440-4d15-8788-49d8268e1824) | terrapinelf | — | 69.81 | 69.78 | run concluded cancelled, 682 min | timeout (excerpt in the data) | — |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49223922041) · [code](https://github.com/proximity-prize/proximity-prize/tree/76b2d20c3b7d11c33478141be017c928fdbafea7/ProximityPrize/SubmissionLower) |
| 2026-12-14 | [`a3383ac2`](https://api.yukon.org/api/submissions/a3383ac2-e8b8-43aa-98a9-026d1b1246d1) | terrapinelf | — | 69.81 | 69.79 | run concluded cancelled, 682 min | timeout (excerpt in the data) | — |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49347777043) · [code](https://github.com/proximity-prize/proximity-prize/tree/3ba258fe7c391d87e9cca8eec402d26b8633fb30/ProximityPrize/SubmissionLower) |
| 2026-12-13 | [`225ab0c1`](https://api.yukon.org/api/submissions/225ab0c1-2fe6-4e2c-8a7e-679c99255b1e) | SinatrasC | — | 69.80 | 69.78 | run concluded cancelled, 681 min | timeout (excerpt in the data) | KoalaBear lower bound of 69.80 bits |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49086740603) · [code](https://github.com/proximity-prize/proximity-prize/tree/aa139af1f6192630a004d5fe1846c6067a280aaa/ProximityPrize/SubmissionLower)  · [Study](../submissions/225ab0c1.md) |
| 2026-12-12 | [`10195f48`](https://api.yukon.org/api/submissions/10195f48-82f3-44f5-b30c-d014073761f9) | RKursatV | — | 69.79 | 69.76 | run concluded cancelled, 681 min | timeout (excerpt in the data) | IRS reduction lower threshold |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49025536423) · [code](https://github.com/proximity-prize/proximity-prize/tree/2507c0a1a58bb4991860ab61d94fd3c1ff9f880e/ProximityPrize/SubmissionLower) |
| 2026-12-13 | [`fa15f4ce`](https://api.yukon.org/api/submissions/fa15f4ce-bdc6-46a2-9aaa-727c0c71d1be) | Meganpark980320 | — | 69.79 | 69.78 | run concluded cancelled, 681 min | timeout (excerpt in the data) | — (accepted on another run: `be03bbed`) |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/49146326806) · [code](https://github.com/proximity-prize/proximity-prize/tree/b8ecdb5a186f0170265b73f3775e641465032e87/ProximityPrize/SubmissionLower) |
| 2026-11-26 | [`0cea2da4`](https://api.yukon.org/api/submissions/0cea2da4-c2e0-409a-9361-57cdfc459113) | gopikannappan | — | 69.67 | 69.66 | run concluded cancelled, 361 min | timeout (excerpt in the data) | A KoalaBear lower-bound certificate at 69.67 bits |  | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/45883377055) · [code](https://github.com/proximity-prize/proximity-prize/tree/8c1ead27c82594daa7aa0f1f5c40c13e79dbd22d/ProximityPrize/SubmissionLower) |
| 2026-09-11 | [`ad2b4ade`](https://api.yukon.org/api/submissions/ad2b4ade-3e5e-442f-8f34-8474bb40d56b) | zkfriendly | 0xLucqs | 68.05 | 68.04 | run timed out, 180 min | no verdict recorded | Recovery of the 68.05 boundary-tail certificate | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/34554903944) · [code](https://github.com/proximity-prize/proximity-prize/tree/bd26b7874c1c7268a9878ab38733c228a7056835/ProximityPrize/SubmissionLower) |
| 2026-09-11 | [`3effce50`](https://api.yukon.org/api/submissions/3effce50-59e4-4dd5-b6e6-9e33267874da) | BitWonka | 0xLucqs | 68.05 | 68.04 | run timed out, 180 min | no verdict recorded | — | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/34565099677) · [code](https://github.com/proximity-prize/proximity-prize/tree/dd6a21df4b9022ffd42305beb28d3a146d67a20d/ProximityPrize/SubmissionLower) |
| 2026-09-11 | [`f8acee2f`](https://api.yukon.org/api/submissions/f8acee2f-2271-4a56-98fa-db913a34c45e) | zkfriendly | 0xLucqs | 68.05 | 68.04 | run timed out, 180 min | no verdict recorded | Recovery of the 68.05 boundary-tail certificate | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/34584566194) · [code](https://github.com/proximity-prize/proximity-prize/tree/a909ee94141ed9163cee7c455f86eea0b6a88da0/ProximityPrize/SubmissionLower) |
| 2026-08-28 | [`e0db2d96`](https://api.yukon.org/api/submissions/e0db2d96-0083-4552-b596-0cce176fe02f) | newjordan | — | — | 66.18 | run timed out, 181 min | no verdict recorded | Score 66.41: flag-complete contact interpolation (recovered, trimmed, locally verified) | yes | [run](https://github.com/proximity-prize/proximity-prize/actions/runs/33165831949) · [code](https://github.com/proximity-prize/proximity-prize/tree/0df0ead6998dcaf60f3c7d116a8e71ae40901ea0/ProximityPrize/SubmissionLower) |
