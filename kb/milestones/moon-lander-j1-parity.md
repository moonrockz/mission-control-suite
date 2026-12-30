---
type: Milestone
title: Moon-Lander Scala Wave J1 parity
description: Complete Wave J1 core, diagnostics, configuration, logging, and hosting parity across JVM, Scala.js, and Scala Native.
id: moon-lander-j1-parity
owner: Suite maintainers
workstream: /scala-primary.md
products:
  - /products/mission-control.md
status: draft
maps_to:
  - "https://github.com/moonrockz/moon-lander-scala/milestone/1"
---

# Moon-Lander Scala Wave J1 parity

**Proposed outcome.** A Scala 3 and Kyo service built with [`moonrockz/moon-lander-scala`](https://github.com/moonrockz/moon-lander-scala) can run configured, observable, gracefully hosted workloads with full Wave J1 parity against the pinned [`moonrockz/moon-lander`](https://github.com/moonrockz/moon-lander) capabilities.

## Conditions

- Node.js and Scala Native file adapters (`J1.19`) pass portable rolling file writer checks alongside the JVM adapter.
- Remaining `partial` Wave J1 capabilities in `moon-lander-scala/openspec/port.yaml` (`diagnostics-*`, `configuration-*`, `browser-configuration`, `logging-sinks`, `browser-console-logging`, `object-json-properties`, `host-lifecycle`, `enclosing-host-controls`) reach recorded parity or explicit documented exclusions.
- Pinned MoonSpec cross-language J1 conformance cases pass on CI without regressions.

## Evidence to collect

Link the `moon-lander-scala` revision, `openspec/port.yaml` status snapshot, `PORTING.md` evidence tables, and CI check results to `milestone:moon-lander-j1-parity` in the ledger. Keep the milestone open until an owner records the result.
