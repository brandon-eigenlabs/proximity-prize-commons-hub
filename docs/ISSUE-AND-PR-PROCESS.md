# Improving this collection

## Credit changes

To correct or remove a credit, open a README-only pull request against `next`. Add a short note under **Contribute back** with the edition, full submission ID, field and requested change. Use public evidence only. Leave personal details and logs out. Requests to withhold a name use the same route. The curator reviews the request, closes the PR without merging the temporary note and records approved changes in the next edition. The outcome and previously signed editions remain intact. No issue, signing key or signed data is needed for this route.

## Sensitive material

Open [Report a finding](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/issues/new?template=finding.yml) and choose **Sensitive material**. Give only the page or row and field. Never repeat the value, including in the title or a link. Enter `N/A` for other required fields and leave optional text blank.

## Corrections and new leads

Use the [Report a finding form](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/issues/new?template=finding.yml) to share a measured dead end, a tested lead, a run diagnosis, or a research correction. Give the wiki tag, page, and primary evidence. For a mathematical claim include the exact theorem and version, its hypotheses, and the step that uses it. For a competition result include the full public submission identifier, status, and evaluated revision. Leave out credentials, unpublished notes, private paths, and third-party full text. For a credit change or a sensitive item, use the instructions above instead.

The [contribution terms](../README.md#contribute-back) describe response times, the outcome of review, and the licence and credit you can choose. If a contribution has no copying grant, the curator may cite it or describe reported facts in the hub's own words. Run diagnoses are credited by the source link. Credit for a diagnosis is distinct from submission authorship. Through edition 023 the unaccepted dataset omitted solver names. Starting with edition 024, credit public submitters and coauthors on every outcome, including failed runs and negative results, subject to approved credit changes.

## Reviewing changes to the store

The control workflow is based on the [Yukon Commons Hub Guide](https://github.com/brandon-eigenlabs/yukon-hub-guide/tree/c88a4d77fef207ca41cd7be4f46cb66938240de7). Review changes against the `next` branch. Use separate pull requests and pushes for signed data and administrative changes. The check treats each push as one change.

| Change | What a reviewer checks |
| --- | --- |
| Signed data | Only new blobs and statements. Previous editions remain intact. Each new work has a type, media type, reuse terms, availability, attribution and source. |
| Repository administration | Changes to policy, documentation, templates and Git configuration require a separate review. Keep the explicit 16 MiB limit. |
| Reader branch | Render `wiki` from an approved edition and compare every path and digest with its inventory. Make changes in the source edition so the reading copy stays reproducible. |

Run the pinned [Research Commons 1.0.0-rc.1](https://github.com/research-common/research-commons/tree/9acf9885ec22147fa160745b83bc6400daf23ac4) binary from a clean review checkout. Define `hub_gate` from the [pinned Guide's control-plane checks](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/c88a4d77fef207ca41cd7be4f46cb66938240de7/docs/03-hub-standard.md#3-control-plane--hub-policyjson-defaults). It checks the labels and actor states that the workflow rejects. Before merging, confirm a successful check for the exact revision or run the trusted gate manually if GitHub did not start it. Inspect the actual PR head against the current base. A failing check must be resolved. The push check runs after a merge.

```sh
git fetch origin next &&
  commons fsck &&
  hub_gate origin/next
```

Check approval and edition IDs with `commons verify`. The `edition-NNN` and `wiki-NNN` tags identify the data commit, the inventory digest and the reader commit. The first eight editions retain their pre-guide inventories and disclosures.

## Contributing signed data

A dedicated bare contributor key does not need an identity grant. For an act made under an `rc/2` identity, check its authorization first. The [pinned actor check](https://github.com/research-common/research-commons/blob/9acf9885ec22147fa160745b83bc6400daf23ac4/internal/gate/gate.go#L977-L993) applies to statements naming an identity actor. The Hub rejects denied or unknown actors even with an empty strict label list.

1. Open a finding issue first. Discuss the proposed file, credit, and terms before creating a signed contribution.
2. Keep a dedicated operational signing key outside Git. Each signed `authored` statement needs a type, media type, explicit SPDX licence, and availability with `obtainable` set to `true` and `redistribution` set to `permitted`. Grant terms only for material you have rights to contribute. Cite third-party sources by identifier and revision.
3. Add only new objects under `blobs/sha256/` and `statements/`. Use the review checks above against the hub's `next` branch. Include the issue link, signer ID, `authored` statement ID, intended edition path, and credit preference in the pull request.
4. A merge places the signed objects in the store. An approved later edition can select the original bytes under your existing claim. It records the author and claim in the inventory and links the contribution in `COMMONS.md`. If the editor writes a synthesis, it uses a new statement for that work and cites the source.
5. To correct a published signed contribution, sign a superseding `authored` statement or a `retracts` statement and open a new pull request. A signed edition is immutable.
