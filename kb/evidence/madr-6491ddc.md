---
type: Implementation evidence
title: MADR scorecards at 6491ddc
description: Verify option counts and separate rationale scoring after the MADR migration.
owner: Suite maintainers
revision: 6491ddc04e6c1e733dd82738d6dba4bcc3d649c2
method: Mission Control 0.19.0 read_scorecard in an isolated macOS workspace
evidence_ref: rules/fixtures/decisions/index.md
limits: Local document checks only. The scores cannot verify the history or merits of a choice.
---

# MADR scorecards at 6491ddc

In a clean export of the [tested revision](https://github.com/moonrockz/mission-control-suite/tree/6491ddc04e6c1e733dd82738d6dba4bcc3d649c2),
register the workspace in a separate instance and run the [catalog test plan](../examples/test-plan.md)
case 4. The catalog, RDF and Kyo data records each started at 100.

| Change to the catalog decision | Score | Finding |
| --- | ---: | --- |
| Remove one rejected option from the list, outcome and comparison | 100 | None |
| Remove the second rejected option from all three places | 75 | `adr-options` |
| Restore two choices and remove the reason in the selected option's sentence | 80 | `adr-rationale` |
| Restore the original record | 100 | None |

All six rule fixture sets passed. Strict validation reported no findings
across the 43 documents in that revision. The [earlier ADR checks](decisions-89069e7.md)
describe the previous table format.
