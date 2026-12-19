---
type: Implementation evidence
title: Explain which earlier results still apply
description: Five offline comparisons distinguished a changed Account definition from a change to the accepted reviewer.
owner: Suite maintainers
revision: 7c5f30776754537e8b4e6f1c67672435eecb6e8c
method: Staged Mission Control Scala CLI on macOS with JDK 25 and sbt 2.1.2, Scala tests and Cucumber scenarios.
evidence_ref: src/test/scala/moonrockz/missioncontrol/PlanningTest.scala
limits: Fictional local declarations, explicit dependencies and subject-specific producer lists. No identity verification, automatic reuse or owner acceptance.
---

# Explain which earlier results still apply

The offline Account comparison exercised case 3 of the
[test plan](../requirements/requirement-impact-tests.md). The product
question was whether the team could still rely on the earlier drafting
review after changing who needs a verified identity.

## Compare the proposals

At the original baseline the account-wide proposal required a fresh
drafting review. The publication-only proposal preserved it. Both left
the independent text preservation result applicable. Both flagged the
editor pass for reassessment and identified the missing import result.
The baseline still counted one observed route and one pass out of two.

## Change one input at a time

The staged CLI saved both forecasts and reassessed the saved proposals
against four more baselines. These were the results for the drafting
review under the publication-only proposal.

| Version | Fixture change | Assessment | Explanation |
| --- | --- | --- | --- |
| 1 | Original Account example | Applies | Inputs matched and the local policy accepted the reviewer. |
| 2 | Changed the Account definition under its existing IRI | Reassess | The digest changed for `urn:mc:vocab#Account`. |
| 3 | Restored Account and changed only the Publish label | Applies | The drafting review had no dependency on that label. |
| 4 | Replaced the accepted reviewer with another producer | Reassess | The original producer fell outside the policy. The drafting input digests matched version 3. |
| 5 | Restored the policy and removed the producer declaration | Unknown | The review no longer identified a producer. |

The independent text result remained applicable in all five versions.
After moving the workspace, new JVM processes reopened each version and
returned the same reports. An [earlier history](scala-history-775771b.md)
from revision `775771b` reopened with an empty assessment list.

## Repeat the checks

Build the recorded Scala revision with `sbt "testFull;stage;laikaSite"`.
A clean build passed 41 tests, including one wrapper for four Cucumber
scenarios. Follow the review example in `docs/planning.md` using a copy of
`examples/account`. The initial workspace digest was
`sha256:f00e204b4c800a40c013a8451018a5fa6bf75f1e8b0f9a9e2a71b4129c40137e`.

The fixture writer edited Turtle between calls. The macOS sandbox blocked
CLI network access and source writes. Source digests matched before and
after each call. History reads also ran with writes to the store blocked.

This supports part of `impact-3` in the [offline milestone](../milestones/requirement-impact.md).
The planner relied on the supplied declarations. It did not authenticate
producers, inspect external files, approve work or skip CI. Combined
scorecards and the owner's assessment remain open.
