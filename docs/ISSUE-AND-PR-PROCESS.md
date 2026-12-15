# Improving this collection

## Corrections and new leads

[Open an issue](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/issues/new) with a permanent link to the page, the edition number and a proposed correction. For a mathematical claim include the exact theorem and version, its hypotheses and the step that uses it. For a competition result include the public submission identifier, status and revision. Distinguish a comparison from a recorded dependency. Please leave out unpublished notes, other people's code and account details.

## Reviewing changes to the store

This collection follows the [Yukon Commons Hub Guide](https://github.com/brandon-eigenlabs/yukon-hub-guide/tree/d123f2bcba75c6ee6099fe33a21051561e56c98b). Review changes against the `next` branch. Keep data and administrative changes in separate pull requests.

| Change | What a reviewer checks |
| --- | --- |
| Signed data | Only new blobs and statements. Previous editions remain intact. Each new work has a type, media type, reuse terms, availability, attribution and source. |
| Repository administration | Changes to policy, documentation, templates and Git configuration require a separate review. Keep the explicit 16 MiB limit. |
| Reader branch | Render `wiki` from an approved edition and compare every path and digest with its inventory. Make changes in the source edition so the reading copy stays reproducible. |

Run the pinned [Research Commons 1.0.0-rc.1](https://github.com/research-common/research-commons/tree/60eab7694d0139f4589a48de874fce1e8c75d974) binary from a clean checkout. Use the trusted base revision for each review. These are manual checks.

```sh
set -eu
base=$(git rev-parse --verify 'origin/next^{commit}')
commons fsck
commons hub check --base "$base"
report=$(mktemp)
commons hub check --base "$base" --json >"$report"
jq -e '
  .counts.refused == 0 and .counts.could_not_check == 0 and
  all(.objects[]?; ((.labels // []) | all(. != "unreferenced" and . != "FORK" and . != "detached"))
     and .actor.state != "denied" and .actor.state != "unknown")
' "$report"
```

For original data use one dedicated signing key per independent log, kept outside Git. Check the approval and edition IDs with `commons verify`. The annotated `edition-NNN` tag records the approval commit, its inventory digest and the reader commit. The corresponding `wiki-NNN` tag carries the same information. The first eight editions retain their pre-guide inventories and disclosures. All their original version tags remain usable.

To propose a source you only need an issue. A signed addition does not itself determine which works appear in a collection.
