---
type: Roadmap
title: Mission Control Blood roadmap
description: Extend the local comparison CLI to trace consumers, read plans and review verification results.
owner: Mission Control Blood maintainers
status: draft
milestones:
  - milestone: /milestones/blood-folders.md
    confidence: high
  - milestone: /milestones/consumer-impact.md
    confidence: medium
  - milestone: /milestones/blood-planning.md
    confidence: medium
  - milestone: /milestones/maintainer-plan.md
    confidence: medium
  - milestone: /milestones/blood-results.md
    confidence: medium
  - milestone: /milestones/consumer-checks.md
    confidence: low
---

# Mission Control Blood roadmap

**Proposed order.** Start with a question we have to answer when we update
our own CLI. If Moon-Lander changes how it handles a command failure, which
Mission Control behavior should we retest?

Blood brings the [product knowledge base](products/mission-control.md)
into this review. The first goal is to let a maintainer follow a check
back to the term it depends on, read its definition and find the source
in a local checkout.

## Starting point

At [51407e8](https://github.com/moonrockz/mission-control-blood/tree/51407e8d64cbaaf2d0e6714c90261933372be135),
the CLI uses Moon-Lander Blood 0.8.0 and compares two terms in one
workspace. The [Harbor Desk CI run on 03bfb10](https://github.com/moonrockz/mission-control-blood/actions/runs/53215780258/job/164794750835)
checked the shared pilot review and the human-only promise. That exercise
uses declared relationships. It leaves compatibility with a new host open.

## Delivery order

Each row pairs an implementation milestone with a separate
[product outcome](mission-control-roadmap.md) to demonstrate. The two
roadmaps share the product milestone itself.

| Build in Blood | Then demonstrate with a maintainer |
| --- | --- |
| 1. [Compare selected folders](milestones/blood-folders.md) offline. Keep source locations and stable identifiers across checkouts. | 2. [Trace affected consumers](milestones/consumer-impact.md) from a Moonrockz host change, then repeat with a Morphir IR change. |
| 3. [Read roadmap documents](milestones/blood-planning.md) in the local CLI. Use these two plans as the fixture. | 4. [Choose the next review](milestones/maintainer-plan.md) across projects while keeping each project's work and authority separate. |
| 5. [Read saved check results](milestones/blood-results.md) for an exact revision pair. Start with a local file. | 6. [Review consumer checks](milestones/consumer-checks.md) for the Eleven19 plug-in and host, including a failed attempt and a missing combination. |

## First experiment

Use two scratch folders. Model the host's failure list and completion
reason in one. In the other, describe how the
[CLI handles those values](https://github.com/moonrockz/mission-control-blood/blob/51407e8d64cbaaf2d0e6714c90261933372be135/main.blood).

- The diagnostic check depends on the failure list.
- The JSON output check depends on successful completion.
- The upgrade review depends on both checks.

Starting at the review, follow the JSON check back to the host's definition
of successful completion. Verify that the CLI identifies the defining file
and line in the host folder, even if the consumer uses the same label for
a different concept.

Both paths should reach the review. Add a dependency from the JSON check
to the failure list. Only that check should become newly shared. Repeat
the original [Harbor Desk comparison](examples/harbor-desk.md) unchanged.

Alongside these milestones, Blood takes on the
[recovery requirement](requirements/instance-recovery.md) for its CLI and local
session. A person who rebuilds while a session is open should see why the page
and the program disagree.

Follow the [Blood workstream](blood.md) for ownership and evidence. The
confidence values express planning uncertainty. The broader product work on
saved alternatives and adoption decisions remains open beyond this sequence.
