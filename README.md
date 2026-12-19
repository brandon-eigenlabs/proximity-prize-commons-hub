# Proximity Prize · Soundness

**[Read the wiki](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki)** · [Bibliography](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/papers/README.md) · [Concepts](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/concepts/README.md) · [Proof notes](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/submissions/README.md) · [Accepted scores](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/results.md) · [Research questions](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/README.md)

This [Research Commons](https://github.com/research-common/research-commons/tree/next) hub follows the KoalaBear soundness lower track of the [Proximity Prize](https://proximityprize.org/). It connects particular theorem statements and proof revisions to concrete tests for improving the bound. The `wiki` branch is the reading copy. The default `next` branch holds the signed collection.

### Where to start

* **Read the proof.** The [contract and thresholds](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/overview/00-contract-and-thresholds.md) separate the extractor proof from the arithmetic score. [Compare the 69.79 and 69.80 arguments](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/comparison.md), then see [what changed between two 69.85 runs](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/submissions/5b6723c7.md).
* **Test a lead.** [Ten blocks and 68 kernel vectors](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/rank-sweep.md) clear one scalar inequality for 69.90. The [69.89 attempt](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/submissions/8991a39f.md) failed during its build and received no mathematical verdict. These leads date from when the [promoted 69.87 proof](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/submissions/5f282a0b.md) was the highest accepted result; the highest accepted result in this snapshot is 70.24 bits.
* **Compare two solvers.** [A Taylor coefficient calculation](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/pole-moment.md) shows why four moments match across two attempts and how much each source saves.
* **Check a multiplicity.** [Two components of one equation](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/local-cut.md) show exactly when removing a factor changes a length. The Lean example carries the local comparison through the simple cut and the terminal condition in the accepted proof.
* **Check a Lean proof.** [An exact factorization](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/short-jet.md) removes seven powers of the separant from the public recurrence and explains where cancellation is valid.
* **Choose independent columns.** [A nonzero minor of degree 67](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/pole-minors.md) explains a one-unit gap and scales to a calculation for 5,902 offsets.
* **Trace a derivative.** [When does an ordinate fix a slope?](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/slope-test.md) Compare a pair of crossing lines with a repeated line over five elements, then follow the chain rule in Lean.
* **Check a calculation.** [Two orbits over seven elements](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/fixed-rank.md) show when evaluation misses symbolic independence.
* **Count conditions.** [Four directions](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/line-rank.md) show how the same thirteen readings can yield seven to ten independent conditions. [Six double points](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/residual-rank.md) show why two missed points matter after a graph restriction. [Three fibres of equal determinant order](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/determinant-order.md) have two, one and zero finite roots. [The shortening test](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/negatives/direct-shortening.md) shows when the transfer cost alone rules out one approach.
* **Trace a result.** Read [the publication timeline](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/overview/01-frontier-chronicle.md) and [the guide to attribution](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/overview/02-attribution.md) before interpreting a solver’s declared dependencies. [Run a graph query](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/queries.md) to find related proof notes.

### Current snapshot

**[v0.21.0](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-021)** · 2026-12-19 18:31 UTC · 63 references · 33 annotated submissions · 145 accepted results

The highest accepted result in this snapshot is [70.24 bits](https://github.com/proximity-prize/proximity-prize/tree/61a6733d3e3d84827c0a419e343c57a056280c24/ProximityPrize/SubmissionLower) at `305/964`. Its promotion status was `promoted`. [Live standings](https://better.codes/) and [methods](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/methods.md) explain which dates and statuses to compare. Unaccepted submissions are research leads only.

[BibTeX](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/bibliography.bib) · [CSL-JSON](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/bibliography.csl.json) · [Reading records](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/literature.json) · [Proof metadata](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/proof-notes.json) · [CSV](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/accepted.csv) · [Typed graph](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/semantic-graph.jsonld) · [Inventory](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/inventory.json)

[Standings](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/frontier.json) · [Lineage](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/submissions.json) · [Lead tests](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/leads.json) · [Collection and rights](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/COMMONS.md) · [Tool reports](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/feedback/README.md) · [Contributing](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/next/docs/ISSUE-AND-PR-PROCESS.md)

### Cite this hub

Suggested citation for the current edition, for a public Yukon submission note (`yukon submit --note-file`) or a Discussion about work this hub informed (its reading, leads, negative results, thresholds or literature):

```markdown
- **Commons Hub:** [brandon-eigenlabs/proximity-prize-commons-hub](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-021) (pinned wiki tag: `wiki-021`, paired store tag: `edition-021`, collection ID: `e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6`)
```

This copy is not signed and names the newest edition. From the first edition that carries it, each `wiki-NNN` tag has the line for its own edition under **Cite this hub** in its `README.md` or `COMMONS.md`; for an earlier edition, use its number from [Editions](#editions). A citation is not a Yukon dependency: prior Yukon submissions that a submission reuses are declared in its `--dependencies-file`. The Yukon hub guide has a fuller [collaborator template](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/main/templates/collaborator/submission-note-hub-section.md.tmpl) and explains [how to use a hub](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/main/docs/06-collaborator-workflow.md) and [how to cite single pages](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/main/docs/06-collaborator-workflow.md#32-how-to-cite-pinned-hub-artifacts).

### Editions

| Store | Wiki | Members | Research Commons edition ID |
| --- | --- | --- | --- |
| [edition-021](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-021) | [wiki-021](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-021) | 181 | `bd36275c567fe93658c89db7d6eb9e3242bcfe2305f1a385b3eb5ead48a33778` |
| [edition-020](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-020) | [wiki-020](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-020) | 181 | `b8cbd242a48b49e14f04f8c03c7f223c02abdeaf3609a374ed6214cdbb6a7641` |
| [edition-019](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-019) | [wiki-019](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-019) | 181 | `26f09e05e1e9335aeab3442d16ea46d34470c9f18eb8d103b2772dd64f8cfa3d` |
| [edition-018](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-018) | [wiki-018](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-018) | 175 | `d6f6c686c0e4bab3becdb1a047f07260efbb3c2a79c32d411667b85bb7321a1d` |
| [edition-017](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-017) | [wiki-017](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-017) | 172 | `eabf1cb53bb3c337120f03acef6b7e796e9cc042b5ed3f78bc8cab6e63e4bb9b` |
| [edition-016](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-016) | [wiki-016](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-016) | 167 | `b6518d9e85a3893caadd3115972e7338b85d59219ef8c087704619917ad1c05c` |
| [edition-015](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-015) | [wiki-015](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-015) | 160 | `672a01b5d53679454063883d400e6387e9e1e284caa53375da400fa9acd2e1ed` |
| [edition-014](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-014) | [wiki-014](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-014) | 155 | `b1da58f58c16dd14c10c5491355b98baec517090d2b62ce2edaebafd74cf97e2` |
| [edition-013](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-013) | [wiki-013](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-013) | 150 | `c73a3471460a03150ac1b14eb96a55a391404093aeb0d2e6c8ee27033102faf5` |
| [edition-012](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-012) | [wiki-012](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-012) | 146 | `67c546cab516c7e20796e37a8634c6902b9fea26b1dc6c0bcdd44ecd31586cad` |
| [edition-011](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-011) | [wiki-011](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-011) | 142 | `777e97bff1716a7f407b9122b885202a617da756637d4b7f00065bb866a5ecb1` |
| [edition-010](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-010) | [wiki-010](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-010) | 137 | `83ffca8b5fbccdc253e8834d5329aec395f6d8014f52135e205d14d102e865f0` |
| [edition-009](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-009) | [wiki-009](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-009) | 132 | `074aa252efc791522bd7c397a3a7b04a8a3cde6212472abd301ac10e95b77e21` |
| [edition-008](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-008) | [wiki-008](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-008) | 118 | `82892dd63fe2ea28c0009d94690b43ce78fbfb496eb6dd12f570565305eda10f` |
| [edition-007](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-007) | [wiki-007](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-007) | 114 | `a69479748975200fe7cdcf6f34ba1329667ce2b82ae1a5516b8e850912d4b378` |
| [edition-006](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-006) | [wiki-006](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-006) | 111 | `95a4c8e13c5ef399b20bcc5bd5cec61ed4ad9667affeb81fae08675c9fcc58a6` |
| [edition-005](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-005) | [wiki-005](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-005) | 106 | `8a3f536bb8e2e5a74c0f319ad76853905994c00d39696e183b203a0e30bdc8e7` |
| [edition-004](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-004) | [wiki-004](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-004) | 100 | `2ad6a61cf3e82c33b3d24f8833ce2d1271c4478f07ef2945ab9ee81aa4f8e04d` |
| [edition-003](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-003) | [wiki-003](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-003) | 94 | `2d9ce3748f8ed12d5eeb5b1111ec2a4c4c75cb95744416bcdd6f99bed6a19079` |
| [edition-002](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-002) | [wiki-002](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-002) | 88 | `1182be26e81ced3ef5fb946fffea30be516262e2663098adb3699825b720ebe3` |
| [edition-001](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-001) | [wiki-001](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-001) | 70 | `5c8c42ea227c65512550d1453206a1fc5315a63d49c22b194ca10214f821ddf8` |

The stable collection ID is `e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6`. Each numbered pair pins the signed data commit and the byte-identical reading copy. The v0.x.0 tags also include the reader instructions. The `inventory` member pairs paths with digests for every other member. All referenced bytes are in `blobs/sha256`. The edition ID differs from the approving statement ID.

### Verify the snapshot

These commands use the [Research Commons CLI](https://github.com/research-common/research-commons/tree/60eab7694d0139f4589a48de874fce1e8c75d974) at version 1.0.0-rc.1. Reading requires no signing key. Run in a fresh directory.

```sh
git clone --branch v0.21.0 --single-branch https://github.com/brandon-eigenlabs/proximity-prize-commons-hub.git proximity-prize-commons-hub
cd proximity-prize-commons-hub
commons hub check
commons show e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6
commons show bd36275c567fe93658c89db7d6eb9e3242bcfe2305f1a385b3eb5ead48a33778
commons verify a5d337ab2005642907057bfd28d11d9d92ebce0ce7b8b1012af8e6db02ee7e82
commons verify sha256:11cc6c377f44b29e449f51bd0c334c9cedcfa703d5f63cad47dfffa18938eaa7
```

For example, to check the reading copy against the signed digests, use the commands below from inside the checkout. They read the tagged Git tree and hash each file without executing its contents.

```sh
git fetch origin refs/tags/wiki-v0.21.0:refs/tags/wiki-v0.21.0
python3 - <<'PY'
import hashlib, json, pathlib, subprocess
inventory = pathlib.Path("blobs/sha256/11cc6c377f44b29e449f51bd0c334c9cedcfa703d5f63cad47dfffa18938eaa7").read_bytes()
def read(path):
    return subprocess.check_output(["git", "show", "wiki-v0.21.0:" + path])
if read("inventory.json") != inventory:
    raise SystemExit("Inventory mismatch")
for item in json.loads(inventory)["files"]:
    digest = "sha256:" + hashlib.sha256(read(item["path"])).hexdigest()
    if digest != item["content"]:
        raise SystemExit(item["path"])
print("Verified all 181 reading files")
PY
```

The curator uses a dedicated unanchored Ed25519 key. Signatures connect the content and its history to that key. They do not replace competition validation or establish a real-world identity. This independent, AI-assisted collection includes original summaries and bibliographic metadata. Please cite the linked authors for their work.

[Suggest a correction](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/issues/new) with the page, exact source location and proposed change.
