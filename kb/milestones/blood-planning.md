---
type: Milestone
title: Read a local roadmap in Blood
description: A maintainer can inspect milestone order and confidence from a suite knowledge bundle offline.
id: blood-planning
owner: Mission Control Blood maintainers
workstream: /blood.md
products:
  - /products/mission-control.md
status: draft
---

# Read a local roadmap in Blood

**Proposed outcome.** A maintainer can ask where
[the next review](maintainer-plan.md) fits on the
[product](../mission-control-roadmap.md) and [Blood](../blood-roadmap.md)
plans using a local copy of this knowledge base.

## Conditions

- Read the suite's Roadmap, Milestone and Workstream documents. Preserve the author's order, optional confidence, milestone ID, owner, product and source. Accept extra metadata.
- Show `maintainer-plan` first with high confidence on the product roadmap and fourth with medium confidence on the Blood roadmap. Reorder one plan in a copy and change its confidence. The other stays unchanged.
- Report a broken link, a repeated entry and a duplicate milestone ID with locations. Never infer completion from a document's draft status or from the absence of a ledger.
- Return equivalent text and structured results without downloading another implementation or requiring a GitHub account.

## Evidence to collect

Pin the bundle revision and save expected IDs, order, confidence and source
paths alongside both outputs. Compare them with the
[planning guide](https://github.com/moonrockz/mission-control/blob/e4cf9feed3c25559a9baf072128bd142f9b2a234/docs/guides/planning.md).
Record remaining gaps in [cross-project review](maintainer-plan.md).
