---
type: Implementation evidence
title: Requirement scorecards at c7a62ae
description: Local scorecard results for PRDs and ERDs with and without requirement statements.
owner: Suite maintainers
revision: c7a62aefbdd0ac4944a4506127e4190accf7015e
method: Local Mission Control 0.19.0 scorecards on macOS
evidence_ref: rules/fixtures/requirements/index.md
limits: Structural presence only. The checks do not assess correctness, testability or implementation.
---

# Requirement scorecards at c7a62ae

**Local check on 2026-12-18 UTC.** In a temporary workspace, keep the frontmatter of each example and replace the body with the corresponding fixture under `rules/fixtures/requirements/`. Read each document with the Mission Control `read_scorecard` tool.

| Body | PRD | ERD | Errors per document |
| --- | ---: | ---: | ---: |
| General introduction only | 75 | 75 | 1 |
| Named heading without a statement | 75 | 75 | 1 |
| Functional requirement only | 100 | 100 | 0 |
| Non-functional requirement only | 100 | 100 | 0 |

Each document had its other required fields. The rule pack in `rules/requirements.yaml` and weights in `.config/mission-control/config.toml` produced one 25-point deduction for a missing requirement. The original [PRD](../examples/prd.md) and [ERD](../examples/erd.md) both scored 100 after the example updates.

The [design](../designs/lifecycle.md) describes how a future reader might inspect implementation separately. This check covers document scoring only.
