---
type: Design
title: Product and delivery responsibilities
description: Agreed design for connecting product outcomes, engineering work and accountable decisions.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Product and delivery responsibilities

**Agreed design.** A product suite should run its own workflows and coordinate work across products. A product owner, developer, reviewer or release manager should be able to follow the same outcome in the Delivery perspective.

## Follow one outcome

1. In the product development lifecycle (PDLC), record a need and the observable conditions for a user journey. A conversation can create a useful record without starting engineering work.
2. At handoff, identify the exact intent revision, its owner and the work that contributes to it. Allow a brief issue, a plain text specification or a framework such as OpenSpec. Add a formal document when it helps someone make or check a decision.
3. In the software development lifecycle (SDLC), link changes, artifacts and checks to the relevant conditions. If intent changes, show which work still addresses the earlier revision.
4. Return the results to the product owner. A working download can satisfy a condition. The owner decides whether the milestone is achieved. Feedback may start a new revision.

## Inspect intent separately from implementation

Use the [shared foundation for reuse](reuse.md) to trace a change in a requirement through review, verification and delivery.

Let a reader switch between proposed changes, agreed direction and implementation evidence for the same product or suite. Show which revision and method each result covers. If a requirement lacks evidence, display the gap. The score of a PRD or ERD describes the document. It cannot establish that its requirements have been delivered.

## Make responsibility explicit

Use RACI by default. For the [download journey](../milestones/download.md), a release engineer could be **Responsible** for verifying the package, a product owner **Accountable** for the outcome, a platform specialist **Consulted** on a failure and support **Informed** of availability. This is an example assignment.

A small project can let one maintainer fill multiple roles. An organization may require independent reviewers. Model alternative responsibility schemes through RDF. Check actual authority under the governing policy at the point of action. A role label or a confidence grade alone cannot authorize promotion.

## Support planning without imposing process

Let people compare combining and splitting changes, including the cost of repeated work, dependencies, review size and mandatory limits. Show generated volume separately while retaining provenance checks. Keep advisory thresholds distinct from enforcement.

A confidence assessment should expose the evidence used, missing checks, exclusions and uncertainty. Allow organization-specific measures and reports. AI can suggest a plan. The same policy checks must work without it.

## Open questions

The first confidence rubric and visualization remain open. Start live updates with filesystem observation. How the MoonBit and Scala implementations divide responsibility during migration is undecided.
