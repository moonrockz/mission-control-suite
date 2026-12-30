---
type: Milestone
title: Moon-Lander Scala Wave J4 ecosystem slices
description: Deliver OpenRPC rollout, notebooks, plugins (+ TCK), and Sigstore (+ TCK) modules in moon-lander-scala.
id: moon-lander-j4-slices
owner: Suite maintainers
workstream: /scala-primary.md
products:
  - /products/mission-control.md
  - /products/software-factory.md
status: draft
maps_to:
  - "https://github.com/moonrockz/moon-lander-scala/milestone/4"
---

# Moon-Lander Scala Wave J4 ecosystem slices

**Proposed outcome.** All remaining independent Wave J4 capabilities in [`moonrockz/moon-lander-scala`](https://github.com/moonrockz/moon-lander-scala) are delivered as idiomatic Scala 3 + Kyo modules with TCKs, acceptance features, and documentation.

## Conditions

- Deliver `openrpc-rollout` on top of `moon-lander-openrpc` and `moon-lander-openrpc-tck`.
- Deliver `J4-notebooks` (`notebook-file-trees`, `notebook-source-conversion`, `configured-dib-codec`, `dib-source-roundtrip`).
- Deliver `J4-plugins` (`service-plugins`, `plugin-workers`, `native-plugin-abi`, `wasm-plugins`) with a reusable public TCK.
- Deliver `J4-sigstore` (`sigstore-bundle-verification`, `sigstore-identity-policy`, `sigstore-signed-timestamps`, `sigstore-trusted-root`) with a reusable public TCK and tamper/negative test suites.

## Evidence to collect

Link each archived OpenSpec change, cross-platform test/TCK run (JVM, Scala.js, Scala Native), Cucumber acceptance run, and `openspec/port.yaml` update to `milestone:moon-lander-j4-slices` in the ledger.
