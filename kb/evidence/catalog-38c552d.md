---
type: Implementation evidence
title: Local catalog checks at 38c552d and 151757c2
description: Local CLI results for pinned terms and a missing decision owner in two repository snapshots.
owner: Suite maintainers
revision: 38c552d4617f812e7d2e45b3575e0613071214d8
method: Local CLI checks on macOS
evidence_ref: https://github.com/moonrockz/mission-control-suite/tree/38c552d4617f812e7d2e45b3575e0613071214d8
limits: Local checks only. Network isolation and owner acceptance were outside the check.
---

# Local catalog checks at 38c552d and 151757c2

**Observed locally on 2026-12-18 UTC.** Used Mission Control 0.19.0 and Mission Control Tools 0.7.0 built from source. Exported the [suite](https://github.com/moonrockz/mission-control-suite/tree/38c552d4617f812e7d2e45b3575e0613071214d8) and the [consumer's Mission Control directory](https://github.com/moonrockz/mission-control/tree/151757c25259145c658ecbf12e38d18289d04756/.mission-control) from Git. The consumer snapshot is on a feature branch.

## Results

1. In both roots, `mission-control-tools standards check` reported the same digest, `e092ea9179eebe82036149f26787c26f88d4eedf8857bacb98d0a8b1d0f53600`.
2. `mission-control dictionary show` resolved the four full catalog IRIs in both roots. In the consumer, the short label PRD still resolved to the BMAD term.
3. In the suite, `mission-control kb rules test rules/artifacts.yaml` passed its one fixture. Strict validation of the 14 documents passed.
4. Removing the decision owner's field in a temporary copy produced exactly one error, `adr-owner` on `kb/decisions/catalog.md`. Restoring the file returned the error count to zero.

The checks used committed snapshots without an explicit fetch. The host network remained available. These results cover part of the [adoption milestone](../milestones/adopt.md). They do not show a disconnected run or an owner decision.
