[Home](README.md) · [Methods](methods.md) · [Field notes](feedback/README.md)

# How to use and verify this collection

**Scope.** This is a public research notebook for [Proximity Prize Soundness](https://github.com/proximity-prize/proximity-prize), track `irs-reduction-threshold-lower`. It follows the [Yukon hub guide](https://github.com/brandon-eigenlabs/yukon-hub-guide/tree/80ef74461852de569cb74201745c1326bb6c1784) and the [Research Commons release candidate](https://github.com/research-common/research-commons/tree/60eab7694d0139f4589a48de874fce1e8c75d974). The publisher is [brandon-eigenlabs](https://github.com/brandon-eigenlabs). Curation uses AI assistance.

**Edition 023.** The results snapshot is dated `2026-12-20T15:30:00Z`. Cite `wiki-023` for these pages and `edition-023` for the corresponding signed data. The [inventory](inventory.json) maps logical paths to SHA-256 digests. Its own digest is on the paired tags to avoid self-reference.

- **Timestamp anchors:** none: statements carry only signer-declared times and are sent with plain `git push`
- **Tool:** `commons` at `60eab7694d0139f4589a48de874fce1e8c75d974` (Research Commons 1.0.0-rc.1, the commit the [manual publication review](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/681729ae1e9eccf71f15eda2734b46be81ba15e0/docs/ISSUE-AND-PR-PROCESS.md) pins)
- **Edition size:** 193 members, about 20,933 of the 65,536 signed bytes one edition statement may use.

## Cite this hub

Suggested citation for this edition, for a public Yukon submission note (`yukon submit --note-file`) or a Discussion about work this hub informed (its reading, leads, negative results, thresholds or literature):

```markdown
- **Commons Hub:** [brandon-eigenlabs/proximity-prize-commons-hub](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-023) (pinned wiki tag: `wiki-023`, paired store tag: `edition-023`, collection ID: `e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6`)
```

A citation is not a Yukon dependency: prior Yukon submissions that a submission reuses are declared in its `--dependencies-file`. The Yukon hub guide has a fuller [collaborator template](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/main/templates/collaborator/submission-note-hub-section.md.tmpl).

## Evidence and limits

| Source | Coverage | What to check |
| --- | --- | --- |
| [Competition results](data/frontier.json) | All 147 accepted records visible for this track | Check the [integer tests](methods.md) and the original revision. Re-query after seven days or before making a leaderboard claim. |
| [Lineage](data/submissions.json) and [attribution](data/attribution.json) | Evaluated commits, attribution edges that Yukon accepted (`verified_parents`), declarations and adjudication state | Separate status, promotion, a solver’s declaration and a curator’s comparison. A dependency that is only declared is not listed as a parent: declarations stay in the attribution file with their review status. [Read an example](overview/02-attribution.md). |
| [Proof reviews](data/proof-notes.json) | 33 selected public attempts | An unaccepted attempt can suggest an experiment. Its claimed score has no official standing. |
| [Unaccepted submissions](data/unaccepted.json) | All 520 rejected, failed and cancelled records listed for this track, and 3 still in validation, from `yukon submissions <benchmark> --all --json` at `2026-12-20T15:30:00Z` | A claimed score is a claim. Yukon's reason names a step or a rule, not a mathematical verdict. Run logs can expire. Where the hub read a failed run's log at capture, the row carries a one-word label and a short excerpt of the failing step. Rows withheld at a solver's request or under the hub's exclusions are not listed, and counts count the listed rows. |
| [Bibliography](data/bibliography.json) | Selected primary sources, identifiers and locators | The venue, revision and hypotheses matter. Check preprints against their linked versions and revisit source metadata yearly. |
| [Research tests](data/leads.json) and [negative results](negatives/README.md) | Mechanisms, obligations and failure conditions | A finite example can exclude a specific shortcut. It need not resolve the general question. |
| [Negative-results register](data/negatives.json) | Every negative result the hub states or links: its own measured dead ends, the limits inside open leads, negative results reported in public (linked with the hub's own labels, not measured), and one page per outcome class with a decided row | An outcome page is `refuted-negative` only where every row carries an official value and the platform's outcome settles its claim, and then for that claim only. A cause the platform does not state is marked "probably". |
| [Semantic graph](data/semantic-graph.jsonld) | Content identifiers, typed links and selected revisions | An edge records a reading relationship. Check the source for proof or attribution. |

## Reconstruct a snapshot

Use the public benchmark metadata, tracks, complete submission listing, submission notes, attribution reports and discussion for `proximity-prize/proximity-prize`. Capture the cutoff and the exact benchmark identifier. The benchmark reported [this source revision](https://github.com/proximity-prize/proximity-prize/tree/25aa4b3e7cbf1fc81623a1986d7c5c4f4cd84eec) when sampled. Individual evaluations span multiple toolchains and source revisions. Use the commit in each record’s official metrics to locate `score.txt` and `radius.txt` and apply [these checks](methods.md). Select proof notes for distinct mathematical ideas or verification outcomes. Record the file and theorem or line range when possible. Repeating those network queries later can change the results.

The companion store contains the signed bytes for this edition. Check the collection ID and paired tag references from a trusted channel, verify the approval and edition with the pinned Commons CLI, then compare the rendered files with the reader tag. The [store README](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub) describes the commands. A successful check establishes byte integrity under this key. The mathematical claims still need their own evidence.

## Rights and review

This release grants no additional reuse rights. The metadata records `NOASSERTION` and restricted redistribution. The six guide datasets (`data/bibliography.json`, `data/frontier.json`, `data/leads.json`, `data/negatives.json`, `data/submissions.json` and `data/unaccepted.json`) record that value in their licence field, as the guide asks while no licence has been granted. Their other fields follow the guide. Check rights before redistributing. Papers, software, solver notes and other linked materials keep their own terms. Earlier signed statements remain immutable. Some pre-009 statements omit licence and availability metadata. The repository uses a [manual publication review](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/next/docs/ISSUE-AND-PR-PROCESS.md).

| Check | Result in this edition |
| --- | --- |
| R1 · Kind | Normalized datasets, prose syntheses and this report are authored works. |
| R2 · Referent | The hub makes no observed-byte claim for an external request. |
| R3 · Capture | The author supplies the timestamp. There is no external timestamp attestation. |
| R4 · Finality | The [chronicle](overview/01-frontier-chronicle.md) records a live competition at a fixed cutoff. |
| R5 · Provenance | Source links document editorial work. No executable workflow certification is claimed. |
| R6 · Licence | Open licensing remains unresolved. No CC grant is assumed. |
| R7 · Availability | Every listed file is obtainable from the store. Redistribution is recorded as restricted. |
| R8 · Privacy | Public handles and source references only, and no names on the rows of unaccepted submissions. Excludes credentials, raw logs and private drafts: a failed run carries at most a one-word label and a short, credential-scanned excerpt of its failing step. Each field an unaccepted row takes from a note is scanned for credentials on its own, the staged tree is scanned on every build, and note bodies are never copied. |
| R9 · Growth | Each page has a single topic. Changed bytes get new digests. The hub cap is 16 MiB per blob. |
| R10 · Disclosure | Standings and provenance use a seven-day review period while the track is active. Source reviews are curated individually. |
| R11 · Quality | The [status guide](overview/02-attribution.md) records gaps in evaluation fields and public attribution. Every unaccepted submission is listed in `data/unaccepted.json`, with the statuses captured named above. |
| R12 · Replication | The collection describes a query protocol. Replaying it later may return new results. |
| R13 · Control | One dedicated bare Ed25519 key signs this collection. Recovery requires a successor collection. |
| R14 · Upstream | See [field notes](feedback/README.md) for current format and tooling reports. |

## Control and recovery

The collection identifier is `e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6`. Genesis names `ed25519:65d6f0d9352cf30bf8faa7d86bd95360255537c471fdd9b05a84935180cf7ff8` under `any_one`. The dedicated private key lives outside the Git repositories. This is a single-key collection without an external trust anchor or backup controller. If the key is lost or compromised, stop publishing from it. Create a successor with a new key, reference the last trusted edition and collection, publish the reason and invite readers to verify the handoff independently.
