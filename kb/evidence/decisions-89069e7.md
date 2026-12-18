---
type: Implementation evidence
title: ADR scorecards at 89069e7
description: Local scores for real decisions, incomplete comparisons and missing rationale.
owner: Suite maintainers
revision: 89069e7f2ecd19554ffc3d94382e57e3e943b744
method: Mission Control 0.19.0 read_scorecard in an isolated macOS workspace
evidence_ref: rules/fixtures/decisions/index.md
limits: Structural checks cannot verify which choices were considered or the quality of the reasoning.
---

# ADR scorecards at 89069e7

Export the [tested revision](https://github.com/moonrockz/mission-control-suite/tree/89069e7f2ecd19554ffc3d94382e57e3e943b744)
to a temporary directory and register it in an isolated Mission Control
instance. Read each document with `read_scorecard`. The [catalog](../decisions/0001-share-artifact-kinds-by-identifier.md),
[RDF](../decisions/0002-treat-rdf-as-a-shared-moonrockz-foundation.md) and [Kyo data](../decisions/0003-reuse-kyo-data-types-in-portable-rdf.md) records
each scored 100 with no findings.

In that copy, replace the RDF record with each fixture under
`rules/fixtures/decisions/`, retaining the original title and description
so the index stays valid. Read its scorecard after each change.

| Example or edit | Score | Findings |
| --- | ---: | --- |
| Two or three complete choices | 100 | None |
| One option or a duplicate differing in case and spacing | 75 | One comparison error |
| No choice or two chosen rows | 75 | One comparison error |
| Placeholder reason or missing cost | 75 | One comparison error |
| Table in a code fence or a different section | 75 | One comparison error |
| Two choices with the Rationale heading renamed | 80 | Missing rationale |
| Two choices with the owner removed | 90 | Missing owner |
| Empty narrative fixture with no status | 35 | Five errors |
| Original RDF record restored | 100 | None |

The scorecards reported no evaluation problems. These checks establish
how the suite grades the document. They leave the decision's merits,
approval and implementation to separate review.
