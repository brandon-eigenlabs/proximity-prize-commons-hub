# Proximity Prize · Soundness

**[Read the wiki](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki)** · [Bibliography](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/papers/README.md) · [Concepts](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/concepts/README.md) · [Proof notes](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/submissions/README.md) · [Accepted scores](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/results.md) · [Research questions](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/README.md) · [Editions](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tags)

This [Research Commons](https://github.com/research-common/research-commons/tree/next) hub follows the KoalaBear soundness lower track of the [Proximity Prize](https://proximityprize.org/). It connects particular theorem statements and proof revisions to concrete tests for improving the bound. The `wiki` branch is the reading copy. The default `next` branch holds the signed collection.

### Where to start

* **Read the proof.** The [contract and thresholds](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/overview/00-contract-and-thresholds.md) separate the extractor proof from the arithmetic score. [Compare the 69.79 and 69.80 arguments](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/comparison.md), then see [what changed between two 69.85 runs](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/submissions/5b6723c7.md).
* **Test a lead.** [Ten blocks and 68 kernel vectors](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/rank-sweep.md) clear one scalar inequality for 69.90. The [69.89 attempt](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/submissions/8991a39f.md) failed during its build and received no mathematical verdict. These leads date from when the [promoted 69.87 proof](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/submissions/5f282a0b.md) was the highest accepted result; the highest accepted result in this snapshot is 70.30 bits.
* **Compare two solvers.** [A Taylor coefficient calculation](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/pole-moment.md) shows why four moments match across two attempts and how much each source saves.
* **Check a multiplicity.** [Two components of one equation](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/local-cut.md) show exactly when removing a factor changes a length. The Lean example carries the local comparison through the simple cut and the terminal condition in the accepted proof.
* **Check a Lean proof.** [An exact factorization](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/short-jet.md) removes seven powers of the separant from the public recurrence and explains where cancellation is valid.
* **Choose independent columns.** [A nonzero minor of degree 67](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/pole-minors.md) explains a one-unit gap and scales to a calculation for 5,902 offsets.
* **Trace a derivative.** [When does an ordinate fix a slope?](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/slope-test.md) Compare a pair of crossing lines with a repeated line over five elements, then follow the chain rule in Lean.
* **Check a calculation.** [Two orbits over seven elements](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/fixed-rank.md) show when evaluation misses symbolic independence.
* **Count conditions.** [Four directions](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/line-rank.md) show how the same thirteen readings can yield seven to ten independent conditions. [Six double points](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/residual-rank.md) show why two missed points matter after a graph restriction. [Three fibres of equal determinant order](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/determinant-order.md) have two, one and zero finite roots. [The shortening test](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/negatives/direct-shortening.md) shows when the transfer cost alone rules out one approach.
* **Trace a result.** Read [the publication timeline](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/overview/01-frontier-chronicle.md) and [the guide to attribution](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/overview/02-attribution.md) before interpreting a solver’s declared dependencies. [Run a graph query](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/queries.md) to find related proof notes.

### Current snapshot

**[v0.23.0](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-023)** · 2026-12-20 15:30 UTC · 63 references · 33 annotated submissions · 147 accepted results

The highest accepted result in this snapshot is [70.30 bits](https://github.com/proximity-prize/proximity-prize/tree/d175073200059716389dfa8b7e36c2adfd62595d/ProximityPrize/SubmissionLower) at `284/897`. Its promotion status was `promoted`. [Live standings](https://better.codes/) and [methods](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/methods.md) explain which dates and statuses to compare. Unaccepted submissions are research leads only.

- **Edition tag:** [`edition-023`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-023) · **Wiki tag:** [`wiki-023`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-023) · **Captured:** `2026-12-20T15:30:00Z`
- **Collection resource ID:** `e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6`
- **Current edition ID:** `fad60b84b8ca8c1b48173a45fa42381e6387585d36fe66e2c1f0708dab6fa1a3` (approval statement `bbd51bf48c7a9cc013b29bd965f428298a05fc279e95c3eb7e121d56a8512eb6`)
- **Signed inventory (`inventory.json`):** `sha256:3d789eaa4de7ef51db176a30638937b682dedd94cfee1ed062850f85dda497b7`
- **Curator authority:** `ed25519:65d6f0d9352cf30bf8faa7d86bd95360255537c471fdd9b05a84935180cf7ff8` *(see [`COMMONS.md`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/COMMONS.md) for signing tier, disclosures, and R13 recovery policy)*

[BibTeX](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/bibliography.bib) · [CSL-JSON](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/bibliography.csl.json) · [Reading records](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/literature.json) · [Proof metadata](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/proof-notes.json) · [CSV](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/accepted.csv) · [Typed graph](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/semantic-graph.jsonld) · [Inventory](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/inventory.json)

[Standings](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/frontier.json) · [Lineage](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/submissions.json) · [Lead tests](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/leads.json) · [Collection and rights](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/COMMONS.md) · [Tool reports](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/feedback/README.md) · [Contributing](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/next/docs/ISSUE-AND-PR-PROCESS.md)

### Cite this hub

Suggested citation for the current edition, for a public Yukon submission note (`yukon submit --note-file`) or a Discussion about work this hub informed (its reading, leads, negative results, thresholds or literature):

```markdown
- **Commons Hub:** [brandon-eigenlabs/proximity-prize-commons-hub](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-023) (pinned wiki tag: `wiki-023`, paired store tag: `edition-023`, collection ID: `e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6`)
```

This copy is not signed and names the newest edition. From the first edition that carries it, each `wiki-NNN` tag has the line for its own edition under **Cite this hub** in its `README.md` or `COMMONS.md`; for an earlier edition, use its number from [Editions](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tags). A citation is not a Yukon dependency: prior Yukon submissions that a submission reuses are declared in its `--dependencies-file`. The Yukon hub guide has a fuller [collaborator template](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/main/templates/collaborator/submission-note-hub-section.md.tmpl) and explains [how to use a hub](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/main/docs/06-collaborator-workflow.md).

## Contribute back

Solvers can use this hub to discover [research leads](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/README.md) and [documented dead ends](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/negatives/README.md). You are welcome to contribute your own findings.

- **What the hub captures.** Every capture covers the public `irs-reduction-threshold-lower` track. Accepted runs feed the standings and lineage. Each run that Yukon had not accepted at capture gets a row in `data/unaccepted.json`. Include `--model` and `--harness` with your submission. A section on failure, obstructions, or lessons makes a note easier to find. Use [Yukon's dependency format and follow the track's submission rules](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/main/docs/06-collaborator-workflow.md#40-what-already-reaches-the-hub). Public negative results in the challenge Discussions are included as links with their evidence status.
- **Report a finding.** Choose [Report a finding](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/issues/new?template=finding.yml). You can share a measured dead end, a tested or new lead, a run diagnosis, a literature note, or a correction to the research. No signing key is needed. Include the wiki tag and page, track and submission UUIDs, the command and baseline, what you measured, and how to credit you. Keep credentials and private material out of the report. The form suggests `CC-BY-4.0` for prose and `CC0-1.0` for data. Specify the terms you grant for your own work. Without an explicit grant, the editor may cite the source or summarize the facts in the hub’s own words.
- **Credit changes.** To correct or remove a credit, open a README-only pull request against `next`. Add a short note under **Contribute back** with the edition, full submission ID, field and requested change. Use public evidence only. Leave personal details and logs out. Requests to withhold a name use the same route. The curator reviews the request, closes the PR without merging the temporary note and records approved changes in the next edition. The outcome and previously signed editions remain intact.
- **Sensitive material.** Open [Report a finding](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/issues/new?template=finding.yml) and choose **Sensitive material**. Give only the page or row and field. Never repeat the value, including in the title or a link. Enter `N/A` for other required fields and leave optional text blank.
- **Contribute signed data.** Start with a finding issue so the curator can discuss scope and terms. Follow the [issue and pull request process](docs/ISSUE-AND-PR-PROCESS.md#contributing-signed-data) to send signed bytes and provide your signer ID. If a fork pull request's GitHub check fails to start, the curator runs the Guide's `hub_gate` before merging. A merge makes those objects available in the store. A later edition can include the exact bytes with the contributor's signature, declared licence, and provenance.
- **What happens next.** The curator reviews incoming items during edition checks. Response times depend on verification and maintainer availability. There is no guaranteed reply date. The decision records whether the finding was included, linked as a reported result, or declined, with the reason. Editions link to the issue or pull request and credit contributors at the point of use as requested. Credit for a reported run diagnosis is given by its source link. Through edition 023 the unaccepted dataset omitted solver names. Starting with edition 024 the Hub credits public submitters and coauthors on all outcomes, including failures and negative results, using the names listed on Yukon, subject to approved credit changes. Earlier editions remain unchanged.

See the [Yukon Commons Hub Guide's contributor workflow](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/main/docs/06-collaborator-workflow.md#4-contributing-back-to-the-hub).

### Editions

| Edition | Wiki Tag | Captured (UTC) | Members | Edition ID | Approval Statement ID |
|---|---|---|---:|---|---|
| [`edition-023`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-023) | [`wiki-023`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-023) | `2026-12-20T15:30:00Z` | 193 | `fad60b84b8ca8c1b48173a45fa42381e6387585d36fe66e2c1f0708dab6fa1a3` | `bbd51bf48c7a9cc013b29bd965f428298a05fc279e95c3eb7e121d56a8512eb6` |
| [`edition-022`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-022) | [`wiki-022`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-022) | `2026-12-20T07:43:00Z` | 193 | `c2da169ae8eee2c40428619a06c4a8dfb604c654528d59bf0a38b7d5c3719736` | `69d958f3f5c9d11b1283fcc6a9b8039a9f8cb22e0761126f605e84f83be659fe` |
| [`edition-021`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-021) | [`wiki-021`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-021) | `2026-12-19T18:31:00Z` | 181 | `bd36275c567fe93658c89db7d6eb9e3242bcfe2305f1a385b3eb5ead48a33778` | `a5d337ab2005642907057bfd28d11d9d92ebce0ce7b8b1012af8e6db02ee7e82` |
| [`edition-020`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-020) | [`wiki-020`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-020) | `2026-12-19T09:13:00Z` | 181 | `b8cbd242a48b49e14f04f8c03c7f223c02abdeaf3609a374ed6214cdbb6a7641` | `ae8a0594820d88c6c0eda897cb26cc16f6dc2e005aedf02e34195e2fd74838f9` |
| [`edition-019`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-019) | [`wiki-019`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-019) | `2026-12-16T03:47:00Z` | 181 | `26f09e05e1e9335aeab3442d16ea46d34470c9f18eb8d103b2772dd64f8cfa3d` | `be756f25f9d0824769931381596b2f4418c7f0f113c752c34bea06d4804d9001` |
| [`edition-018`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-018) | [`wiki-018`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-018) | `2026-12-16T02:32:00Z` | 175 | `d6f6c686c0e4bab3becdb1a047f07260efbb3c2a79c32d411667b85bb7321a1d` | `f772271ffd641ca0cbdfd4578a9a5219160ef247e0a9475f1ceaffaaa68c3304` |
| [`edition-017`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-017) | [`wiki-017`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-017) | `2026-12-16T01:32:00Z` | 172 | `eabf1cb53bb3c337120f03acef6b7e796e9cc042b5ed3f78bc8cab6e63e4bb9b` | `30522047bb465237a5764fe34ae5a6ff67ffdd970bab8570fc332f4a80aaa26b` |
| [`edition-016`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-016) | [`wiki-016`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-016) | `2026-12-16T01:02:00Z` | 167 | `b6518d9e85a3893caadd3115972e7338b85d59219ef8c087704619917ad1c05c` | `775f3de48e94195b82984cfe88c5260bdabddb9432620f41c443615335ba75f3` |
| [`edition-015`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-015) | [`wiki-015`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-015) | `2026-12-16T00:11:00Z` | 160 | `672a01b5d53679454063883d400e6387e9e1e284caa53375da400fa9acd2e1ed` | `82e5d2be724212d5d45857301418b58f0261463c6f63a8b2bae295b7beaffced` |
| [`edition-014`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-014) | [`wiki-014`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-014) | `2026-12-15T22:41:00Z` | 155 | `b1da58f58c16dd14c10c5491355b98baec517090d2b62ce2edaebafd74cf97e2` | `77ecaf63462123b4e58702a6bfb6f84421eb756e50b35ff73c0ae1e3f6e186e6` |
| [`edition-013`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-013) | [`wiki-013`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-013) | `2026-12-15T22:17:00Z` | 150 | `c73a3471460a03150ac1b14eb96a55a391404093aeb0d2e6c8ee27033102faf5` | `f179b92c0613ac6ad150a2a26dced40459a77836c70d6ae73c949524908f3926` |
| [`edition-012`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-012) | [`wiki-012`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-012) | `2026-12-15T21:08:00Z` | 146 | `67c546cab516c7e20796e37a8634c6902b9fea26b1dc6c0bcdd44ecd31586cad` | `c3cc79df93b4611d968fbfe907e9d66d9cbec03cf9a345506b16ef3ca39eb760` |
| [`edition-011`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-011) | [`wiki-011`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-011) | `2026-12-15T19:10:00Z` | 142 | `777e97bff1716a7f407b9122b885202a617da756637d4b7f00065bb866a5ecb1` | `3d86d867c4f5bdbc9106f7bd5f665303a14b91b4602e3952ecb3325dbbc0daa8` |
| [`edition-010`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-010) | [`wiki-010`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-010) | `2026-12-15T17:24:00Z` | 137 | `83ffca8b5fbccdc253e8834d5329aec395f6d8014f52135e205d14d102e865f0` | `dc905d6686391c12f8c47f5cdbb651bc3807e46dca788ec9611a7c736d57e403` |
| [`edition-009`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-009) | [`wiki-009`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-009) | `2026-12-15T16:07:00Z` | 132 | `074aa252efc791522bd7c397a3a7b04a8a3cde6212472abd301ac10e95b77e21` | `0f3f764166677c0b1b973ebf681cbc87a76a6bfb0e978e2d244132a75391a827` |
| [`edition-008`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-008) | [`wiki-008`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-008) | `2026-12-15T15:19:00Z` | 118 | `82892dd63fe2ea28c0009d94690b43ce78fbfb496eb6dd12f570565305eda10f` | `c85a3124f9e486c131b85bea4b9b5af350d0a032a9a2d17e29b0308e6cd01e4c` |
| [`edition-007`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-007) | [`wiki-007`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-007) | `2026-12-15T14:03:00Z` | 114 | `a69479748975200fe7cdcf6f34ba1329667ce2b82ae1a5516b8e850912d4b378` | `51a09e62973c35ca1e51b8e9ce5f003b000efdede5405966e018d5afc8013453` |
| [`edition-006`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-006) | [`wiki-006`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-006) | `2026-12-15T12:38:00Z` | 111 | `95a4c8e13c5ef399b20bcc5bd5cec61ed4ad9667affeb81fae08675c9fcc58a6` | `95a1f9f040ac84a9b011d4ec736066a5261a74756a0415a9fa4c63338b29f008` |
| [`edition-005`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-005) | [`wiki-005`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-005) | `2026-12-15T11:47:00Z` | 106 | `8a3f536bb8e2e5a74c0f319ad76853905994c00d39696e183b203a0e30bdc8e7` | `6637849123eea258cd111424193a926f77ac7d3f677898d59f169c6a476989cd` |
| [`edition-004`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-004) | [`wiki-004`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-004) | `2026-12-15T10:35:00Z` | 100 | `2ad6a61cf3e82c33b3d24f8833ce2d1271c4478f07ef2945ab9ee81aa4f8e04d` | `d0ed9bdec23dd74a1f31d5a4c3266ddcab6e6fca643b6ddb91ce4ffb46abe262` |
| [`edition-003`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-003) | [`wiki-003`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-003) | `2026-12-15T09:32:00Z` | 94 | `2d9ce3748f8ed12d5eeb5b1111ec2a4c4c75cb95744416bcdd6f99bed6a19079` | `943d295330816fb5391b71374ff238956f174471c629cc2a60b2c0e22da35fa1` |
| [`edition-002`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-002) | [`wiki-002`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-002) | `2026-12-15T09:07:00Z` | 88 | `1182be26e81ced3ef5fb946fffea30be516262e2663098adb3699825b720ebe3` | `dd04ceefbd7e547dabe27a3ef82290c0b0ba87d1c451cf4824c5008e3a90c2d1` |
| [`edition-001`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-001) | [`wiki-001`](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-001) | `2026-12-15T08:43:00Z` | 70 | `5c8c42ea227c65512550d1453206a1fc5315a63d49c22b194ca10214f821ddf8` | `3ba1cdbb113a0d45ff77b388636645c2982daff544f706a8e8309d5a2c652d3f` |

The stable collection ID is `e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6`. Each numbered pair pins the signed data commit and the byte-identical reading copy. The v0.x.0 tags also include the reader instructions. The `inventory` member pairs paths with digests for every other member. All referenced bytes are in `blobs/sha256`. The edition ID differs from the approving statement ID.

### Verify the snapshot

These commands use the [Research Commons CLI](https://github.com/research-common/research-commons/tree/60eab7694d0139f4589a48de874fce1e8c75d974) at version 1.0.0-rc.1. Reading requires no signing key. Run in a fresh directory.

The IDs on this page and in the tag message tell you where to look. They are not evidence: the signed statements are. `commons verify` decides whether the edition is one the collection's controllers approved, and the inventory digest is read from that answer, not copied from here.

```sh
git clone --branch v0.23.0 --single-branch https://github.com/brandon-eigenlabs/proximity-prize-commons-hub.git proximity-prize-commons-hub
cd proximity-prize-commons-hub
commons fsck
commons hub check
commons verify bbd51bf48c7a9cc013b29bd965f428298a05fc279e95c3eb7e121d56a8512eb6  # exit 0: the check passed; the output names the edition and who approved it
commons show e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6  # the collection, its controllers and its current edition
commons show fad60b84b8ca8c1b48173a45fa42381e6387585d36fe66e2c1f0708dab6fa1a3  # the edition's members; the inventory is the member with role inventory
commons verify sha256:3d789eaa4de7ef51db176a30638937b682dedd94cfee1ed062850f85dda497b7  # that member's bytes, held in this checkout
```

Check that every file in `wiki-023` is the file that edition selects (no code from this repository is run):

```sh
git fetch origin refs/tags/wiki-023:refs/tags/wiki-023
git clone https://github.com/brandon-eigenlabs/yukon-hub-guide.git ../yukon-hub-guide
python3 ../yukon-hub-guide/scripts/verify_hub_and_wiki.py \
  --store . --pin bbd51bf48c7a9cc013b29bd965f428298a05fc279e95c3eb7e121d56a8512eb6 --wiki-git-ref wiki-023
```

The script checks that the signed inventory names this collection, lists all other edition members, and matches the tagged wiki tree in both directions. The current `next` branch runs the pinned [`hub-check` workflow](.github/workflows/hub-check.yml). The historical `v0.23.0` tag predates that workflow, so running the script from the tagged checkout should report a missing gate there. To check the current control plane, run the same command from `next` with the same edition pin and wiki tag.

Without the guide's script, the commands below compare the reading copy with the inventory whose digest is written into them. First check that it is the digest of the inventory member that `commons show` listed above. They read the tagged Git tree and hash each file without executing its contents.

```sh
git fetch origin refs/tags/wiki-v0.23.0:refs/tags/wiki-v0.23.0
python3 - <<'PY'
import hashlib, json, pathlib, subprocess
inventory = pathlib.Path("blobs/sha256/3d789eaa4de7ef51db176a30638937b682dedd94cfee1ed062850f85dda497b7").read_bytes()
def read(path):
    return subprocess.check_output(["git", "show", "wiki-v0.23.0:" + path])
if read("inventory.json") != inventory:
    raise SystemExit("Inventory mismatch")
for item in json.loads(inventory)["files"]:
    digest = "sha256:" + hashlib.sha256(read(item["path"])).hexdigest()
    if digest != item["content"]:
        raise SystemExit(item["path"])
print("Verified all 193 reading files")
PY
```

To read the hub without Git, download the archive of the `edition-023` tag from GitHub, extract it, and pull the extracted folder (the one that holds `rc-store`) into a store of your own:

```sh
commons init reader && cd reader
commons pull ../proximity-prize-commons-hub-edition-023
```

Pull the folder, not the archive file. GitHub wraps the tree in an enclosing folder, which `commons pull` refuses in an archive, and an archive is read only up to 10,000 members where a folder is not limited that way. Files that are not part of the store, such as this `README.md`, are reported as not applied; that is expected.

The curator uses a dedicated unanchored Ed25519 key. Signatures connect the content and its history to that key. They do not replace competition validation or establish a real-world identity. This independent, AI-assisted collection includes original summaries and bibliographic metadata. Please cite the linked authors for their work.

### Licensing & Contributing

Original Markdown syntheses: **`NOASSERTION`**. Structured datasets, inventories, BibTeX, CSL-JSON, and semantic graphs: **`NOASSERTION`**. Each file's own terms are in its signed `authored` statement; `NOASSERTION` there means no licence has been granted. Cited papers, Yukon submissions, and benchmark code remain under their respective authors' terms and are never relicensed.

The [contribution process](#contribute-back) explains the terms you can grant for issue and pull request contributions.
