---
type: Design
title: Explain what a change affects
description: Share evidence and reassess only the work affected by a change.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Explain what a change affects

**Agreed design.** Mission Control, the software factory and Moon-Lander should share a way to answer a user's question about a change. What remains valid, what work needs repeating and why?

## Separate three questions

1. [Evidence](https://moonrockz.github.io/mission-control#evidence) — What did a check or reviewer observe, about which subject and under what conditions?
2. [Assessment](https://moonrockz.github.io/mission-control#assessment) — What does that evidence establish against the applicable criteria? Which gaps remain?
3. [Decision](https://moonrockz.github.io/mission-control#decision) — Who decided what, for which purpose and under which policy? Does current policy still permit relying on that decision?

Each domain defines the inputs that matter, which producers and evidence it accepts, and when a result can carry forward. The shared foundation tracks identities, dependencies and provenance. It preserves the history of each result, identifies which conclusions a change invalidates and explains the reason to the user. Use the [factory's event history and RDF identifiers](factory.md) so an explanation can follow a dependency across products.

Use the same dependencies and assessment rules for [impact analysis before and after a change](impact.md). Mission Control can apply them to the evidence available in a workspace without running the factory.

## Follow one dictionary edit

Suppose a team changes the definition of “Account” without changing its identifier. A product owner wants to know whether yesterday's review and verification still apply.

| Work | What Mission Control should explain |
| --- | --- |
| Requirement review | Reassess the [review decision](rubrics.md#reuse-a-review-decision-across-revisions) that depended on the old meaning. Show the changed definition and the affected requirement. |
| Requirement fulfillment | Keep the original test result. Reconsider whether the behavior it tested still satisfies the revised requirement. Identify any missing scenario. |
| Build and test | Reuse eligible task results if the complete inputs are unchanged. If a generator consumes the definition, check the resulting output and its dependents. |
| Release | Preserve the identity and qualification history of existing bytes. Check current eligibility and authority for the requested destination under the [delivery policy](../decisions/delivery.md). A prior assessment cannot trigger Stable promotion. |

When a dependency is unknown, identify the gap and the verification needed to resolve it. Preserve the original result for the revision it covered. Recheck the actual target and current policy before acting on a plan.

## Evidence still needed

The [proposed task reuse experiment](../proposals/reuse.md) compares predictions with full verification. The design alone supplies no evidence that the factory can safely skip a check.
