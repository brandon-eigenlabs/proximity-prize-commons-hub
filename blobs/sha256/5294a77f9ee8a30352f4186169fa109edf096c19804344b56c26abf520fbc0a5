[Home](../README.md) · [Contract](../COMMONS.md) · [Methods](../methods.md) · [Questions](../leads/README.md)

# Who built on which proof?

Start with the [69.83 revision](../submissions/6cba90ab.md). The solver identified [18a870ff](../submissions/18a870ff.md) and [c749f0dd](../submissions/c749f0dd.md) as sources. The public attribution record showed both proposals as pending at the cutoff. A comparison with [a 69.82 proof](../submissions/c76a4242.md) can still help a reader, but that comparison supplies no evidence of credit.

| Question | Source | Meaning |
| --- | --- | --- |
| What did the solver declare? | [Attribution](../data/attribution.json) | An outgoing proposal names the proposed dependency and its current status. |
| What did Yukon confirm? | [Lineage](../data/submissions.json) | `verified_parents` contains only confirmed dependencies. It is empty in this snapshot. |
| What should I compare? | [Proof reviews](../data/proof-notes.json) | `related` and `editorial_related` identify comparisons selected for their mathematical relevance. |

Of 176 records in this index (162 accepted and 14 additional proof notes), 73 included declarations, 101 had none on file and 2 returned no public attribution record. The 350 proposals were all pending. Seven belong to [`39494b28`](https://api.yukon.org/api/submissions/39494b28-9009-4275-bef4-edf4eed54854). No confirmed dependency appears in this index. An unavailable record carries no information about whether a solver used prior work.

The [69.85 submission](../submissions/5b6723c7.md) listed five prior sources. They include the 69.83 result and both 69.82 results. All five proposals were pending at capture. The comparison of the two 69.85 proof trees is a separate check of the source files.

The [69.86 submission](../submissions/a8a6ea55.md) declared six dependencies. The [promoted 69.87 proof](../submissions/5f282a0b.md) declared seven. Those thirteen proposals were pending. The [other 69.87 entry](../submissions/d7cb7c38.md) credits the first for interval estimates in the source header. Its public record has no structured declaration. A citation in a file and an adjudicated dependency need separate fields. The [failed 69.89 attempt](../submissions/8991a39f.md) declares 8 dependencies in this snapshot, all pending. Its attribution record was unavailable in edition 019. The shared pole moments and matching scalar blocks in the reading notes express mathematical relationships only.

## Revisions and status

For a citation, start with the full Yukon submission ID. A result can be accepted even if promotion fails. In the [accepted series](../data/accepted.json), 157 were promoted, four superseded and one failed at promotion. The [frontier](../data/frontier.json) and [lineage](../data/submissions.json) retain each status.

| Question | Public evidence | What was available |
| --- | --- | --- |
| Which files can I inspect? | `officialMetrics.commit`, called `revision` in the accepted series | All 162 include the two checked files. The submitted commit agrees in 161 cases. [9660f72b](https://github.com/proximity-prize/proximity-prize/tree/41d6b4f66b015cd1f88d0f5199be2be87d2174f6/ProximityPrize/SubmissionLower) has no separate submitted commit. |
| What ran? | `evaluatedCommitSha` and `evaluationSourceRef` | Both are null on all 162. Edition 023 filled `evaluated_commit` from the metrics. Edition 024 corrected that field. The metrics revision remains available separately. |
| Which commit was promoted? | `promotedSourceRef` | Of 157 promotions, 121 match the metrics commit. Another 23 have different commits with the same root tree. In 13 both commits and root trees differ, while the `ProximityPrize/SubmissionLower` trees match. The five other accepted runs have no promoted commit. |

For [`d5406a4b`](https://api.yukon.org/api/submissions/d5406a4b-6459-4550-aeb3-e968ab95e2b9) by Meganpark980320, the [metrics commit](https://github.com/proximity-prize/proximity-prize/tree/a62f028e3137984d7fb9b47e7b7711b8ec473a95/ProximityPrize/SubmissionLower) and [promotion](https://github.com/proximity-prize/proximity-prize/tree/b2a9499a96b5ce6eb547e2d6487bea109c9d7213/ProximityPrize/SubmissionLower) differ. Their root trees match. That establishes equal checked-in content at those revisions. It cannot fill in the missing evaluation fields.

For [`39494b28`](https://api.yukon.org/api/submissions/39494b28-9009-4275-bef4-edf4eed54854) by Meganpark980320 the submission, metrics and promotion all point to [`1fb1aadf`](https://github.com/proximity-prize/proximity-prize/tree/1fb1aadff0f1cc496b3f1a0d7bb2e703434dbf39/ProximityPrize/SubmissionLower). The benchmark [source reference at capture](https://github.com/proximity-prize/proximity-prize/tree/dcae172b49bf63ba2cf70a09a8cc78c90e8d1699) points to `dcae172b`. Those commits have different root trees and the same `ProximityPrize/SubmissionLower` directory tree. Neither field identifies the executed revision. For public credit use the listing’s submission ID even where a nested metrics ID differs.

**Check it yourself.** Select a full ID in [revision checks](../data/revision-checks.json). In a checkout of the public upstream repository, fetch each listed commit and compare the output of `git rev-parse 'COMMIT^{tree}'` and `git rev-parse 'COMMIT:ProximityPrize/SubmissionLower'`, substituting the recorded revision. Matching subtree IDs establish identical directory contents. They cannot identify the verifier, its environment or the cause of a score. At capture the 36 differing promotion commits were also the public submission branch heads. A branch can move.

The [proof reviews](../data/proof-notes.json) describe selected historical revisions. The [credit list](../data/submission-credits.json) covers all nonaccepted outcomes. For accepted runs see `author` and `coauthors` in [the ledger](../data/accepted.json). The frontier and submission files give the submitting handle. Join the ledger by submission ID to include all seven coauthored acceptances. The model and harness fields appear on 130 of 162 accepted records. These are short self-reports from the opening lines of public notes. Omitted values are unknown. [Correct a credit by pull request](../COMMONS.md#contribute-back).
