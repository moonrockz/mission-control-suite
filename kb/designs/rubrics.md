---
type: Design
title: Compose rubrics and explain results
description: Trace a product assessment through each contributing scorecard to the findings and evidence.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Compose rubrics and explain results

**Agreed design.** A [rubric](https://moonrockz.org/mission-control#rubric) defines how to assess something. Applying it produces a [scorecard](https://moonrockz.org/mission-control#scorecard). A rubric can include other rubrics. The resulting scorecard must let a reader follow each contribution back to the individual findings and evidence.

## Follow a readiness assessment

Suppose a product owner wants to understand a low readiness grade for a milestone.

1. Open the milestone scorecard and see how requirements, engineering, verification and delivery each contributed.
2. Follow the requirements result to the assessed revision of the product requirements document. Open its domain clarity scorecard.
3. Find the requirement that uses “Account” twice. Inspect which phrase refers to a GitHub account, which refers to a Mission Control account and where a dictionary reference is missing.
4. Return to the milestone and see how that finding affected the grade, which checks ran and what remains unknown.

The same domain clarity rubric can assess an engineering requirements document. Each document gets its own result. A team can begin with a single rubric and reuse it later in a wider assessment.

Keep assessment coverage visible at every level. A strong document score alone cannot establish implementation or authorize delivery. See [product and delivery responsibilities](lifecycle.md).

## Count a shared finding once

By default, a [finding](https://moonrockz.org/mission-control#finding) contributes at most one penalty to a combined score, however many paths through nested rubrics lead to it. Each affected scorecard explains the consequence for its own assessment. The combined scorecard shows which deduction counted and why. An organization can explicitly choose cumulative penalties in its rubric. In that case, show the policy and each deduction.

Suppose one link to the definition of “Account” breaks. Link integrity reports the broken reference. Domain clarity and traceability can both explain what the reader can no longer verify. All three point to the same finding. The author can follow it back to one edit and recheck all three consequences.

Two separate links to the same missing file are two occurrences. Each can incur its own penalty. The [link scoring trial](../evidence/links-1ea96ec.md) illustrates this distinction for document checks. It did not test nested rubrics.

## Open decisions

The [document example](../proposals/scorecards.md) proposes a weighted mean, rules for missing assessments and ways to identify a term in context. These details remain open. If two rubrics assign different penalties to the same finding, which contribution should the combined score use?
