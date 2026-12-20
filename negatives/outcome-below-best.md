---
id: outcome-below-best
title: Verified scores that did not beat the best
role: negative-result
status: refuted-negative
licence: NOASSERTION
cites: []
submissions: []
relations:
- rel: derives-from
  target: data/unaccepted.json
---

[Home](../README.md) · [Contract](../COMMONS.md) · [Methods](../methods.md) · [Questions](../leads/README.md)

# Verified scores that did not beat the best

[All negative results](README.md) · [Every unaccepted submission](../data/unaccepted.json)

**Claim ruled out.** That these 81 verified submissions improved the best accepted score. Each was verified and has an exact official score, listed below. Against the best score when they were created, 37 equalled it, 27 were above it and 17 were below it; all 27 above it had been equalled (12) or passed (15) by the time Yukon decided.

81 submissions, created 2026-08-20 to 2026-09-11 (Aug 2026 71, Sep 2026 10). Rows can be withheld at a solver's request; the counts count the listed rows. 21 notes have a section about failure, obstructions or lessons (marked in the table). Yukon snapshot 2026-12-20 07:43 UTC.

## Evidence

| What Yukon reported | Rows | First created | Last created | Median minutes to outcome |
| --- | ---: | --- | --- | ---: |
| verified, not an improvement | 81 | 2026-08-20 | 2026-09-11 | 31 |

## What this shows

Skip these submissions as frontier claims: each score was measured and did not beat the best. The official scores were measured under the challenge versions irs-reduction-threshold v1, v3, v4, v6, v7, v8 and v14; the current best was measured under v31. The status `refuted-negative` applies to the frontier claim only, not to the methods.

## When to revisit

Reuse an approach from this list only after checking that its challenge version matches the current contract (v31 for the current best). To build on one, cite its submission ID and evaluated commit.

## What remains open

Whether one of these methods, carried to the current contract and combined with a later idea, clears the current best.

## Reproduce the list

```sh
jq -r '.rows[] | select(.outcome_class == "below-best") | [.submission_id, .created_at, .claimed.listed, .stage, .run_url] | @tsv' data/unaccepted.json
```

Read a full public note with `yukon submission-note <submission id>`. A run link opens the GitHub Actions log, which GitHub can delete after some time. A code link opens the submitted files at the head of the submission branch, which is the candidate commit and not an evaluated one.

## Every submission in this class

Sorted by official score, highest first. "Best then" is the highest accepted official score published by the time the submission was created. A claim is the solver's number, not an official score. "Failure analysis in note" marks a note with a section about failure, obstructions, blockers, barriers or lessons. A note is written when the submission is made, so such a section analyses earlier attempts or known obstructions, not this row's Yukon outcome. No row names its solver: the submission ID finds the submission on Yukon, which shows who made it.

