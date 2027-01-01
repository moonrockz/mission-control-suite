---
type: Milestone
title: Inspect saved compatibility results in Blood
description: A maintainer can review a saved check alongside a dependency path without rerunning it.
id: blood-results
owner: Mission Control Blood maintainers
workstream: /blood.md
products:
  - /products/mission-control.md
status: draft
---

# Inspect saved compatibility results in Blood

**Proposed outcome.** A maintainer can inspect an Eleven19 plug-in and
host combination from saved files on a machine without either build tool.

## Conditions

- Associate a saved result with a declared dependency using stable identifiers. Show the producer, consumer, revisions, artifact digest, command, environment and source of the observation.
- Start with a local fixture. Compare it with a saved auto-mate result for the same check when available. Document supported fields and any translation or omissions.
- A mismatched digest, missing result and failed check give distinct explanations. A passing retry keeps the failure visible. An unsupported record format produces a diagnostic.
- Read files without executing commands from them, contacting a service, changing the ledger or publishing a decision.

## Evidence to collect

Pin the result samples and capture the CLI output for each case, including
a fixture with a different digest. Label simulated observations explicitly.
Use a real run to assess [consumer checks](consumer-checks.md).
