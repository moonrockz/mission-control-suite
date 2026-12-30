---
type: ADR
title: Scope reuse to task inputs
description: Keep execution history tied to a snapshot while checking artifacts and evidence on their own merits.
owner: Suite maintainers
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
status: stable
decision-status: accepted
date: 2026-12-29
decision-makers: [Suite maintainers]
---

# Scope reuse to task inputs

## Context and Problem Statement

A documentation edit advances main. Another change bumps a version that
must appear in a generated bundle. Both create new snapshots. A single
revision comparison cannot tell the maintainer which work to repeat.

## Decision Drivers

- Avoid needless rebuilds and scarce runner work.
- Prevent stale evidence from qualifying changed products.

## Considered Options

- Compare task inputs within identified snapshots
- Require the same workspace snapshot for every hit

## Decision Outcome

We chose option "Compare task inputs within identified snapshots", because it preserves history while distinguishing a changed dependency from an unrelated edit.

We rejected option "Require the same workspace snapshot for every hit", because unrelated edits would invalidate otherwise usable outputs and evidence.

### Consequences

- Good, because contributors can inspect which dependency caused an invalidation.
- Bad, because unstable reads and incomplete observation can require broader verification.

### Confirmation

Run the [shadow comparison](../proposals/reuse.md) and
[case 8](../requirements/factory-tests.md). Preserve the full result
until the comparison demonstrates safe reuse.

## Pros and Cons of the Options

### Compare task inputs within identified snapshots

- Good, because a test change can leave an artifact eligible for fresh qualification.
- Bad, because the planner must explain unknown inputs and version its equivalence rules.

### Require the same workspace snapshot for every hit

- Good, because equality is straightforward to explain.
- Bad, because repeated verification becomes expensive in shared workspaces.

## More Information

### Decision Confidence

Medium, because the tool probes show comparable bytes, while cross-runner equivalence and hidden inputs require further checks.

### Assumptions

- The factory can identify ambiguity and widen verification when necessary.

### Reconsideration Triggers

- If a predicted hit hides a failed check, then factory maintainers should stop skipping that class of work and revisit its input boundary.

### References

[Snapshot design](../designs/snapshot-reuse.md), [tool observations](../evidence/factory-tools.md) and [release identity](../designs/release-identity.md).
