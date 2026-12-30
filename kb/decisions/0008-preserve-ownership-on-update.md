---
type: ADR
title: Preserve ownership on update
description: Let a developer refresh an ejected binary or merge upstream changes into a user-owned workflow.
owner: Suite maintainers
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
status: stable
decision-status: accepted
date: 2026-12-29
decision-makers: [Suite maintainers]
---

# Preserve ownership on update

## Context and Problem Statement

A developer ejects a workflow to customize it. Another repeatedly copies
the latest working executable into a local installation. Who should
control those files after the next explicit update?

> A developer who selects **Replace this binary** authorizes a single
> write. Future builds still need permission to update that copy.

## Decision Drivers

- Allow deliberate refresh without automatic takeover.
- Retain origin and enough context to explain local conflicts.

## Considered Options

- Keep ownership separate from synchronization
- Detach permanently on ejection
- Require adoption before every update

## Decision Outcome

We chose option "Keep ownership separate from synchronization", because a user can authorize a merge or replacement while retaining control of the destination.

We rejected option "Detach permanently on ejection", because users would lose the normal way to merge or refresh from the original provider.

We rejected option "Require adoption before every update", because one requested refresh should not change who manages subsequent writes.

### Consequences

- Good, because one build can supply several destinations with independent owners.
- Bad, because lost comparison bases require explicit conflict handling.

### Confirmation

Try [cases 11 and 12](../requirements/factory-tests.md) with a changed
workflow, an outdated binary and a late build. Confirm ownership after
each operation.

## Pros and Cons of the Options

### Keep ownership separate from synchronization

- Good, because the same binding can represent manual updates and opt-in watches.
- Bad, because a provider must track the destination baseline and protect concurrent edits.

### Detach permanently on ejection

- Good, because a detached copy is simple to reason about.
- Bad, because reconstructing the upstream comparison later can be costly.

### Require adoption before every update

- Good, because providers could use a single managed installation path.
- Bad, because manual users would have to surrender control to obtain an update.

## More Information

### Decision Confidence

High, because both journeys require it. Provider-specific conflict handling still needs testing.

### Assumptions

- The binding can preserve origin independently of whether old bytes remain available.

### Reconsideration Triggers

- If a provider cannot preserve owner intent across a restart, then factory maintainers should disable automatic refresh for that provider and review the binding.

### References

[Resource reconciliation](../designs/resource-bindings.md) and [package design](../designs/factory-packages.md).
