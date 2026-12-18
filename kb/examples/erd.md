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

For the [product outcome](prd.md), resolve the four full identifiers using the committed lock and snapshot. The lookup must work with the publisher unavailable. The existing BMAD PRD lookup in Mission Control must remain unambiguous.

The project selects a rule by its local document type. A workflow selects an artifact by its exact IRI. A related term must not satisfy that contract. Check these boundaries with the [test plan](test-plan.md).
