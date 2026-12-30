---
type: Milestone
title: Mission Control Scala P2 agents and polyglot extensions
description: Run Kyo-bounded concurrent agents and optional polyglot extension runtimes in mission-control-scala.
id: mc-scala-p2
owner: Suite maintainers
workstream: /scala-primary.md
products:
  - /products/mission-control.md
status: draft
maps_to:
  - "https://github.com/moonrockz/mission-control-scala/milestone/3"
---

# Mission Control Scala P2 agents and polyglot extensions

**Proposed outcome.** [`moonrockz/mission-control-scala`](https://github.com/moonrockz/mission-control-scala) supports bounded concurrent agent runs via Kyo and optional polyglot extension runtimes behind one host contract.

## Conditions

- Bound parallel agent jobs with Kyo, cancel an active job while unrelated jobs complete, release resources cleanly, and verify failure and shutdown under load.
- Define one host contract for invocation, permissions, limits, cancellation, and diagnostics across optional GraalWasm, GraalJS, and GraalPy runtimes, and benchmark Endive as an alternative JVM Wasm engine.

## Evidence to collect

Link load/cancellation test reports, extension guest compatibility evidence, and GraalWasm vs. Endive benchmark results to `milestone:mc-scala-p2` in the ledger.
