---
type: Implementation evidence
title: Requirement formats and OpenSpec mappings at 7b81cad
description: Local scorecards and resource facts for grouped, tabular and mixed examples.
owner: Suite maintainers
revision: 7b81cad103a47c630718ad7766676988a47dec79
method: Mission Control 0.19.0 CLI and isolated workspace on macOS
evidence_ref: rules/fixtures/formats/index.md
limits: Local structural checks. The mapping cannot establish the meaning or delivery of a remote change.
---

# Requirement formats and OpenSpec mappings at 7b81cad

**Local results.** The checked [PRD](../examples/prd.md) used one grouped requirement. The [ERD](../examples/erd.md) used a table with one inline statement and one link. Both examples earned 100 with no findings.

## Scorecards

In an isolated copy of this revision, keep the other required fields and read each document with `read_scorecard` after each edit.

| Edit | Result |
| --- | --- |
| Substitute the mixed example for each body | Both scored 95 with one warning each. |
| Leave only an empty Requirements heading | Both scored 75 with one error each. |
| Break both links to the dedicated ERD requirement | One identity error and two broken-link warnings. The numeric score stayed at 100. |
| Supply 100 unique functional rows | The ERD scored 100 with no evaluator problem. |

An earlier duplicate check exhausted the evaluation budget on the 100-row case. Checking the number of distinct IDs resolved that failure without increasing the budget.

## Traceability

The `read_resource_view` result associated the change proposal URL and the reference to catalog-1 with the same row. The ERD exposed catalog-2 and catalog-3 on different text ranges. The rule fixtures detected duplicate IDs, an unknown mapped ID, a wrong proposal path and mismatched linked requirements.

The checks establish how Mission Control reads these documents. A reviewer still needs to verify the linked change and inspect the [test results](catalog-38c552d.md) against the intended scope.
