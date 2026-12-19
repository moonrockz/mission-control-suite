---
type: Implementation evidence
title: Reopen and reassess offline forecasts
description: Separate JVM processes preserved the original gap, a failed import check and its passing retry in a local Eventing history.
owner: Suite maintainers
revision: 775771b082982bd627bdc2dc99e6d61675554bde
method: Local JVM CLI on macOS with JDK 25, sbt 2.1.2 and Eventing JSONL 0.7.0.
evidence_ref: src/test/scala/moonrockz/missioncontrol/ForecastHistoryTest.scala
limits: Fictional Account observations, trusted local history and declared references only. No external evidence retrieval, trust assessment or owner acceptance.
---

# Reopen and reassess offline forecasts

The staged Mission Control Scala CLI saved the [two verification proposals](scala-planning-4b3a962.md)
together. After one YAML file was removed and the other edited, separate JVM
processes reassessed the original proposals against new workspace inputs.
The original forecasts and the failed attempt remained readable after the
workspace moved.

## What changed

The editor retained its fictional pass at `sample-1`. The import job failed
at `sample-2` and passed on a retry at the same revision. Each version counted
the two routes once each.

| Version | Import observation | Observed | Passed |
| --- | --- | --- | --- |
| 1 | Missing | 1 of 2 | 1 of 2 |
| 2 | Failed, referencing `urn:demo:failure` | 2 of 2 | 1 of 2 |
| 3 | Passed, referencing `urn:demo:retry` | 2 of 2 | 2 of 2 |
| 4 | Restored the original inputs | 1 of 2 | 1 of 2 |

Version 4 identified the previous evidence as unavailable in the current
comparison. Version 3 still contained the reference. The CLI did not check
the availability of the evidence at its destination. Cost stayed unknown.

## Reproduce the journey

In the Scala repository at the recorded revision, run
`sbt "testFull;stage;laikaSite"`. A fresh build passed 34 tests, including
one wrapper for three Cucumber scenarios. Initial dependency resolution
needs network access.

Follow the save and retry examples in `docs/planning.md` from that revision.
The commands produced these baseline digests for the example files.

- Original and restored inputs produced `sha256:3f384360fa5917cd330b8d9749eae8befda523e066b7b6afbbc69641901fe027`.
- The failed attempt produced `sha256:8ef602ccef2b37a2bedc0478b93e8ce19402c14b7e48ffa662a612f867ae87a0`.
- The retry produced `sha256:38487df29ea8e380e54cd24ff3bb15f719d73cb6e233476eda4b53b7c637cd36`.

## Isolation and recovery

A separate run exercised parts of cases 6 and 7 in the
[offline test plan](../requirements/requirement-impact-tests.md). The
fixture writer changed the observations between commands. The macOS sandbox
blocked CLI network access and writes to the source copy. Source digests
matched before and after each command. History reads also worked with
writes to the store blocked.

Two processes raced to record the passing retry. One appended it. The other
reported a version conflict and requested a retry. The log held one save
and three reassessments. Tests also rejected damaged or unsupported logs
without repairing them.

The sandbox check did not count attempted connections or inspect external
delivery systems. This evidence supports `impact-5` and part of `impact-6`
in the [offline milestone](../milestones/requirement-impact.md). The owner
has yet to assess the journey.
