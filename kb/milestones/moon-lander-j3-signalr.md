---
type: Milestone
title: Moon-Lander Scala Wave J3.3 SignalR compatibility
description: Verify SignalR cross-peer wire compatibility and retire temporary kyo-http WebSocket workarounds.
id: moon-lander-j3-signalr
owner: Suite maintainers
workstream: /scala-primary.md
products:
  - /products/mission-control.md
status: draft
maps_to:
  - "https://github.com/moonrockz/moon-lander-scala/milestone/3"
---

# Moon-Lander Scala Wave J3.3 SignalR compatibility

**Proposed outcome.** [`moonrockz/moon-lander-scala`](https://github.com/moonrockz/moon-lander-scala) proves cross-peer SignalR wire compatibility (`signalr-compatibility`) across JVM server/client implementations and cleans up temporary `kyo-http` WebSocket workarounds once upstream Kyo releases land.

## Conditions

- Exercise the `signalr-compatibility` peer matrix (Scala server/client against ASP.NET Core SignalR and/or MoonBit SignalR peers) and record pass/gap evidence in `PORTING.md` and `openspec/port.yaml`.
- Remove the tracked `KyoHttpTransport` workarounds (`moon-lander-scala#29`) once the upstream Kyo fixes are available and verified with the reproducer.

## Evidence to collect

Link the peer matrix run revisions, target environments, protocol traces, and `openspec/port.yaml` updates to `milestone:moon-lander-j3-signalr` in the ledger.
