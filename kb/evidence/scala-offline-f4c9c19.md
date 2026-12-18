---
type: Implementation evidence
title: Check the offline Account journey
description: The staged CLI kept a missing result, a failure and an unconfirmed pass visible alongside four resolved scope links.
owner: Suite maintainers
revision: f4c9c19a48a6b464ea17f51dea513530478f720d
method: Clean local build and staged CLI on macOS using JDK 25, Scala 3.9.0 and sbt 2.1.2.
evidence_ref: src/test/scala/moonrockz/missioncontrol/PlanningTest.scala
limits: Fictional workspace and declared inputs. No external identity checks, overall grade, network attempt count, external delivery audit or owner acceptance.
---

# Check the offline Account journey

The [offline milestone](../milestones/requirement-impact.md) is open for
owner review. A fresh build at the recorded Scala revision passed 49 tests,
including a wrapper for four Cucumber scenarios. The Laika site built.
Separate JVM processes exercised the staged CLI with network access blocked.

## Trace the scorecards

The rubric `https://moonrockz.github.io/mission-control/rubrics/requirement-impact/0.1.0`
checked explicit dependency paths to a defined scope. All four checks
had such a path. A separate trial pointing the reader rule at the bank
account left three of four resolved. This check cannot judge the author's
intended meaning.

| Publishing inputs | Observed | Passed | Confirmed applicable | Combined assessment |
| --- | --- | --- | --- | --- |
| Editor pass only | 1 of 2 | 1 | 1 | Missing import result |
| Editor result hidden | 0 of 2 | 0 | 0 | Both results missing |
| Editor restored, import failed | 2 of 2 | 1 | 1 | Failed check and unconfirmed applicability |
| Import retry passed | 2 of 2 | 2 | 1 | Applicability still unconfirmed |

The import attempts supplied an outcome, revision and reference. The
example supplied no producer policy or input records for them. Both
observations remained visible. Neither satisfied the evidence rules.
The combined assessment listed these gaps without averaging the cards.

A separate Scala test exercised the [shared deduction example](../designs/rubrics.md#choose-the-largest-weighted-penalty).
The same finding ID across all three contributions selected five points
once in every ordering, leaving 95. With independent IDs the contributions
totalled 9.5, leaving 90.5. The test supplied the identities. It did not
identify duplicates automatically or assign weights to the Account cards.

## Check each condition

| Condition | Observed behavior and supporting record |
| --- | --- |
| impact-1 | Reversing the inputs reversed the [two forecasts](scala-planning-4b3a962.md). Editing one assumption left the other forecast intact. |
| impact-2 | The shared rule conflicted with reading and drafting. Publication alone preserved both. The bank account stayed outside the original trace. A cycle terminated. |
| impact-3 | A changed definition and a change in [accepted producer](scala-applicability-7c5f307.md) each required another drafting review. The text check still applied. The counts above came from the baseline findings. |
| impact-4 | The [gap inspection](scala-gap-42a5e8b.md) showed all four assignments, their sources and a vacancy. A newer pass left version 1 and its selection intact. |
| impact-5 | The [saved history](scala-history-775771b.md) retained the original gap, failure, retry and withdrawn evidence. Two concurrent writers produced one retry record. The stale writer received a conflict. |
| impact-6 | The sandbox denied network access and source writes. Source digests matched before and after each command. Only explicit save and reassessment appended planning events. Cost stayed unknown. |

## Repeat the exercise

Run `sbt "testFull;stage;laikaSite"` at the recorded revision. Dependency
resolution may require network access. Use the staged JAR, its adjacent
libraries and a disposable copy of `examples/account`. Follow
`docs/planning.md` and the [test plan](../requirements/requirement-impact-tests.md).
Fixture edits happen between CLI calls. Whitespace affects workspace digests.

The initial workspace digest was
`sha256:f00e204b4c800a40c013a8451018a5fa6bf75f1e8b0f9a9e2a71b4129c40137e`.
For the scorecard run the fixture writer appended a blank line and one
Turtle statement with a final newline to the original publishing graph.

```turtle
demo:import mc:outcome "failed" ; mc:revision "sample-2" ; mc:evidence demo:failure .
```

- Failure produced `sha256:aba2e9c87201f50af666ed6e73c7cc5d7b41f2955d74bc9c6906f41c2fa6910a`.
- Replacing `failed` with `passed` and `demo:failure` with `demo:retry` produced `sha256:0836e3f55bcd1af56a2d9faaa119e5792dcd72c1c768ef17be49184d14d0c27b`.

The sandbox exercise did not measure attempted network connections or
query external delivery systems. The [owner's return check](../requirements/requirement-impact-tests.md#return-check)
and decision remain outstanding.
