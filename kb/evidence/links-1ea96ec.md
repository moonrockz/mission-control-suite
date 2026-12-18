---
type: Implementation evidence
title: Link scoring and requirement relationships at 1ea96ec
description: Local scorecard checks for missing files, incorrect references and restored links.
owner: Suite maintainers
revision: 1ea96ec7416501a5ff97a6142f7f662f1f8959d2
method: Mission Control 0.19.0 CLI and isolated workspace on macOS
evidence_ref: rules/fixtures/relationships/index.md
limits: Structural checks only. No external link requests, acceptance decisions or release checks.
---

# Link scoring and requirement relationships at 1ea96ec

In a separate workspace, edit one example at a time and run `read_scorecard` on the document that contains the link. Restore the original text before the next case.

| Change | Score | Finding |
| --- | ---: | --- |
| Replace the first ERD link to catalog-2 with a missing path | 90 | One broken link |
| Replace both links with the same missing path | 80 | Two broken links |
| Keep the file but change its row ID or category | 90 | One identity error in each trial |
| Change the PRD's OpenSpec mapping to an undeclared ID | 90 | One mapping error |
| Change the map's target to a missing file | 90 | One broken link |
| Keep the file but use an absent target ID | 90 | One relationship error |
| Cite the test plan as satisfying a requirement | 90 | One relationship error |
| Break the factory roadmap link on the suite roadmap | 90 | One broken link |
| Restore the ERD, PRD, map and roadmap | 100 | No findings on each document |

The [earlier check](formats-7b81cad.md) recorded no deduction for the broken ERD links. The first trial with both weights charged three findings for two missing paths. Excluding broken paths from the identity check removed that extra charge.

Before link scoring, the suite roadmap was unscored. Its new score measures link validity alone. The [requirement map](../examples/relationships.md) distinguishes planned verification from a satisfaction claim. A passing map check cannot establish that a requirement was met.
