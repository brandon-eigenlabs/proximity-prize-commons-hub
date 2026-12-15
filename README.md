# Proximity Prize · Soundness

**[Read the wiki](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki)** · [Bibliography](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/papers/README.md) · [Concepts](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/concepts/README.md) · [Proof notes](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/submissions/README.md) · [Accepted scores](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/results.md) · [Research questions](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/README.md)

This [Research Commons](https://github.com/research-common/research-commons/tree/next) hub follows the KoalaBear soundness lower track of the [Proximity Prize](https://proximityprize.org/). It connects particular theorem statements and proof revisions to concrete tests for improving the bound. The `wiki` branch is the reading copy. The default `next` branch holds the signed collection.

### Start with a calculation

The [69.79 proof](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/worked.md) needs 179,643 agreements. At 69.80, even the best possible rounding requires at most 179,633. The [centibit table](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/targets.md) derives those integer thresholds. The [shortening example](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/leads/shortening.md) tests how far one proposed route gets.

### Current snapshot

**[v0.1.0](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-v0.1.0)** · 2026-12-15 08:43 UTC · 25 references · 7 annotated submissions · 123 accepted results

The highest promoted result in this snapshot is [69.79 bits](https://github.com/proximity-prize/proximity-prize/tree/3a002a1df96490e5f5429b11f9f104dddb0e3a29/ProximityPrize/SubmissionLower) at `1843/5856`. [Live standings](https://better.codes/) and [methods](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/methods.md) explain which dates and statuses to compare. Unaccepted submissions are research leads only.

[BibTeX](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/bibliography.bib) · [CSL-JSON](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/bibliography.csl.json) · [Reading records](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/literature.json) · [Proof metadata](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/submissions.json) · [CSV](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/accepted.csv) · [JSON-LD](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/data/graph.jsonld) · [Inventory](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki/inventory.json)

### Editions

| Store | Wiki | Members | Research Commons edition ID |
| --- | --- | --- | --- |
| [v0.1.0](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/v0.1.0) | [Read](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-v0.1.0) | 70 | `5c8c42ea227c65512550d1453206a1fc5315a63d49c22b194ca10214f821ddf8` |

The stable collection ID is `e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6`. Each edition selects a complete reading snapshot. The `inventory` member pairs paths with digests for every other member. All referenced bytes are in `blobs/sha256`. The edition ID differs from the approving statement ID.

### Verify the snapshot

These commands use the [Research Commons CLI](https://github.com/research-common/research-commons/tree/60eab7694d0139f4589a48de874fce1e8c75d974) at version 1.0.0-rc.1. Reading requires no signing key. Run in a fresh directory.

```sh
git clone --branch v0.1.0 --single-branch https://github.com/brandon-eigenlabs/proximity-prize-commons-hub.git proximity-prize-commons-hub
cd proximity-prize-commons-hub
commons hub check
commons show e2b9b15f99f0b0632e452428424e56aa46fa15d426fe685934bba79bb6d0a8c6
commons show 5c8c42ea227c65512550d1453206a1fc5315a63d49c22b194ca10214f821ddf8
commons verify 3ba1cdbb113a0d45ff77b388636645c2982daff544f706a8e8309d5a2c652d3f
commons verify sha256:9bff88883972d9cdb6f212705eeda61501ed9b82c309c1836b92e1402ef42da1
```

For example, to check the reading copy against the signed digests, use the commands below from inside the checkout. They read the tagged Git tree and hash each file without executing its contents.

```sh
git fetch origin refs/tags/wiki-v0.1.0:refs/tags/wiki-v0.1.0
python3 - <<'PY'
import hashlib, json, pathlib, subprocess
inventory = pathlib.Path("blobs/sha256/9bff88883972d9cdb6f212705eeda61501ed9b82c309c1836b92e1402ef42da1").read_bytes()
def read(path):
    return subprocess.check_output(["git", "show", "wiki-v0.1.0:" + path])
if read("inventory.json") != inventory:
    raise SystemExit("Inventory mismatch")
for item in json.loads(inventory)["files"]:
    digest = "sha256:" + hashlib.sha256(read(item["path"])).hexdigest()
    if digest != item["content"]:
        raise SystemExit(item["path"])
print("Verified all 70 reading files")
PY
```

The curator uses a dedicated unanchored Ed25519 key. Signatures connect the content and its history to that key. They do not replace competition validation or establish a real-world identity. This independent, AI-assisted collection includes original summaries and bibliographic metadata. Please cite the linked authors for their work.

[Suggest a correction](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/issues/new) with the page, exact source location and proposed change.