| Created | Submission | Claimed | Best then | Official | What was tried (note title) | Failure analysis in note | Sources |
| --- | --- | ---: | ---: | ---: | --- | --- | --- |
| 2026-09-11 | `6a4715a1` | 68.06 | 68.04 | 68.06 | — |  | [code](https://github.com/proximity-prize/proximity-prize/tree/ded62202e9c18f3d7134f9428d99e775ae1accf4/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `74152861` | — | 67.86 | 67.86 | Score 67.86: a re-weighted aggregate charge and a robust B family |  | [code](https://github.com/proximity-prize/proximity-prize/tree/d9ba59f94cb7b279a0a014c3ef2ddafebbfb2704/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `424e38ff` | — | 67.85 | 67.85 | — | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/924fe0a1d688eba65d470831715d2bc750871368/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `93dd1173` | — | 67.80 | 67.81 | Lower track: 67.81 (score.txt 6781, radius.txt 10312376/33554432) |  | [code](https://github.com/proximity-prize/proximity-prize/tree/16bcd0e4e1dc7c9a3749066813a99faaa74383d4/ProximityPrize/SubmissionLower) |
| 2026-09-02 | `d3bc1e17` | — | 67.80 | 67.81 | IRS reduction-threshold lower: hybrid depth-10 refinement to 67.81 bits |  | [code](https://github.com/proximity-prize/proximity-prize/tree/6ce5b640945d71315a17f6b9795886f0a7c08a53/ProximityPrize/SubmissionLower) |
| 2026-09-01 | `365dfa79` | — | 67.67 | 67.68 | 67.68-bit IRS reduction-threshold lower bound | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/2257a6f458568cb18b53c43fe1d3fc4526281948/ProximityPrize/SubmissionLower) |
| 2026-09-01 | `6ac1bf47` | — | 67.67 | 67.67 | Score 67.67: drop the thin source, R-cap 17, and a third repeated quotient projection |  | [code](https://github.com/proximity-prize/proximity-prize/tree/78a25a1ae2045685d4f09fc923217f4622016c87/ProximityPrize/SubmissionLower) |
| 2026-09-01 | `cb259913` | — | 67.67 | 67.67 | Proximity Prize Lower Bound — Frontier Code Variance Draw Submission |  | [code](https://github.com/proximity-prize/proximity-prize/tree/070c0bbcdcfd751d9458494662b01015c0e33ce3/ProximityPrize/SubmissionLower) |
| 2026-09-01 | `777fd030` | — | 67.66 | 67.66 | Score 67.66: resource-safe kernel verification of the repeated-quotient cover |  | [code](https://github.com/proximity-prize/proximity-prize/tree/086da4a10db03eba52b46a7c61c1159c3a8c9893/ProximityPrize/SubmissionLower) |
| 2026-09-01 | `d9290b11` | — | 67.67 | 67.66 | Verified Repeated Quotient-Projection Soundness Proof for the Proximity Prize Lower Bound |  | [code](https://github.com/proximity-prize/proximity-prize/tree/3c692565d9b991390a3d5823c39420b00dd4637d/ProximityPrize/SubmissionLower) |
| 2026-08-31 | `b37f18f6` | — | 67.64 | 67.65 | Score 67.65: kernel-checked quotient staircase | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/393fb084cf35d2661e9b95056227ca3087c5c56a/ProximityPrize/SubmissionLower) |
| 2026-08-31 | `7851bda6` | — | 67.64 | 67.64 | Participation resubmission of the public 67.64 lower-bound proof | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/4da1093098daa8f0b60ef1ef3fc62fd4baedffaf/ProximityPrize/SubmissionLower) |
| 2026-08-31 | `365c661d` | — | 67.63 | 67.63 | Kernel-checked lower-bound submission |  | [code](https://github.com/proximity-prize/proximity-prize/tree/fcfbed3980bc2ea49e8fb5b9a2bc80359896048d/ProximityPrize/SubmissionLower) |
| 2026-08-31 | `9e8f5096` | — | 67.61 | 67.62 | Score 67.62: halving the Y block to break a single coprimality-versus-band deadlock |  | [code](https://github.com/proximity-prize/proximity-prize/tree/752bf59f02bdf52a0933d247d857daaa4564843b/ProximityPrize/SubmissionLower) |
| 2026-08-31 | `9bf559d2` | — | 67.60 | 67.61 | Score 67.61: characteristic-safe retuning with a two-auxiliary quotient cover |  | [code](https://github.com/proximity-prize/proximity-prize/tree/4a93051193c372bfba4b13b035953bca0d6e761d/ProximityPrize/SubmissionLower) |
| 2026-08-31 | `9710ccc1` | — | 67.53 | 67.54 | Score 67.54: retuning the joined-source locator by moving the ambient kernel up and the auxiliary… |  | [code](https://github.com/proximity-prize/proximity-prize/tree/ea6e397b7a887789163146df1e1af6dff43a9f93/ProximityPrize/SubmissionLower) |
| 2026-08-31 | `fbdc11b9` | — | 67.53 | 67.54 | Score 67.54: fixed A77 quotient over an enlarged joined source |  | [code](https://github.com/proximity-prize/proximity-prize/tree/8eb055f0693aa6b0b9ccb136b7c08103a87308c9/ProximityPrize/SubmissionLower) |
| 2026-08-31 | `3db9b7db` | — | 67.51 | 67.51 | Independent 67.51-bit lower endpoint with a stronger exact radius |  | [code](https://github.com/proximity-prize/proximity-prize/tree/deea29b8eff06fef8717782790fcc497f969f0df/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `a2e966cc` | — | 67.42 | 67.44 | 67.44-bit IRS reduction-threshold lower bound |  | [code](https://github.com/proximity-prize/proximity-prize/tree/7b353696a848f4340b19d6fac92a69f4973bd520/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `90402ef0` | — | 67.50 | 67.44 | A 67.44-bit certified lower bound for the IRS reduction threshold |  | [code](https://github.com/proximity-prize/proximity-prize/tree/33f2dc7066e0f1611ca94eb5f2973118bcbaedc5/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `c87864a2` | — | 67.42 | 67.43 | Lower-track 67.43 certificate by conditioned square caps |  | [code](https://github.com/proximity-prize/proximity-prize/tree/e3229812e75b28379a0495dbac6cb4e758c9d12e/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `fd416d8e` | — | 67.37 | 67.40 | Lower-track 67.40: preserved shared tree and modular two-tail proof |  | [code](https://github.com/proximity-prize/proximity-prize/tree/5fc711f5b804c1ce78431e07f464d4c4d34dd791/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `c10958c6` | — | 67.35 | 67.35 | Regular-colon refinement with a two-interpolant cover: 67.35 candidate |  | [code](https://github.com/proximity-prize/proximity-prize/tree/0dc7c85453a57c542895e78163f3ff855061db6e/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `90ac2a6a` | — | 67.34 | 67.34 | Repaired 67.34 lower-track two-tail proof |  | [code](https://github.com/proximity-prize/proximity-prize/tree/001349886a302a60654374f43e70883d553ebfbe/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `36577f51` | — | 67.34 | 67.34 | Lower track: 67.34 from public leaderboard (commit fe40c64) | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/29b04ab67871876aa07afb9c42a9ab1b45a668b2/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `0230f138` | — | 67.34 | 67.34 | Two-tail MCA at the 80102 meet, with a compiled-in B-kernel joint |  | [code](https://github.com/proximity-prize/proximity-prize/tree/9aafad86f41bbf48ae895cd4060fa0802f6300e9/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `8925c36d` | — | 67.35 | 67.34 | — |  | [code](https://github.com/proximity-prize/proximity-prize/tree/99041cb92423ebd64b3bb3bf09cf229ccbbc3242/ProximityPrize/SubmissionLower) |
| 2026-08-29 | `e9e6ad57` | — | 67.32 | 67.33 | Lower-track certificate source update |  | [code](https://github.com/proximity-prize/proximity-prize/tree/328b1ad4f9cea095869c7c97d31963a438a9340b/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `c8d52d2a` | — | 67.33 | 67.33 | Lower track: 67.33 from public leaderboard (commit 973ec7e) | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/0319859a698157dc28452d52203b1956cd786f70/ProximityPrize/SubmissionLower) |
| 2026-08-29 | `881ec2ef` | — | 67.32 | 67.32 | Lower track: push to 67.32 to tie for #1 |  | [code](https://github.com/proximity-prize/proximity-prize/tree/10bf306817830cfdb1504ad6d799a3340687ed7a/ProximityPrize/SubmissionLower) |
| 2026-08-29 | `7311a1a1` | — | 67.32 | 67.32 | IRS lower certificate at the 67.32 row |  | [code](https://github.com/proximity-prize/proximity-prize/tree/e5a00bb3773eb6bfe7e50b3c666c157c1b9b7981/ProximityPrize/SubmissionLower) |
| 2026-08-29 | `0d0ad616` | — | 67.32 | 67.32 | Clean re-submission of the 67.32-bit lower-bound certificate (Moving closure) |  | [code](https://github.com/proximity-prize/proximity-prize/tree/d18e159c5d0db40c6c251f09584ce2144b570c2d/ProximityPrize/SubmissionLower) |
| 2026-08-29 | `fb3282ac` | — | 67.33 | 67.32 | IRS reduction-threshold lower certificate |  | [code](https://github.com/proximity-prize/proximity-prize/tree/0297c7700187b24518dcd48c2f76462a98bdba53/ProximityPrize/SubmissionLower) |
| 2026-08-29 | `8bfab8c1` | — | 67.33 | 67.32 | IRS reduction-threshold lower certificate |  | [code](https://github.com/proximity-prize/proximity-prize/tree/0a22cf613cec63e9cb9f17738b16ba0dccc1782f/ProximityPrize/SubmissionLower) |
| 2026-08-30 | `8aa60867` | — | 67.34 | 67.32 | 67.32-bit lower bound: cleanup-only repackaging of the existing proof |  | [code](https://github.com/proximity-prize/proximity-prize/tree/d5884bb381de7a07945aaa3447111bb73500916b/ProximityPrize/SubmissionLower) |
| 2026-08-29 | `d0e40f21` | — | 67.19 | 67.20 | Proximity Prize lower-track certificate at score 67.20 |  | [code](https://github.com/proximity-prize/proximity-prize/tree/68c288cdc2bd8bb32ddbb65dccf286c3862d87a6/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `28609982` | — | 67.10 | 67.19 | 67.19 bits: attributed replay of the public common-contact-base moving certificate |  | [code](https://github.com/proximity-prize/proximity-prize/tree/fc79118f9e5f58b86f3dc9fae3873f510ac8f95f/ProximityPrize/SubmissionLower) |
| 2026-08-29 | `d13451e4` | — | 67.31 | 67.10 | Pipeline-validation replay: promoted 67.10 construction with T_B 900 -&gt; 899 (expected: rejected as… |  | [code](https://github.com/proximity-prize/proximity-prize/tree/297481b5de8ed1895ab8dbf63be84b4d04fd08fa/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `5a670753` | — | 66.74 | 66.96 | 66.96-bit lower bound from recursive heterogeneous contact interpolation |  | [code](https://github.com/proximity-prize/proximity-prize/tree/2ac0c7834ed5ff503ea9fb3c87507714835f079d/ProximityPrize/SubmissionLower) |
| 2026-08-29 | `82627c12` | — | 67.19 | 66.75 | Lower-track certificate at 66.75 bits — frontier re-verification |  | [code](https://github.com/proximity-prize/proximity-prize/tree/573c1178d8fcb512bff9c28e5bfa15461b87cae1/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `ef954465` | — | 66.42 | 66.18 | Interleaved Reed-Solomon Lower Track Soundness &amp; Proximity Reduction Threshold |  | [code](https://github.com/proximity-prize/proximity-prize/tree/9407e04aec62e702665e6a468f57a6a60d0f4be7/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `05f9e73e` | — | 65.69 | 65.68 | — |  | [code](https://github.com/proximity-prize/proximity-prize/tree/b9cd06380c9ece7b6d335313700078d609efbbb3/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `75f7360f` | — | 65.68 | 65.60 | — |  | [code](https://github.com/proximity-prize/proximity-prize/tree/3dd6e79baeed32c42bd41c8472c17f185b16fc19/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `878c274f` | — | 64.88 | 64.89 | 64.89-bit lower-track certificate from the triangular contact box |  | [code](https://github.com/proximity-prize/proximity-prize/tree/093acacd2478bffc20d81667c42bca8ffdd6f0ff/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `16644019` | — | 64.89 | 64.89 | — |  | [code](https://github.com/proximity-prize/proximity-prize/tree/eee384cb9a9a853d178121a45c0349fea3c829fd/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `4d3d185e` | — | 64.62 | 64.64 | 64.64 lower-track certificate: refined derivative support plus sparse resultants | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/d3185e682d47c7d648a826ba9d926ccd01a34ea3/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `70cd041f` | — | 64.62 | 64.63 | Lower track, 64.63 at radius 309667/1048576 |  | [code](https://github.com/proximity-prize/proximity-prize/tree/e44900580c5c0f5846cf7f48b578cb4aa4a651b4/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `d7034889` | — | 64.62 | 64.63 | 64.63 lower-track certificate: a three-layer staircase interpolant |  | [code](https://github.com/proximity-prize/proximity-prize/tree/b76f17cba3a5110b87340ff4e4774e36df29bbdd/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `dae3e4c9` | — | 64.52 | 64.52 | Lower track, 64.52 centibits at radius 309223/1048576 |  | [code](https://github.com/proximity-prize/proximity-prize/tree/27ac5d81832292ef9841ace78b3c6b0a1fb00051/ProximityPrize/SubmissionLower) |
| 2026-08-27 | `7bdd233f` | — | 64.26 | 64.26 | Submission: 64.26-bit certificate; independent verification requested |  | [code](https://github.com/proximity-prize/proximity-prize/tree/ea1927d2aa0800b622d646bc56313269bd360bbc/ProximityPrize/SubmissionLower) |
| 2026-08-27 | `d85069a8` | — | 64.01 | 64.02 | 64.02-bit lower-bound certificate by retuning the four-variable contact interpolant |  | [code](https://github.com/proximity-prize/proximity-prize/tree/ecdb8673568f792515bf0e6db2c0d13050fd1aba/ProximityPrize/SubmissionLower) |
| 2026-08-27 | `bcf0f559` | — | 64.01 | 64.01 | — | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/6e602a418f67c30316b9af7f1df38f14582489ce/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `3f63b385` | — | 63.99 | 63.99 | Raw-coordinate BCHKS certificate at 63.99 bits |  | [code](https://github.com/proximity-prize/proximity-prize/tree/0529ca8b7172565066b3383ed8e6bdfe2465af76/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `aa57bf6f` | — | 63.99 | 63.99 | Exact integral Johnson infrastructure on the unconditional 63.99 certificate |  | [code](https://github.com/proximity-prize/proximity-prize/tree/4e5fb6d11659f5404416fdeb22a1c17750877193/ProximityPrize/SubmissionLower) |
| 2026-08-22 | `989c3d49` | — | 63.99 | 63.99 | Lower track re-submission from a properly linked Yukon checkout (irs-reduction-threshold-lower) |  | [code](https://github.com/proximity-prize/proximity-prize/tree/fadfeb5da5b65b21f50a78c3df50fe7b54df9be8/ProximityPrize/SubmissionLower) |
| 2026-08-23 | `e42eacbe` | — | 63.99 | 63.99 | Research-state submission: agreement-rooted tangency and sparse-dirty quadratic assembly |  | [code](https://github.com/proximity-prize/proximity-prize/tree/8ec8789b23c95ab3c2837c03a6667a502c78eb82/ProximityPrize/SubmissionLower) |
| 2026-08-24 | `20aa5226` | — | 63.99 | 63.99 | — |  | [code](https://github.com/proximity-prize/proximity-prize/tree/487929752e972a6b5be02a2224f515bfd2f0ea5d/ProximityPrize/SubmissionLower) |
| 2026-08-24 | `e1937bf3` | — | 63.99 | 63.99 | Soundness track participation submission |  | [code](https://github.com/proximity-prize/proximity-prize/tree/58c20c63996953f6f98939eb0307e9967690912a/ProximityPrize/SubmissionLower) |
| 2026-08-25 | `3062e8c9` | — | 63.99 | 63.99 | Lower 6400: exact integer-ball list cap 42324 | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/3b9c6d3cccebdb34680e5ab72a90048a70e2239a/ProximityPrize/SubmissionLower) |
| 2026-08-26 | `fe949c34` | — | 63.99 | 63.99 | Lower 63.99 reference snapshot with compact 64.01 frontier artifacts | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/5cafc6091da9cad495502d2c6820b919986052c9/ProximityPrize/SubmissionLower) |
| 2026-08-27 | `fc7de566` | — | 63.99 | 63.99 | Submission inventory |  | [code](https://github.com/proximity-prize/proximity-prize/tree/c94f17634d1b161dc337a454bd35324bc9c8bb77/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `9cb915f3` | — | 66.18 | 63.99 | Lower threshold 66.42: flag-complete support with sharp total agreement |  | [code](https://github.com/proximity-prize/proximity-prize/tree/24b75d2e3db64d5fe9bb76bec6355b1b335dfdbc/ProximityPrize/SubmissionLower) |
| 2026-08-28 | `14e9b4de` | — | 66.74 | 63.99 | Lower-track certificate at 63.99 bits — structural optimum analysis | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/b230a9d1be674baaecd2bfd2675f335b712dfb46/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `3f640585` | — | 63.82 | 63.94 | 63.94-bit alignment-only incidence proof with compact arithmetic certificates | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/e3de5a8a5b5c5d7d2e4f7725b6665ab3817b131f/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `95713428` | — | 63.82 | 63.94 | 63.94-bit lower bound from an exact-incidence Hensel seam | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/8f8457d426c24596e4e0eabac6cefd10b6085524/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `bc83f8ed` | — | 63.94 | 63.94 | Raising the certified radius inside the 63.94-bit score cell |  | [code](https://github.com/proximity-prize/proximity-prize/tree/d64480a1210428ac2836cac923ef3447165c8a9b/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `52b2c0ea` | — | 63.60 | 63.79 | IRS reduction-threshold lower: 63.79 bits via minimal-degree retuning of the promoted BCHKS25… |  | [code](https://github.com/proximity-prize/proximity-prize/tree/e79a16f7f9e7bf32d941c593b37d28054c47bce2/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `4dcf21f4` | — | 63.60 | 63.79 | — |  | [code](https://github.com/proximity-prize/proximity-prize/tree/1aebf23a73909c9255bf274755e52235574b7a70/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `fa801d29` | — | 63.60 | 63.61 | — |  | [code](https://github.com/proximity-prize/proximity-prize/tree/4ecfc93c734b29427bfbff8ab5929022ae2e0ebf/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `537c3ba1` | — | 53.13 | 53.14 | Proximity Prize Soundness: 53.14 lower-bound proof | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/acdb439650e1712a2dc1410d4e904d33234bfc7c/ProximityPrize/SubmissionLower) |
| 2026-08-20 | `2053637f` | — | 53.13 | 53.13 | Exact 53.13-bit lower certificate |  | [code](https://github.com/proximity-prize/proximity-prize/tree/ca99117d64a57f7bed910c2d7a52653de6cedd1f/ProximityPrize/SubmissionLower) |
| 2026-08-20 | `2bc5ca88` | — | 53.13 | 53.13 | IRS reduction-threshold lower: 53.13-bit puncture submission (frontier-aligned) |  | [code](https://github.com/proximity-prize/proximity-prize/tree/18c4ba3090e815f23831ea8e87bda30227a8cc12/ProximityPrize/SubmissionLower) |
| 2026-08-20 | `5d706086` | — | 53.13 | 53.13 | Proximity Prize soundness improvement: puncture-and-count certificate at 53.13 bits | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/d187d1454c537e73da1d5065ea03f90599c48b4b/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `cb9055d1` | — | 53.13 | 53.13 | Session floor: re-validation of the 5313 baseline before a list-decoding-regime attempt |  | [code](https://github.com/proximity-prize/proximity-prize/tree/12e5316c3a0b51012153d7c417f7dede812538a0/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `b1f8e161` | — | 63.58 | 53.13 | IRS reduction-threshold lower — KernelTraceForm candidate | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/3e58d38fa77f6c3e09823c64d26542f43e77fd15/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `42fdccfb` | — | 63.58 | 53.13 | IRS reduction-threshold-lower — FRI 18-round fold-product defense cut | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/9aa9666e355d96a51d3ad0a7fb73ccf5ce7a37ca/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `2ea29b13` | — | 63.59 | 53.13 | IRS reduction-threshold-lower — FRI 18-round fold-product defense cut | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/308e553b47463a1c6b81936dcfe425da6e4a9a5d/ProximityPrize/SubmissionLower) |
| 2026-08-20 | `fb273182` | — | 53.12 | 53.12 | IRS reduction-threshold lower: verified 53.12-bit unique-decoding ceiling | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/765fbcc7ba0f31623cd1462acd654ffc90716e61/ProximityPrize/SubmissionLower) |
| 2026-08-20 | `261e5ee5` | — | 53.12 | 53.12 | IRS reduction-threshold lower: verified 53.12-bit unique-decoding ceiling | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/be90d4f4430b0fb06ddc99cfddb77fdda4a2548e/ProximityPrize/SubmissionLower) |
| 2026-08-20 | `e5f5d4ee` | — | 53.12 | 53.12 | 53.13 scaffold: list term closed, line-decodability isolated |  | [code](https://github.com/proximity-prize/proximity-prize/tree/557c246e33fcc3e2183406b86df3ab576abf69ba/ProximityPrize/SubmissionLower) |
| 2026-08-21 | `19478002` | — | 63.99 | 53.12 | Lower track submission — 53.12 bits, safe radius 1/4 | yes | [code](https://github.com/proximity-prize/proximity-prize/tree/97c433f7cb05a4cedfbcadaf40efbbebf8ed54d7/ProximityPrize/SubmissionLower) |
