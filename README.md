# Proximity Prize · Soundness

A reading guide to the **KoalaBear lower track**. Follow a proof from the protocol statement to a specific Lean line, compare the published radii or find a research question with a concrete first test.

**Edition 028** · 26 December 2026 at 08:53:33 UTC · 57 research works · 6 primary references · 30 concepts · 33 proof notes · 164 accepted records

**71.08 bits** was the highest accepted lower-track score at capture. Yukon published **Meganpark980320**’s [`219e4b6b`](https://api.yukon.org/api/submissions/219e4b6b-8293-43f3-9dd7-c31552154dde) at 07:00:52.372 UTC on 26 December. Promotion finished at 07:01:09.298 UTC. [Inspect the recorded source](https://github.com/proximity-prize/proximity-prize/tree/38556b954a33abef53066e113cab41f8795d18b4/ProximityPrize/SubmissionLower) · [Check the live board](https://better.codes/)

### Two claims of 71.08, one official score

Two submissions arrived after [edition 027](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/blob/wiki-027/results.md). Both claimed 71.08 while the published high was 71.07. **RKursatV**’s [`74e68971`](https://api.yukon.org/api/submissions/74e68971-10d3-4fde-b5cc-58871060b778) was rejected under the improvement rule. Its workflow ended cancelled. There was no official score for this entry. [Compare the clocks](overview/01-frontier-chronicle.md) before calling a tie.

**When to recheck.** Look at the latest accepted scores before committing resources and again before submission. Of the 34 rejections that requested a run cancellation, 32 claims exceeded the published high when filed. In those same 32 cases the high rose by the row’s last update. [Inspect the claim history](negatives/outcome-claim-gate.md). These records cannot tell us what an earlier submission would have achieved.

**Which revision should I cite?** Cite [`219e4b6b`](https://api.yukon.org/api/submissions/219e4b6b-8293-43f3-9dd7-c31552154dde) and the [metrics revision `38556b95`](https://github.com/proximity-prize/proximity-prize/tree/38556b954a33abef53066e113cab41f8795d18b4/ProximityPrize/SubmissionLower). The [promotion](https://github.com/proximity-prize/proximity-prize/tree/96913b26d25c78988701cb2d6408e6b90ab44aef) matches the captured benchmark. Its root tree differs from the metrics tree but the submitted directories match. Yukon leaves the evaluated revision blank.

Of 693 submissions, **164 were accepted**. All 529 others had final outcomes. [Other outcomes](negatives/README.md) · [Public credits](data/submission-credits.json)

[Proof contract](overview/00-contract-and-thresholds.md) · [Publication timeline](overview/01-frontier-chronicle.md) · [Credits and dependencies](overview/02-attribution.md) · [Collection and rights](COMMONS.md)

## Start here

| If you want to… | Follow this path |
| --- | --- |
| Understand the claim | [What the certificate proves](concepts/contract.md) → [the fixed instance](concepts/profile.md) → [one budget for two errors](concepts/budget.md) |
| Read an accepted proof | [69.79 worked example](worked.md) → [height intervals](concepts/heights.md) → [proof notes](submissions/README.md) |
| Find a useful theorem | [Annotated bibliography](papers/README.md) → [interleaving](concepts/interleaving.md) → [scope checks](concepts/scope.md) |
| Try a small calculation | [Double zeros on a 3 × 3 grid](leads/fibre-count.md) → [footprints](concepts/footprint.md) → [local rank](concepts/interpolation.md) |
| Explore a better bound | [Centibit thresholds](targets.md) → [joint degrees](leads/degree-support.md) → [why direct shortening is expensive](leads/shortening.md) |
| Check an accepted result | [Inspect the source](data/revision-checks.json) → [check the published arithmetic](methods.md) → [read the historical thresholds](targets.md) |
| Avoid a known dead end | [Negative results](negatives/README.md) → [why unrestricted shortening costs too much](negatives/direct-shortening.md) |
| Reuse a failed approach | [Check why a run failed first](negatives/outcome-verifier-verdict.md) → [every unaccepted submission](data/unaccepted.json) |
| Inspect the evidence | [Accepted results](results.md) · [arithmetic and sources](methods.md) · [all concepts](concepts/README.md) · [research questions](leads/README.md) |

## From the archive · 69.82 and the 69.89 attempt

This section describes the earlier 69.87 frontier. Its examples remain here to explain what researchers tried. Check the [timeline](overview/01-frontier-chronicle.md) before using any score as a baseline.

| Result | Radius | Required agreements | What to read |
| --- | --- | ---: | --- |
| 69.82 accepted | 295/937 | 179,613 | [RKursatV’s ordered tests](submissions/c76a4242.md) and [Mahmoud514’s quadratic checks](submissions/582e3790.md) |
| 69.83 accepted | 108/343 | 179,604 | [gunjoh001’s two degree tests](submissions/6cba90ab.md) |
| 69.84 rejected | 319/1013 | 179,594 | [A saving in four Taylor counts](submissions/01382a78.md) |
| 69.85 failed | 314/997 | 179,584 | [The first attempt](submissions/ea8ee432.md) |
| 69.85 accepted | 314/997 | 179,584 | [A second attempt with the same proof](submissions/5b6723c7.md) |
| 69.86 accepted | 246/781 | 179,574 | [Why the misses count](submissions/a8a6ea55.md) |
| 69.87 promoted | 751/2384 | 179,565 | [Seven blocks and their rank certificates](submissions/5f282a0b.md) |
| 69.87 rejected | 751/2384 | 179,565 | [A separate charge for the amplitude](submissions/d7cb7c38.md) |
| 69.89 failed build | 190/603 | 179,545 | [Two independently checkable estimates](submissions/8991a39f.md) |

**Does the multiplicity change?** [An example with two components](leads/local-cut.md) gives lengths 7 and 0 at one prime, and 1 and 1 at the other. The new Lean check identifies which comparison applies to the [accepted proof](submissions/5f282a0b.md).

**Which ten blocks cover the next scalar gap?** [Generate the kernel vectors](leads/rank-sweep.md) and test 5,989 blocks. The ten selected blocks give a surplus of 56,937 at the agreement target for 69.90. This covers one inequality. The [69.89 run](submissions/8991a39f.md) failed during the build and received no mathematical verdict.

**How much of a pole charge can be removed?** [Four exact counts](leads/pole-moment.md) connect a rejected 69.84 entry to the later 69.89 attempt. They explain how to retain the Taylor tests while lowering their degree cost.

**Where do seven extra powers enter?** The [Lean example](leads/short-jet.md) starts at the third derivative already stored in the jet. It proves an exact factorization of the public numerator and checks when ideal membership is preserved.

**Which columns survive together?** In [a nine-row example](leads/pole-minors.md) the highest grades give 68, while the best nonzero minor gives 67. The same calculation saves about 0.057% of one pole moment at a public parameter set.

**Does a root fix a slope?** [Four equations over five elements](leads/slope-test.md) distinguish a unique derivative from a crossing, a repeated factor and an obstruction. Follow the [chain rule](papers/mathlib-deriv.md) into the public proof.

**How far do 76 more rank units go?** [Recompute fourteen blocks](leads/scalar-blocks.md) of the promoted 69.87 proof. Eight tighter caps would cover the scalar dimension test at 69.88. The other obligations at that target remain open. See the [nullspace guide](concepts/nullspace.md) for the independence check.

**Which field does a rank test see?** [Two orbits over seven elements](leads/fixed-rank.md) distinguish dependence over a fixed field from a rank loss after evaluation. The example gives the first degree at which all sampled orbits can miss an independent pair.

**How many line coefficients are independent?** [Four directions through a point](leads/line-rank.md) can give seven to ten independent conditions for the same thirteen observations. The example includes a rank formula, a sparse counterexample and an exhaustive calculation.

**What is the gain from dividing by a graph?** In [six double points](leads/residual-rank.md), one division proves an exact dimension of nine. The example checks every one of 3,780 configurations over the field with seven elements. The [residual conditions guide](concepts/residuals.md) explains which requirements survive division.

The 69.84 entry missed the required improvement after the leader changed. The two 69.85 runs have identical lower proof trees. [The second run](submissions/5b6723c7.md) was accepted and promoted. Yukon promoted the 69.86 proof on 15 December. On 16 December, Yukon [promoted the 69.87 proof](submissions/5f282a0b.md). It rejected the [later attempt](submissions/d7cb7c38.md) because a tie did not clear the improvement rule.

**When can four products span only two dimensions?** [Two planes in a finite field](leads/product-rank.md) compares every ordered pair over the binary field in extensions of degrees four and five. The [product space guide](concepts/product-spaces.md) explains what the calculation can and cannot tell us about the rank of interpolation constraints.

**Read a fibre three ways.** [One determinant order, three different counts](leads/determinant-order.md) compares two simple points, a double contact and a point at infinity. A short Python program checks every specialization over the field of seven elements.

**Earlier calculation.** [Two excluded regions overlap in ten places](leads/two-boxes.md). See why two independent cubics have at most thirteen common zeros on a 5 by 6 grid. [Beelen and Datta](papers/BD18.md) give the general statement. The example includes a check of every possible pair of leading exponents.

The two degree tests leave [655 of 1,104 integer triples](leads/joint-caps.md). The worked example separates that count from the dimension of an interpolation space. It includes a short Python check and a reading guide to [Koetter and Vardy](papers/KV03.md).

The [69.81 replay proposal](submissions/080a4c38.md) was rejected because the required improvement had moved. It still gives a useful comparison of 199 shortened files.

[Explore the attribution data](overview/02-attribution.md) and [check a failed counting strategy](negatives/direct-shortening.md). [Run a query](queries.md) to connect proof notes with sources and status. [Research Commons field notes](feedback/README.md) track the reports behind this hub.

## What changed at 69.80?

At 09:00 UTC on December 15, tianhanz’s [four-jet construction](submissions/c749f0dd.md) became the first accepted 69.80 result in the records. It uses a different argument from several submissions with nearby scores. [Compare the proofs and see where their interval boundaries move](comparison.md).

The exact fraction matters. Moving anywhere inside the 179,643-agreement cell still falls short of 69.80. At 305/969 the proof reaches 179,633 agreements while keeping the combination error at most 2⁻¹²⁸. The [worked example](worked.md) shows which branches have room and which meet their budgets exactly.

## Download and cite

[BibTeX](data/bibliography.bib) · [CSL-JSON](data/bibliography.csl.json) · [Reading notes](data/literature.json) · [Proof notes](data/proof-notes.json) · [Results CSV](data/accepted.csv) · [JSON-LD graph](data/graph.jsonld)

[Bibliography with locators](data/bibliography.json) · [Accepted snapshot](data/frontier.json) · [Lineage](data/submissions.json) · [Lead tests](data/leads.json) · [Typed graph](data/semantic-graph.jsonld) · [Unaccepted submissions](data/unaccepted.json) · [Negative results](data/negatives.json) · [Inventory](inventory.json)

[Cite this Hub](COMMONS.md#cite-this-hub) · [Pin this edition](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/wiki-028) · [Signed store](https://github.com/brandon-eigenlabs/proximity-prize-commons-hub/tree/edition-028) · [Contribute or correct a credit](COMMONS.md#contribute-back)

This independent reading guide uses AI-assisted curation. It carries no endorsement from the competition or the authors of the linked works. Cite the original proofs and papers for their results.
