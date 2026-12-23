# Improving this collection

## Corrections and new leads

Use the [Report a finding form](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/issues/new?template=finding.yml) to share a measured dead end, a tested lead, a run diagnosis, or a correction. Give the wiki tag, page, and primary evidence. For a mathematical claim include the exact theorem and version, its hypotheses, and the step that uses it. For a competition result include the full public submission identifier, status, and evaluated revision. Leave out credentials, unpublished notes, private paths, and third-party full text. If you find sensitive material already in a page, identify the page and field without quoting it.

The [contribution terms](../README.md#contribute-back) describe response times, the outcome of review, and the licence and credit you can choose. If a contribution has no copying grant, the curator may cite it or describe reported facts in the hub's own words. Run diagnoses are credited by the source link. Unaccepted dataset rows name no solver.

## Reviewing changes to the store

This collection follows the [Yukon Commons Hub Guide](https://github.com/brandon-eigenlabs/yukon-hub-guide/tree/c88a4d77fef207ca41cd7be4f46cb66938240de7). Review changes against the `next` branch. Use separate pull requests and pushes for signed data and administrative changes. The check treats each push as one change.

| Change | What a reviewer checks |
| --- | --- |
| Signed data | Only new blobs and statements. Previous editions remain intact. Each new work has a type, media type, reuse terms, availability, attribution and source. |
| Repository administration | Changes to policy, documentation, templates and Git configuration require a separate review. Keep the explicit 16 MiB limit. |
| Reader branch | Render `wiki` from an approved edition and compare every path and digest with its inventory. Make changes in the source edition so the reading copy stays reproducible. |

Run the pinned [Research Commons 1.0.0-rc.1](https://github.com/research-common/research-commons/tree/9acf9885ec22147fa160745b83bc6400daf23ac4) binary from a clean review checkout. Define `hub_gate` from the [pinned Guide's control-plane checks](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/c88a4d77fef207ca41cd7be4f46cb66938240de7/docs/03-hub-standard.md#3-control-plane--hub-policyjson-defaults). It checks the labels and actor states that the workflow rejects. When GitHub reports a startup failure for a fork pull request, the curator runs these checks by hand on its head before any merge. The push check runs after a merge.

```sh
git fetch origin next &&
  commons fsck &&
  hub_gate origin/next
```

Check approval and edition IDs with `commons verify`. The `edition-NNN` and `wiki-NNN` tags identify the data commit, the inventory digest and the reader commit. The first eight editions retain their pre-guide inventories and disclosures.

## Contributing signed data

1. Open a finding issue first. Discuss the proposed file, credit, and terms before creating a signed contribution.
2. Keep a dedicated operational signing key outside Git. Each signed `authored` statement needs a type, media type, explicit SPDX licence, and availability with `obtainable` set to `true` and `redistribution` set to `permitted`. Grant terms only for material you have rights to contribute. Cite third-party sources by identifier and revision.
3. Add only new objects under `blobs/sha256/` and `statements/`. Use the review checks above against the hub's `next` branch. Include the issue link, signer ID, `authored` statement ID, intended edition path, and credit preference in the pull request.
4. A merge places the signed objects in the store. An approved later edition can select the original bytes under your existing claim. It records the author and claim in the inventory and links the contribution in `COMMONS.md`. If the editor writes a synthesis, it uses a new statement for that work and cites the source.
5. To correct a published signed contribution, sign a superseding `authored` statement or a `retracts` statement and open a new pull request. A signed edition is immutable.
