---
type: Implementation evidence
title: Compare verification scenarios offline
description: Three local proposals showed how the point of verification changes the predicted effects on access and publishing.
owner: Suite maintainers
revision: 4b3a96232277a3b6a750e3f0e0645b5dc602ecb6
method: Local JVM CLI, Scala tests and Cucumber scenarios on macOS using JDK 25 and sbt 2.1.2.
evidence_ref: src/test/scala/moonrockz/missioncontrol/PlanningTest.scala
limits: Fictional Account data, one proposed condition per scenario, explicit dependencies only. No policy execution, trust assessment, saved history or owner acceptance.
---

# Compare verification scenarios offline

At the recorded local Mission Control Scala revision, the staged CLI
compared the [two proposed verification rules](../journeys/requirement-impact.md).
It also compared the first proposal with a narrower editor-only alternative.
All three forecasts used the same Account baseline.

## Predicted effects

| Proposed scope | Read private posts | Save drafts | Editor | Import job |
| --- | --- | --- | --- | --- |
| Every account | Conflict | Conflict | Required | Required |
| Publication | Preserved | Preserved | Required | Required |
| Editor only | Preserved | Preserved | Required | Unchanged |

Only the account-wide proposal flagged the drafting review for reassessment.
The bank account stayed outside the forecast. The baseline contained one
fictional editor pass and no observed import result. Requiring verification
at the import job left that gap open.

## Repeat the comparison

From the Scala repository root, build with `sbt "testFull;stage;laikaSite"`.
The fresh build passed 29 tests, including a wrapper for three Cucumber
scenarios. The first build needs access to source dependencies.

```sh
java -jar target/mission-control/mission-control.jar plan examples/account \
  examples/account/scenarios/all-accounts.yaml \
  examples/account/scenarios/publishing-only.yaml --json
```

The workspace baseline was
`sha256:3f384360fa5917cd330b8d9749eae8befda523e066b7b6afbbc69641901fe027`.
Reversing the file arguments reversed forecast order and preserved their
contents. Replacing the second proposal with the editor example from
`docs/planning.md` preserved the first forecast and baseline.

## Scope of the checks

These results support parts of cases 1, 2 and 7 in the
[offline test plan](../requirements/requirement-impact-tests.md).

- Tests changed an input during scenario capture and observed a retry request.
  Editing an assumption changed only that scenario's revision. Local edits
  to the shared definition appeared in both forecasts.
- Removing a permission or a dependency left the affected result unknown.
  Independent conclusions survived. A cycle terminated and a test coverage
  link did not propagate an access condition.
- The macOS sandbox denied network access and writes to the example and
  suite for the staged queries. Input digests matched before and after.
  The check did not count attempted connections or inspect external delivery
  systems. Build cost remained unknown.

The [milestone](../milestones/requirement-impact.md) remains open. The
forecast does not establish that any route enforces the policy. Review
reuse, historical reassessment and owner acceptance need separate evidence.
