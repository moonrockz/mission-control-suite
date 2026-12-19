---
type: Design
title: Compose rubrics and explain results
description: Trace a product assessment through each contributing scorecard to the findings and evidence.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Compose rubrics and explain results

**Agreed design.** A [rubric](https://moonrockz.github.io/mission-control#rubric) defines how to assess something. Applying it produces a [scorecard](https://moonrockz.github.io/mission-control#scorecard). A rubric can include other rubrics. The resulting scorecard must let a reader follow each contribution back to the individual findings and evidence.

## Follow a readiness assessment

Suppose a product owner wants to understand a low readiness grade for a milestone.

1. Open the milestone scorecard and see how requirements, engineering, verification and delivery each contributed.
2. Follow the requirements result to the assessed revision of the product requirements document. Open its domain clarity scorecard.
3. Find the requirement that uses “Account” twice. Inspect which phrase refers to a GitHub account, which refers to a Mission Control account and where a dictionary reference is missing.
4. Return to the milestone and see how that finding affected the grade, which checks ran and what remains unknown.

The same domain clarity rubric can assess an engineering requirements document. Each document gets its own result. A team can begin with a single rubric and reuse it later in a wider assessment.

Keep assessment coverage visible at every level. A strong document score alone cannot establish implementation or authorize delivery. See [product and delivery responsibilities](lifecycle.md).

## Explain a configuration gap

Use a rule's declared default when available. A missing required parameter
leaves the check incomplete. An invalid value fails configuration validation
before evaluation. Both outcomes leave a gap in coverage. Neither earns a
pass or deducts points from the artifact.

Suppose four checks pass and a fifth requires the project's approved
domains. Show **Incomplete · 4 of 5 checks evaluated** and identify the
missing setting. Keep completed results visible. Once the owner supplies
a valid list, a link outside that list can produce a document finding.
Preserve the earlier assessment so reviewers can see why coverage changed.

A project can share one approved domain list across rule packs through
explicit bindings. Matching names alone create no dependency. Let the
owner trace each affected check back to that list through its pack
parameter. When the list changes, mark dependent assessments stale and
show which settings changed. Unrelated results remain eligible for reuse.
Keep the earlier scorecard tied to the values that produced it.

## Count a shared finding once

By default, a [finding](https://moonrockz.github.io/mission-control#finding) contributes at most one penalty to a combined score, however many paths through nested rubrics lead to it. Each affected scorecard explains the consequence for its own assessment. The combined scorecard shows which deduction counted and why. An organization can explicitly choose cumulative penalties in its rubric. In that case, show the policy and each deduction.

Suppose one link to the definition of “Account” breaks. Link integrity reports the broken reference. Domain clarity and traceability can both explain what the reader can no longer verify. All three point to the same finding. The author can follow it back to one edit and recheck all three consequences.

Two separate links to the same missing file are two occurrences. Each can incur its own penalty. The [link scoring trial](../evidence/links-1ea96ec.md) illustrates this distinction for document checks. It did not test nested rubrics.

## Identify findings across checks and revisions

Give each finding a stable identifier. Preserve the reporting check, assessed subject, revision and evidence so a reviewer can follow the same problem through multiple reports. Use explicit RDF relationships to explain how findings relate. Only duplicates share a deduction automatically.

| Relationship | Example | Scoring consequence |
| --- | --- | --- |
| Duplicate — [duplicate-of](https://moonrockz.github.io/mission-control#duplicate-of) | Two checks report the same broken “Account” link in the same requirement. | Keep both reports and count one penalty by default. |
| Related — [shares-cause-with](https://moonrockz.github.io/mission-control#shares-cause-with) | Removing one definition breaks separate links in a PRD and an ERD. | Group the repair and score each occurrence separately. |
| Recurring — [recurrence-of](https://moonrockz.github.io/mission-control#recurrence-of) | A check confirms that the link works after a fix. A later edit breaks it again. | Give the new occurrence its own identity and link back to the resolved one. Score only the current occurrence in the new assessment. |
| Independent — [independent-of](https://moonrockz.github.io/mission-control#independent-of) | Two checks report “Account” links. One fails because of a typo and the other because an unrelated definition was removed. | Score and address the problems separately. |

A failed recheck of a still-broken link continues the original problem. A skipped check leaves a gap in the history and cannot establish a fix. Similar wording alone cannot establish a duplicate. An absent relationship leaves the connection unknown.

## Decide when reports match

Mission Control can establish a relationship automatically when a deterministic check verifies it. For example, two checks can identify the same broken link by citing the same document revision, the same link occurrence and the same failure. Record the evidence and the rule used. This path must work without AI.

If both reports name the same missing definition but one omits the link location, show the suggested relationship, the evidence, the confidence assessment and what is missing. AI can help suggest a match. The suggestion alone leaves scoring unchanged, regardless of confidence. Keep it separate from established RDF relationships until an authorized reviewer confirms it or an explicit policy establishes it. Show who or which policy made the decision and how it affected the score.

An authorized reviewer can confirm, reject or correct a match, including an automatic one. Use the [event history](factory.md) to preserve the original assessment. Append the decision with the finding identifiers, supporting evidence, reviewer or policy revision and rationale. If a correction changes the score, show the revised assessment alongside the original and explain the difference.

## Reuse a review decision across revisions

Carry a reviewer's decision forward when the evidence establishes that its relevant inputs are unchanged and current policy permits reuse. Preserve the original decision and record which inputs Mission Control compared for the new revision. Show the reviewer why the decision carried forward or which change or missing evidence requires reassessment.

Suppose a reviewer confirms that two reports refer to the same ambiguous use of “Account” in a [requirement](https://moonrockz.github.io/mission-control#requirement).

- Moving the requirement to a dedicated file can preserve that decision if its identity, the reported occurrence, wording, resolved links and inherited meaning remain unchanged. A new path alone does not require another review.
- Moving the same words under a section that defines “Account” as a bank account changes the context. Reassess the affected reports. Do the same if the referenced definition changes or the new context cannot be established.
- Changing only a scoring weight leaves the finding relationship intact. Apply the current rubric to calculate the new score.

Keep the decision tied to the occurrence the reviewer assessed. A recurrence after a confirmed fix is a new occurrence. The previous decision provides history for the reviewer.

## Choose the largest weighted penalty

When several scorecards cite the same finding, compare their deductions in points on the combined score. Apply the weights along each path to the parent rubric before comparing. By default, count the largest resulting deduction once, even when several paths tie. Evaluation order cannot change the result. A parent rubric can explicitly override this default.

For example, suppose all three scorecards start at 100 and the broken “Account” link is the only finding.

| Scorecard | Local deduction | Parent weight | Deduction on the combined score |
| --- | ---: | ---: | ---: |
| Link integrity | 10 | 50% | 5 |
| Domain clarity | 5 | 30% | 1.5 |
| Traceability | 15 | 20% | 3 |

Link integrity has the largest effect on the combined score. The parent deducts 5 points once, giving **95**. A rubric that explicitly adds all three deductions would give **90.5**. In either case, the reader can inspect all three assessments.

## Open decisions

The [document example](../proposals/scorecards.md) proposes a weighted mean, rules for missing assessments and ways to identify a term in context. These details remain open.
