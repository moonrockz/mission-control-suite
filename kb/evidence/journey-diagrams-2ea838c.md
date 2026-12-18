---
type: Implementation evidence
title: Journey diagram checks at 2ea838c
description: Verify one deduction per journey and recovery when a diagram returns.
owner: Suite maintainers
revision: 2ea838c8ea65985e022f4763f6f8c27fcffaf4e0
method: Mission Control 0.19.0 read_scorecard and strict knowledge validation in an isolated macOS workspace
evidence_ref: rules/fixtures/journeys/index.md
limits: The rule checks for diagram source. It cannot establish that a diagram renders or agrees with the text.
---

# Journey diagram checks at 2ea838c

For [test case 8](../examples/test-plan.md), I exported the
[suite revision](https://github.com/moonrockz/mission-control-suite/tree/2ea838c8ea65985e022f4763f6f8c27fcffaf4e0)
with `git archive` and registered the copy in an isolated Mission Control
instance. I changed only the [adoption journey](../journeys/adopt.md).

| Adoption journey | Score | Findings |
| --- | ---: | --- |
| Original Mermaid flowchart | 100 | None |
| Flowchart removed | 95 | One `journey-diagram` warning |
| Empty Mermaid, PlantUML and BPMN examples together | 95 | One `journey-diagram` warning |
| Flowchart added beside those examples | 100 | None |
| Original file restored | 100 | None |

The [proposed verification journey](../journeys/requirement-impact.md)
scored 100 before and after removing the adoption diagram. Strict validation
failed with one warning after removal and passed for all 46 documents
after restoration. The score does not establish that either user can
complete the journey.
