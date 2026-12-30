---
type: Roadmap
title: Software factory roadmap
description: A proposed path from a working download to a deliberate Stable promotion.
owner: Suite maintainers
status: draft
milestones:
  - milestone: /milestones/download.md
    confidence: medium
  - milestone: /milestones/readiness.md
    confidence: medium
  - milestone: /milestones/promote.md
    confidence: low
---

# Software factory roadmap

**Proposed order.** Confidence describes uncertainty in the plan. It says nothing about which capabilities work today. Start with the [workflow inspection](evidence/workflows-473db45b.md) for that baseline.

For the underlying task, resource and tool contracts, start with the
[factory coverage register](factory-coverage.md).

1. A Linux user [downloads and runs](milestones/download.md) an Insiders build. This is the same milestone as on the [suite roadmap](roadmap.md).
2. A reviewer [explains readiness](milestones/readiness.md) for those exact bytes, including gaps and who owns each decision.
3. A release owner [promotes the verified artifact](milestones/promote.md) and resumes an interrupted publication.

Try each journey in [Mission Control](products/mission-control.md) before extracting shared behavior into the [software factory](products/software-factory.md). Keep evidence per target in the ledger and record each owner's assessment separately.
