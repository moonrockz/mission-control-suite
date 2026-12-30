---
type: Proposal
title: Compare task reuse with full verification
description: Proposed experiment to measure savings and detect unsafe reuse before changing required checks.
owner: Suite maintainers
status: draft
artifact_kind: https://mission-control.local/ns/artifact-kind#proposal
---

# Compare task reuse with full verification

**Proposed experiment.** No check may be skipped on the strength of this proposal.

A maintainer wants to know whether an integrated change can reuse a green PR result. Start with one Linux task and compare its predicted decision to existing checks. Use recorded cases before spending additional runner time.

## Why compare these cases?

The following examples come from the maintainers' 17 December 2026
campaign account. The linked runs identify the historical investigation.
The examples are inputs for replay. We have no measured savings from
the proposed planner yet.

| Reported experience | What the comparison must distinguish |
| --- | --- |
| Mission Control [PR 280](https://github.com/moonrockz/mission-control/pull/280) reached `100b9a4a` after queue removals. A Chromium race was fixed. Two Wasm failures did not reproduce locally. | Separate a diagnosed race from unexplained failures, timeouts and runner shutdowns. See [run 49891120831](https://github.com/moonrockz/mission-control/actions/runs/49891120831) and [run 49915874863](https://github.com/moonrockz/mission-control/actions/runs/49915874863). |
| [PR 285](https://github.com/moonrockz/mission-control/pull/285) selected broad checks for guidance and acceptance changes. In [run 50052643063](https://github.com/moonrockz/mission-control/actions/runs/50052643063) two runners stopped about five to six minutes into native tests. The third attempt passed on `44c0556`. | Neither shutdown reached the 30-minute timeout. Preserve all three attempts. The maintainer disabled the queue and landed at `963362b4`. Use direct landing as the design baseline. |
| In diagrams.mbt [PR 76](https://github.com/moonrockz/diagrams.mbt/pull/76), an npm expectation needed correction. Zig later reached its 30-minute limit during raster acceptance in [run 50055363173](https://github.com/moonrockz/diagrams.mbt/actions/runs/50055363173). The earlier run took 28m18s. | Preserve phase durations, runner allocation, progress and termination reason. A near-limit run alone cannot distinguish capacity from a regression. |
| [PR 269](https://github.com/moonrockz/mission-control/pull/269) brought back a web bundle carrying 0.18.0 after the version reached 0.19.0. [PR 270](https://github.com/moonrockz/mission-control/pull/270) corrected it. | Model the version and generated content as inputs and check the version exposed by the packaged download. |

Reproduce a decision only when the original inputs and observations
are available. If logs expired, report the missing evidence. No additional
retention infrastructure is assumed.

## Cases to compare

- A prose edit leaves all task inputs unchanged.
- A version change leaves a generated web bundle carrying the previous version.
- Main advances during verification and changes a dependency shared by two components.
- A direct push lacks PR evidence, or a producer is outside the target's trust policy.

Bind each prediction to the tested tree, task definition, inputs and policy. Retain evidence for the old tree if the target moves. Recompute against the new tree before using the result. A pre-merge check alone cannot eliminate a concurrent update. A later implementation must demonstrate an atomic merge precondition or block downstream delivery until the landed revision is verified.

## Measures and stopping condition

Compare push-to-green, ready-to-merge to landing, runner minutes by platform, and reusable passes divided by eligible task decisions. Separate queue wait, execution, runner shutdown, timeout and assertion failure. Keep unknown causes visible.

Count predicted reuses that would miss a failing check. Investigate each disagreement and stop any move toward skipping work until it is explained. Missing baseline results are inconclusive. Record the sample size and revisions alongside any estimate.

The [readiness milestone](../milestones/readiness.md) describes how a reviewer could inspect these decisions.
