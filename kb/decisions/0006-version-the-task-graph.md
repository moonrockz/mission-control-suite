---
type: ADR
title: Version the portable task graph
description: Give different authors, planners and readers one inspectable description of work.
owner: Suite maintainers
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
status: stable
decision-status: accepted
date: 2026-12-29
decision-makers: [Suite maintainers]
---

# Version the portable task graph

## Context and Problem Statement

A team can author a build in Scala and run its checks in a fixed Jenkins
pipeline. Mission Control still needs to explain the same dependencies
without loading that build. What should cross the boundary?

## Decision Drivers

- Preserve typed outputs, discovery and policy constraints.
- Support local inspection, MoonBit scripts and independently developed SDKs.

## Considered Options

- Version the portable task graph
- Share Scala task objects
- Exchange command lines alone

## Decision Outcome

We chose option "Version the portable task graph", because a reader can interpret the same dependencies and reject unsupported semantics without invoking an authoring runtime.

We rejected option "Share Scala task objects", because portable consumers cannot rely on JVM classes or arbitrary closures.

We rejected option "Exchange command lines alone", because arguments lose the distinction between consumed data and required verification.

### Consequences

- Good, because Scala and MoonBit examples can drive one conformance suite.
- Bad, because dynamic expansion needs its own history and validation.

### Confirmation

Try [case 6](../requirements/factory-tests.md) with two authoring styles
and an unsupported version. The [Kyo experiment](../evidence/factory-probes.md)
covers only declaration order.

## Pros and Cons of the Options

### Version the portable task graph

- Good, because portable references make prerequisite and impact queries possible offline.
- Bad, because adapters must preserve identity, types and version compatibility.

### Share Scala task objects

- Good, because authors retain the full Scala type system.
- Bad, because running an unfamiliar build to inspect it grants unnecessary authority.

### Exchange command lines alone

- Good, because existing scripts can participate immediately.
- Bad, because a consumer must guess outputs and authority requirements.

## More Information

### Decision Confidence

Medium, because the reference experiment preserved graph edges, but no independent SDK has round-tripped the full contract.

### Assumptions

- Language-specific behavior can stay behind identified handlers.

### Reconsideration Triggers

- If an independent consumer must load arbitrary author code to recover edges, then suite maintainers should revisit the representation and extension boundary.

### References

[Task model](../designs/task-model.md) and [portable selection](../designs/task-selection.md).
