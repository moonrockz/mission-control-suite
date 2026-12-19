---
type: Implementation evidence
title: Return to a saved gap after inspecting responsibilities
description: The import gap retained its original assignments and both forecasts while a newer result was available for inspection.
owner: Suite maintainers
revision: 42a5e8b08a6b2cee56b51998d21c42b63baf2f47
method: Local JVM CLI and Scala tests on macOS with JDK 25 and sbt 2.1.2.
evidence_ref: src/test/scala/moonrockz/missioncontrol/ForecastHistoryTest.scala
limits: Fictional declarations and saved comparisons. The owner requests a workspace preview explicitly. No live subscription or authorization check.
---

# Return to a saved gap after inspecting responsibilities

Case 5 of the [offline test plan](../requirements/requirement-impact-tests.md)
used the Account example from the [earlier comparison](scala-applicability-7c5f307.md).
The CLI selected the import job by version and IRI.

## What the owner could inspect

The first version had no import result. The publishing team was responsible,
the product owner accountable, support consulted and authors informed. Each
assignment named `.mission-control/impact/publishing.ttl` as its source.
The rule itself pointed to `kb/routes.md#route-2`.

Removing the responsible assignment and reassessing produced version 2
with an explicit vacancy. The fixture writer then restored the team and
supplied a passing result at `sample-2`. The preview reported that pass
while retaining the selected gap in version 1. The history still contained
two versions until explicit reassessment.

After the workspace moved, version 1 still showed both original forecasts
and the import gap alongside a notice about the pass in version 3.
Opening an older history without assignment sources preserved the roles
and identified the missing provenance.

## Repeat the check

Build the recorded Scala revision with `sbt "testFull;stage;laikaSite"`.
The run passed 45 tests including the wrapper for four Cucumber scenarios.
Use the saved comparison example in `docs/planning.md`. Inspect
`gap STORE 1 urn:demo:import`, then append `--workspace WORKSPACE --compare`
to preview current data and return to the full saved comparison.

The macOS sandbox blocked network access and source writes during CLI
calls. Inspection also ran with history writes blocked. File digests
matched before and after reads. The test exercised `impact-4` in the
[offline milestone](../milestones/requirement-impact.md). It did not
inspect external delivery systems or record an owner decision.
