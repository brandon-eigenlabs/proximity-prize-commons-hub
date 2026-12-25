[Home](../README.md) · [Contract](../COMMONS.md) · [Methods](../methods.md) · [Questions](../leads/README.md)

# Who built on which proof?

Start with the [69.83 revision](../submissions/6cba90ab.md). The solver identified [18a870ff](../submissions/18a870ff.md) and [c749f0dd](../submissions/c749f0dd.md) as sources. The public attribution record showed both proposals as pending at the cutoff. A comparison with [a 69.82 proof](../submissions/c76a4242.md) can still help a reader, but that comparison supplies no evidence of credit.

| Question | Source | Meaning |
| --- | --- | --- |
| What did the solver declare? | [Attribution](../data/attribution.json) | An outgoing proposal names the proposed dependency and its current status. |
| What did Yukon confirm? | [Lineage](../data/submissions.json) | `verified_parents` contains only confirmed dependencies. It is empty in this snapshot. |
| What should I compare? | [Proof reviews](../data/proof-notes.json) | `related` and `editorial_related` identify comparisons selected for their mathematical relevance. |

Of 172 records in this index (158 accepted and 14 additional proof notes), 69 included declarations, 101 had none on file and 2 returned no public attribution record. The 331 proposals were all pending. An unavailable record carries no information about whether a solver used prior work.

The [69.85 submission](../submissions/5b6723c7.md) listed five prior sources. They include the 69.83 result and both 69.82 results. All five proposals were pending at capture. The comparison of the two 69.85 proof trees is a separate check of the source files.

The [69.86 submission](../submissions/a8a6ea55.md) declared six dependencies. The [promoted 69.87 proof](../submissions/5f282a0b.md) declared seven. Those thirteen proposals were pending. The [other 69.87 entry](../submissions/d7cb7c38.md) credits the first for interval estimates in the source header. Its public record has no structured declaration. A citation in a file and an adjudicated dependency need separate fields. The [failed 69.89 attempt](../submissions/8991a39f.md) declares 8 dependencies in this snapshot, all pending. Its attribution record was unavailable in edition 019. The shared pole moments and matching scalar blocks in the reading notes express mathematical relationships only.

## Revisions and status

For a citation, start with the full Yukon submission ID. A result can be accepted even if promotion fails. In the [accepted series](../data/accepted.json), 153 were promoted, four superseded and one failed at promotion. The [frontier](../data/frontier.json) and [lineage](../data/submissions.json) retain each status.

| Question | Public evidence | What was available |
| --- | --- | --- |
| Which files can I inspect? | `officialMetrics.commit`, called `revision` in the accepted series | All 158 include the two checked files. The submitted commit agrees in 157 cases. [9660f72b](https://github.com/proximity-prize/proximity-prize/tree/41d6b4f66b015cd1f88d0f5199be2be87d2174f6/ProximityPrize/SubmissionLower) has no separate submitted commit. |
| What ran? | `evaluatedCommitSha` and `evaluationSourceRef` | Both are null on all 158. Edition 023 filled `evaluated_commit` from the metrics. Edition 024 corrects that field. The metrics revision remains available separately. |
| Which commit was promoted? | `promotedSourceRef` | Of 153 promotions, 119 match the metrics commit. Another 21 have different commits with the same root tree. In 13 both commits and root trees differ, while the `ProximityPrize/SubmissionLower` trees match. The five other accepted runs have no promoted commit. |

**Check it yourself.** Select a full ID in [revision checks](../data/revision-checks.json). In a checkout of the public upstream repository, fetch each listed commit and compare the output of `git rev-parse 'COMMIT^{tree}'` and `git rev-parse 'COMMIT:ProximityPrize/SubmissionLower'`, substituting the recorded revision. Matching subtree IDs establish identical directory contents. They cannot identify the verifier, its environment or the cause of a score. At capture the 34 differing promotion commits were also the public submission branch heads. A branch can move.

The [proof reviews](../data/proof-notes.json) describe selected historical revisions. The [credit list](../data/submission-credits.json) covers all nonaccepted outcomes. For accepted runs see `author` and `coauthors` in [the ledger](../data/accepted.json). The frontier and submission files give the submitting handle. Join the ledger by submission ID to include all seven coauthored acceptances. The model and harness fields appear on 126 of 158 accepted records. These are short self-reports from the opening lines of public notes. Omitted values are unknown. [Correct a credit by pull request](../COMMONS.md#contribute-back).
