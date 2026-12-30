---
type: Milestone
title: Assess a requirement change offline
description: A product owner can compare two changes and explain the consequences before committing to either.
id: assess-requirement-impact
owner: Suite maintainers
workstream: /delivery.md
status: draft
maps_to:
  - "https://github.com/moonrockz/mission-control-scala/milestone/2"
---

# Assess a requirement change offline

**Proposed outcome.** Starting at a publishing requirement, a product owner can [choose where to require verification](../journeys/requirement-impact.md) or defer the choice for a specific reason. The [PRD](../requirements/requirement-impact.md) defines each condition's acceptance criteria.

## Conditions

- **impact-1** The owner can compare both alternatives against the same baseline and identify the change in each.
- **impact-2** The owner traces the effects on readers and authors to the Account definition and explains why the bank account is unaffected.
- **impact-3** The owner identifies a review to revisit, a result that still applies and a publishing route with missing evidence. They can explain the gaps behind the assessment.
- **impact-4** The owner identifies who investigates the gap and who decides. They can return from the supporting material with both alternatives intact.
- **impact-5** The owner can reopen a saved comparison, distinguish a missing result from a later failure and a successful retry, and discard an unsaved alternative without losing history.
- **impact-6** The owner completes the comparison offline without changing the source requirements or triggering delivery.

## Evidence to collect

The [offline Scala exercise](../evidence/scala-offline-f4c9c19.md) records observations for all six conditions. Owner acceptance remains open.

Use the [requirement map](../requirements/requirement-impact-map.md) to find the engineering conditions and [planned cases](../requirements/requirement-impact-tests.md) for each step.

For each condition, link the tested product revision, workspace snapshot, environment, observed result and supporting record to `milestone:assess-requirement-impact` in the ledger. Capture the owner's explanation of the trade-off and the missing evidence. Compare the source files and delivery activity before and after the exercise.

Repeat the affected steps with the changed baseline and record any failure and retry. Keep the milestone open until the suite owner checks all conditions and records the decision. Document validation alone cannot establish this outcome.
