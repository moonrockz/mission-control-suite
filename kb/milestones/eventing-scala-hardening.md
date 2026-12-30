---
type: Milestone
title: Eventing Scala parity and release hardening
description: Harden Maven Central sbt-release publishing, resolve Scala Native PostgreSQL connectivity on macOS, and verify E1 Eventing parity.
id: eventing-scala-hardening
owner: Suite maintainers
workstream: /scala-primary.md
products:
  - /products/mission-control.md
status: draft
maps_to:
  - "https://github.com/moonrockz/eventing-scala/milestone/1"
---

# Eventing Scala parity and release hardening

**Proposed outcome.** [`moonrockz/eventing-scala`](https://github.com/moonrockz/eventing-scala) provides verified Eventing parity ([E1](../proposals/handoffs.md#e1-verify-eventing-parity)), reliable Scala Native PostgreSQL support on macOS, and fail-fast `sbt-release` Maven Central publication.

## Conditions

- Move Maven Central publication to `sbt-release` once upstream fail-fast support ships (`eventing-scala#18`).
- Resolve `eventing-postgres` live PostgreSQL connectivity on macOS Scala Native (`eventing-scala#19`).
- Produce a reproducible `E1` parity report comparing `eventing-scala` against pinned MoonBit `eventing` for replay, expected revision rejection, duplicate delivery, and cancellation.

## Evidence to collect

Link release workflow tests, macOS Native integration logs, and the `E1` parity report to `milestone:eventing-scala-hardening` in the ledger.
