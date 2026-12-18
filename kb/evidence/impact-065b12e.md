---
type: Implementation evidence
title: Catalog checks for the impact proposal at 065b12e
description: Check requirement identities, document scores and relationship validation in a larger bundle.
owner: Suite maintainers
revision: 065b12ecf296b7ec036926a38bb3fa0f1f4d9ff7
method: Mission Control 0.19.0 CLI on macOS with isolated workspace copies
evidence_ref: kb/requirements/requirement-impact.md
limits: Document checks only. No implementation, offline user trial or owner acceptance of the proposed feature.
---

# Catalog checks for the impact proposal at 065b12e

The [PRD](../requirements/requirement-impact.md), [journey](../journeys/requirement-impact.md) and [milestone](../milestones/requirement-impact.md) each scored 100 with no findings under the active rules. The checks below concern the catalog. The user outcome remains untested.

## Reproduce the observations

1. Inspect the PRD with `read_resource_view`. It reported impact-1 through impact-6 in order, five functional requirements and one non-functional requirement.
2. Read each document with `read_scorecard`. In a scratch copy, remove the PRD outcome and rename the six requirement headings to “Outline” while retaining their text. The PRD scored 60 with deductions of 15 for the missing outcome and 25 for missing recognized requirements.
3. In a fresh copy run `mission-control kb validate kb --strict`. All 35 documents passed. Substituting the relationship rule from 87c9ed8 exhausted its 100,000-step budget. Restore the rule from 334c50d and add 100 unrelated indexed notes. All 135 documents passed under the same budget.
4. In the enlarged copy change the two catalog-1 targets in the [requirement map](../examples/relationships.md) to catalog-99. The checker reported the undeclared ID.
