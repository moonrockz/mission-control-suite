---
type: ERD
title: Resolve terms offline
description: Verify the installed vocabulary and preserve project terminology.
owner: Suite maintainers
artifact_kind: https://moonrockz.org/standards/mission-control/artifacts#erd
verification: Compare lookup results in two clean checkouts.
---

# Resolve terms offline

## Requirements

### Non-functional requirement: Offline operation

With the publisher unreachable, the CLI shall resolve all four catalog IRIs from the committed lock and snapshot in both checkouts without a network request.

### Functional requirement: Preserve the local term

When a user looks up PRD in Mission Control, the CLI shall return the existing BMAD term without ambiguity.

## Verification

Check the [product outcome](prd.md) with the [test plan](test-plan.md). Select the owner rule by local document type and check that a related term cannot satisfy a workflow contract for a different IRI.
