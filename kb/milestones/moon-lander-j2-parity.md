---
type: Milestone
title: Moon-Lander Scala Wave J2 parity
description: Verify actor semantics (A1) and close remaining Wave J2 mediator, actor, and eventing parity gaps.
id: moon-lander-j2-parity
owner: Suite maintainers
workstream: /scala-primary.md
products:
  - /products/mission-control.md
status: draft
maps_to:
  - "https://github.com/moonrockz/moon-lander-scala/milestone/2"
---

# Moon-Lander Scala Wave J2 parity

**Proposed outcome.** In-process messaging, typed actors, and Eventing bridges in [`moonrockz/moon-lander-scala`](https://github.com/moonrockz/moon-lander-scala) establish full parity beyond slices J2.1–J2.6, including actor lifecycle semantics ([A1](../proposals/handoffs.md#a1-check-actor-semantics)).

## Conditions

- Replay a workspace identity through activation, burst, retirement, and recovery against the MoonBit host with a serialized observer, recording any semantic gap and its cost.
- Close remaining `partial` status gaps across the 11 Wave J2 capabilities in `moon-lander-scala/openspec/port.yaml` with cross-platform (JVM, Scala.js, Scala Native) and TCK evidence.

## Evidence to collect

Link the pinned `moon-lander-suite`, `moon-lander`, and `moon-lander-scala` revisions, cross-language case digests, and `A1` gap/parity report to `milestone:moon-lander-j2-parity` in the ledger.
