---
type: Implementation evidence
title: Engineering catalog checks at 4b30b54
description: Local validation of the impact ERD, requirement map and test plan.
owner: Suite maintainers
revision: 4b30b54227d4ba5184e4d973d4351113d02f9ed3
method: Mission Control 0.19.0 CLI with isolated workspace copies on macOS
evidence_ref: kb/requirements/requirement-impact-map.md
limits: Document classification and relationship checks only. The seven planned product cases have not run.
---

# Engineering catalog checks at 4b30b54

## What the catalog recognized

In a local copy, `read_resource_view` reported six functional requirements and one non-functional requirement in the [ERD](../requirements/requirement-impact-erd.md). The identifiers ran from impact-eng-1 through impact-eng-7. The [map](../requirements/requirement-impact-map.md) yielded seven refinement rows and seven verification rows, each with source, relation and target facts.

The ERD, map and [test plan](../requirements/requirement-impact-tests.md) each scored 100 with no findings in `read_scorecard`. These scores cover the configured document checks. The [milestone](../milestones/requirement-impact.md) still needs product evidence.

## Recheck the rule

1. Run `mission-control kb validate kb --strict` on this revision. All 39 documents passed. Substituting the relationship rule from d80c92a exhausted its 100,000-step budget.
2. Restore the indexed lookup from 0a0bbc6. Add 100 unrelated notes to the bundle and index in a scratch copy. All 139 documents passed under the same budget.
3. Change one map row at a time, restoring it between runs. An unknown engineering source, an unknown product target and a PRD cited as a test plan each produced one relationship error. A missing test plan path produced one broken link finding with no second charge.
