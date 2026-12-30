---
type: Workstream
title: Scala Primary
description: Deliver the Moonrockz Scala 3 and Kyo ecosystem port and emerging Scala-first Mission Control capabilities.
id: scala-primary
owner: Suite maintainers
products:
  - /products/mission-control.md
  - /products/software-factory.md
---

# Scala Primary

Coordinates the Scala 3, sbt 2, and Kyo workstreams across [`moonrockz/moon-lander-scala`](https://github.com/moonrockz/moon-lander-scala), [`moonrockz/mission-control-scala`](https://github.com/moonrockz/mission-control-scala), `moonrockz/rego-scala` (planned per [ADR 0004](decisions/0004-extract-rego-and-port-it-to-scala.md)), [`moonrockz/eventing-scala`](https://github.com/moonrockz/eventing-scala), [`moonrockz/rdf-scala`](https://github.com/moonrockz/rdf-scala), and [`moonrockz/mission-control-suite`](https://github.com/moonrockz/mission-control-suite).

Follow the [Scala Primary roadmap](scala-roadmap.md) for the intended milestone order and the [Moonbase Scala port roadmap](https://github.com/moonrockz/moonbase/blob/main/kb/plans/scala-ports.md) for enterprise JVM delivery rules.

## How planning and live tracking connect

- **Targets and structure live here in the KB:** this workstream, the [Scala Primary roadmap](scala-roadmap.md), and each `type: Milestone` document declare verifiable conditions and link external GitHub milestones via `maps_to`.
- **Live board state and delivery evidence live in the ledger:** track individual issues and link their [Mission Control - Scala Primary](https://github.com/orgs/moonrockz/projects/1) board `Status` observations (`Intake`, `Explore`, `Refine`, `Ready`, `Deliver`, `Release`, `Improve`, `Done`) with `mission-control work project link`. Board status and closed issues never reach a milestone until an owner records the result.
