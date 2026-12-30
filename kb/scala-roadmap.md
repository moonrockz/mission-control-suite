---
type: Roadmap
title: Scala Primary roadmap
description: Ordered milestones for the Scala 3 + Kyo port of Moon-Lander, Rego, Eventing, and Mission Control.
owner: Suite maintainers
status: draft
milestones:
  - milestone: /milestones/moon-lander-j1-parity.md
    confidence: high
  - milestone: /milestones/moon-lander-j2-parity.md
    confidence: high
  - milestone: /milestones/moon-lander-j3-signalr.md
    confidence: medium
  - milestone: /milestones/moon-lander-j4-slices.md
    confidence: medium
  - milestone: /milestones/rego-scala.md
    confidence: medium
  - milestone: /milestones/requirement-impact.md
    confidence: medium
  - milestone: /milestones/mc-scala-p1.md
    confidence: medium
  - milestone: /milestones/mc-scala-p2.md
    confidence: low
  - milestone: /milestones/factory-conformance.md
    confidence: medium
  - milestone: /milestones/eventing-scala-hardening.md
    confidence: high
---

# Scala Primary roadmap

**Proposed order.** This roadmap groups the milestones for the [Scala Primary](scala-primary.md) workstream and maps each milestone to its corresponding GitHub milestone via `maps_to` so Mission Control **Delivery → Roadmaps / Milestones** counts linked issues and pull requests automatically.

Confidence reflects uncertainty in the plan and makes no claim about what has shipped. Check each repository's pinned evidence and the workflow ledger for verified results and owner decisions.

## Milestone groups

1. **Moon-Lander Scala framework waves:** [Wave J1 parity](milestones/moon-lander-j1-parity.md), [Wave J2 parity](milestones/moon-lander-j2-parity.md), [Wave J3.3 SignalR compatibility](milestones/moon-lander-j3-signalr.md), and [Wave J4 ecosystem slices](milestones/moon-lander-j4-slices.md).
2. **Pure-Scala policy engine:** [OPA Rego engine for Scala](milestones/rego-scala.md) (`RE1`–`RE3` per [ADR 0004](decisions/0004-extract-rego-and-port-it-to-scala.md)).
3. **Mission Control Scala product journeys:** [requirement impact and live workspaces](milestones/requirement-impact.md), [P1 repo tools, project CLI, and headless JVM server](milestones/mc-scala-p1.md), and [P2 concurrent agents and polyglot extensions](milestones/mc-scala-p2.md).
4. **Shared foundations and software factory:** [software factory and TCK automation](milestones/factory-conformance.md) and [Eventing Scala parity and release hardening](milestones/eventing-scala-hardening.md).
