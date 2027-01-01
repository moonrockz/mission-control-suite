---
type: Milestone
title: Track adoption by consumer
description: Project owners can adopt, defer or reverse the same change independently.
id: consumer-adoption
owner: Suite maintainers
workstream: /delivery.md
products:
  - /products/mission-control.md
status: draft
---

# Track adoption by consumer

**Proposed outcome.** After an upstream release, a maintainer can explain
why one Morphir reader supports a new format while another still targets
the earlier version.

## Conditions

- Show the published revision, the revision each consumer selected and the last observed revision in use. Keep missing observations explicit.
- Link the [compatibility evidence](consumer-checks.md) and a decision for each consumer. One owner accepts and another defers with a reason and a condition for reconsideration.
- Revert one consumer to the prior version. Preserve its first decision, record the reversal and leave the other consumer's pin and local edits untouched.
- Share a summary that respects each project's [publication policy](../designs/promotion.md). A shared maintainer role grants no automatic approval in another project.

## Evidence to collect

Compare the two consumer snapshots before and after the reversal. Link the
owner, reason, revision and date of each decision to the relevant evidence.
Check the shared summary for private material.
