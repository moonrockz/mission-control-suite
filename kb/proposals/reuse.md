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
