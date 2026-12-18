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

## Open decisions

The [document example](../proposals/scorecards.md) proposes a weighted mean, rules for missing assessments and ways to identify a term in context. These details remain open. In particular, if both domain clarity and traceability cite the same broken reference, how should the parent rubric count its effect?
