---
type: ERD
title: Evaluate two requirement changes offline
description: Isolate alternatives, trace effects and preserve the evidence behind a saved forecast.
owner: Suite maintainers
status: draft
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#erd
verification: Replay the Account comparison in a disconnected workspace and check results, history and side effects against the test plan.
---

# Evaluate two requirement changes offline

**Proposed engineering requirements.** The [product owner](../journeys/requirement-impact.md) needs to compare verification at account level with verification at publication. The [requirement map](requirement-impact-map.md) connects each technical condition to the [PRD](requirement-impact.md) and [test plan](requirement-impact-tests.md).

## Implementation boundary

Start with one local workspace and explicit relationships. A workspace reader supplies the revision, including local edits, dictionary definitions, requirements, evidence, responsibilities and applicable policies. The assessment uses that snapshot and each scenario's proposed changes. It returns conclusions with their reasons. The reader can inspect the results without permission to apply changes.

Keep the comparison independent of the interface and storage adapter. Use the [shared event history](../designs/factory.md) for saved planning records. A live workspace update can offer reassessment. It cannot silently change an open comparison. This milestone requires no hosted service, general-purpose scheduler, source code inference or new retention infrastructure.

## Requirements

### Functional requirement: impact-eng-1 Isolate alternatives

WHEN the owner starts a comparison, Mission Control SHALL evaluate each [planning scenario](https://moonrockz.github.io/mission-control#planning-scenario) against one common, identifiable baseline.

#### Acceptance criteria

- Each alternative has a distinct identifier, assumptions and proposed edits. Each result identifies its scenario revision and the baseline inputs used, including relevant uncommitted changes.
- Editing the first alternative leaves the other alternative and baseline unchanged. Reversing evaluation order produces the same conclusions for each.
- If the workspace changes during capture, use one consistent snapshot or request a retry. Never combine input revisions silently.

### Functional requirement: impact-eng-2 Trace effects through explicit relationships

WHEN an alternative changes a rule or definition, Mission Control SHALL trace each affected or uncertain claim to the relevant source and relationship path.

#### Acceptance criteria

- Follow stable identifiers and the definitions in scope. Explain the paths from [Account](urn:mc:vocab#Account) to private reading and drafting, and from the publishing rule to the editor and import job. The bank account's distinct identifier prevents a label match from creating a dependency.
- A missing rule or ambiguous reference identifies the unresolved dependency and leaves that conclusion unknown. Keep independent paths usable. A cycle terminates without repeating the same effect.

### Functional requirement: impact-eng-3 Reassess only the affected claims

WHEN a scenario changes an input to an [assessment](https://moonrockz.github.io/mission-control#assessment), Mission Control SHALL explain whether a prior result still applies to the claim under current policy.

#### Acceptance criteria

- Compare the subject, relevant inputs, producer, scope and policy. Trace each conclusion to its original evidence or state what is missing. An unchanged identifier cannot conceal a changed definition.
- The account-wide change requires a fresh drafting review. The publishing-only change preserves the review when the relevant inputs and policy match. Neither alters the original review or the independent text preservation result.
- Missing inputs or a policy that no longer accepts the producer prevent reuse for that claim. Preserve the earlier result with its original scope.

### Functional requirement: impact-eng-4 Separate coverage from fulfillment

WHEN Mission Control combines domain clarity and verification scorecards, it SHALL expose the contributing findings, applicable checks, observed results and missing evidence separately.

#### Acceptance criteria

- Count distinct applicable publishing routes with an observed result for the assessed inputs. A plan alone contributes no result. A failing result contributes coverage and leaves the condition unmet. A retry for one route cannot increase the route count.
- Follow a deduction to its source and the rubric used. For one confirmed duplicate, apply the [largest weighted deduction](../designs/rubrics.md#choose-the-largest-weighted-penalty) once by default. A probable match alone leaves scores unchanged.
- A high clarity score cannot hide an unverified or failing route. The comparison gives no release approval.

### Functional requirement: impact-eng-5 Preserve the owner's place

WHEN the owner inspects evidence or [RACI assignments](../designs/lifecycle.md) and returns, Mission Control SHALL restore the comparison, both alternatives and the selected gap.

#### Acceptance criteria

- Resolve the four assignments for the selected gap and show their source. An absent assignment is visibly unfilled. A role never substitutes for action authority.
- If a workspace update makes a selected gap obsolete, retain the original view and offer reassessment. Explain the change before switching to the new result.

### Functional requirement: impact-eng-6 Preserve forecasts across revisions

WHEN the owner saves and later reassesses a comparison, Mission Control SHALL keep the original forecast addressable separately from later observations and assessments.

#### Acceptance criteria

- Reopening restores each saved alternative, its baseline, assumptions, relevant rule versions, forecast and supporting references. Discarding an unsaved edit leaves that record unchanged.
- Reassessment records the new inputs and explains the differences. The original missing import result, a later failure and a subsequent pass remain distinguishable. An unavailable historical input is identified explicitly.

### Non-functional requirement: impact-eng-7 Keep analysis local and free of delivery side effects

WHILE external services are unavailable, Mission Control SHALL complete the comparison, local save, reopen and reassessment without remote requests or changes to source and delivery state.

#### Acceptance criteria

- With no AI, CI or factory configured, the owner can complete the [offline milestone](../milestones/requirement-impact.md). Unknown cost remains unknown.
- Exploration requires no writes to the source workspace. Only an explicit save or reassessment of a saved comparison may persist planning history. No policy edit, notification, approval, build or release results from the comparison.

## Verification boundary

The [test plan](requirement-impact-tests.md) describes the evidence needed. Catalog validation can establish document structure and reference integrity. Product behavior and milestone acceptance remain unverified.
