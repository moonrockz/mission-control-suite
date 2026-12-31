---
type: Design
title: Explain the same policy result in both products
description: Follow an ADR from its source document to the check, finding, score and authority behind the result.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Explain the same policy result in both products

**Agreed direction.** An author removes the owner from a decision.
Mission Control should explain which rule caught it and why the document
lost ten points. A team reviewing that revision with Scala should be able
to reproduce the explanation with the same policy inputs.

[ADR 0005](../decisions/0005-share-policy-contracts-in-the-suite.md)
puts the shared behavior here. The [rule pack proposal](../proposals/rule-pack-sources.md)
contains draft syntax and acceptance examples. Neither document establishes
Scala support.

## What should the two readers agree on?

| Question | Shared behavior |
| --- | --- |
| What did the check see? | The [knowledge projection](https://moonrockz.github.io/mission-control#knowledge-projection) identifies the document, bundle, revision, fields, body and related records available to the rule. Preserve missing fields and the source of each relationship. |
| Which [overlays](foundations.md#what-changes-when-maya-turns-off-an-overlay) mattered? | Record the revisions selected by policy, the values they contributed and any unresolved conflicts. Changing a personal view leaves shared checks unchanged. |
| Which checks applied? | Resolve the selected [rule pack](https://moonrockz.github.io/mission-control#rule-pack), source files, imports, rule names, selectors and evaluation limits. Report missing capabilities explicitly. |
| Who set the limit? | For each [policy refinement](https://moonrockz.github.io/mission-control#policy-refinement), explain what was inherited, which changes were authorized, the effective value and any refusal. |
| Why did the score change? | Preserve rule identity, affected subject, finding, severity and weight. Use the [rubric](rubrics.md) to explain deductions, coverage and grade. |
| Can work proceed? | Show the separate workflow decision, its authority and any exception. A high score grants no approval. |

Keep the Rego language cases with the [engine maintainers](../decisions/0004-extract-rego-and-port-it-to-scala.md).
Each product owns its adapters, implementation specifications, storage,
target-specific tests and evidence. The suite owns portable examples and
expected results. Implementations can add cases for local behavior.

## Follow a proposed refinement

An editorial pack defaults to 100 words per paragraph. A project with
permission to set the limit chooses 80. Show the default, the effective
value and the project as its source. A paragraph of 81 words now earns
a finding. If the project only changes the weight, reuse that finding
and recompute the score.

- **Refused override.** Keep the authorized limit and explain the refusal.
- **Missing required value.** Mark the check incomplete. Award no pass and deduct no points from the document for the setup error.
- **Shared setting.** Bind the value explicitly to each check. Matching names alone confer no access.

The [proposal](../proposals/rule-pack-sources.md#inspect-a-parameter-before-changing-it)
covers types, defaults, precedence and diagnostics. Test these cases as
each reader gains the corresponding capability.

## Check the decision in both products

Use [ADR 0005](../decisions/0005-share-policy-contracts-in-the-suite.md)
in an isolated copy of the suite. Keep its path, the full bundle, local
rules and weights fixed. Vary only the frontmatter field shown here.

| Case | Edit | Expected host result |
| --- | --- | --- |
| `adr-owner-present` | Keep `owner: Suite maintainers` | No `adr-owner` finding, score 100 |
| `adr-owner-missing` | Remove the owner | One `adr-owner` error on this ADR, score 90 |
| `adr-owner-restored` | Restore the owner | Finding cleared, score 100 |

Read the [MoonBit observations](../evidence/policy-authoring.md) for this exercise.
This rule uses a required field. Compare the [standalone Rego case](../evidence/rego-owner-51ab24cb.md)
separately. A reader can pass one and lack the other. Record the case ID,
suite revision, input digest, policy and rubric versions, reader revision,
target, result and gaps. An unsupported or skipped case stays open.

## Adopt a version deliberately

Begin with a reviewed suite revision. As contracts stabilize, publish
independently versioned `0.x.0` standards packages for the shared resources.
Exercise the same inspect, select, install and check commands a customer
uses. Pin versions, dependency closure and digests. Require a compatible
reader and explicit activation. Verify offline use and rollback before
adopting an update.

The [current installation example](../milestones/adopt.md) covers the
artifact vocabulary. Packaging the proposed file-based packs and comparing
both hosts remain future work. Avoid a live dependency on a sibling checkout.
