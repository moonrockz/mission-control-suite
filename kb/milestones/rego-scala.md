---
type: Milestone
title: Pure-Scala OPA Rego engine (RE1–RE3)
description: Establish MoonBit Rego conformance cases, extract rego.mbt, and deliver a clean-JVM moonrockz/rego-scala engine integrated with mission-control-scala.
id: rego-scala
owner: Suite maintainers
workstream: /scala-primary.md
products:
  - /products/mission-control.md
  - /products/software-factory.md
status: draft
maps_to:
  - "https://github.com/moonrockz/mission-control-suite/milestone/1"
---

# Pure-Scala OPA Rego engine (RE1–RE3)

**Proposed outcome.** Per [ADR 0004](../decisions/0004-extract-rego-and-port-it-to-scala.md) and the [shared policy contract](../designs/policy-contracts.md), `moonrockz/rego-scala` evaluates shared Rego policies on an approved JVM without MoonBit-built binaries, Wasm engines, or remote evaluators.

## Conditions

- **RE1:** Pin [`moonrockz/mission-control`](https://github.com/moonrockz/mission-control) `pkgs/rego` and export offline portable conformance cases covering the missing-owner ADR check (`data.okf.decisions.deny`), repair, invalid syntax, unsupported operations, and step-budget exhaustion.
- **RE2:** Extract `moonrockz/rego.mbt` preserving the `moonrockz/rego` module identity with independent dependency resolution and verified OPA Wasm ABI 1.3 tests.
- **RE3:** Bootstrap `moonrockz/rego-scala` (Scala 3, sbt 2, Kyo, `kyo-test`, Cucumber-Scala), match the pinned RE1 cases on a clean JVM while distinguishing empty results, undefined decisions, and evaluation failures, and integrate one standalone metadata export in [`moonrockz/mission-control-scala`](https://github.com/moonrockz/mission-control-scala).

## Evidence to collect

Link case IDs, fixture digests, MoonBit and Scala revisions, clean-JVM run logs, and explicit unsupported-capability lists to `milestone:rego-scala` in the ledger.
