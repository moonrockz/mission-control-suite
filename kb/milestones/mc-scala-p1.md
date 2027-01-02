---
type: Milestone
title: Mission Control Scala P1 core journeys
description: Deliver Scala mission-control-tools validation, project CLI, and headless JVM server on Moon-Lander Scala.
id: mc-scala-p1
owner: Suite maintainers
workstream: /scala-primary.md
products:
  - /products/mission-control.md
  - /products/software-factory.md
status: draft
maps_to:
  - "https://github.com/moonrockz/mission-control-scala/milestone/1"
---

# Mission Control Scala P1 core journeys

**Proposed outcome.** An enterprise team on an approved JVM can validate a repository, manage registered projects, and run the headless Mission Control server using [`moonrockz/mission-control-scala`](https://github.com/moonrockz/mission-control-scala) and [`moonrockz/moon-lander-scala`](https://github.com/moonrockz/moon-lander-scala).

## Conditions

- **`mission-control-tools` validation:** Check OpenSpec and factory bundles, `port status`, and changed locks, matching diagnostics, output, and exit codes against the pinned MoonBit reference.
- **`mission-control` project CLI:** Register a project, list it, validate its knowledge bundle, report an invalid document, and preserve state across invocations.
- **Headless JVM server:** Start headlessly on `moon-lander-scala`, connect the CLI, enforce allowed and denied project operations, handle concurrent requests, stop gracefully, and restart with state intact.
- **Recovery after an upgrade:** From its first release, the server reports its implementation, build and active work and can stop only when idle. A later CLI meets every [recovery requirement](../requirements/instance-recovery.md) against it and leaves a MoonBit service and all user data unchanged.

## Evidence to collect

Link pinned upstream reference captures, clean-JVM command transcripts, Cucumber-Scala journeys, and per-command switchover checks to `milestone:mc-scala-p1` in the ledger.
