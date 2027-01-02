---
type: Product Suite
title: Mission Control Suite
description: The shared home for product decisions, terms and delivery outcomes.
products: [/products/mission-control.md, /products/software-factory.md]
owner: Suite maintainers
---

# Mission Control Suite

## Charter

### Why it exists

Help a team follow a user need from a product decision to a working delivery. Keep the shared meaning and the outcome here. Product repositories own their implementation, checks and release evidence.

- [Mission Control](products/mission-control.md#one-product-across-implementations) connects planning and delivery across its MoonBit, Scala and Blood implementations.
- [auto-mate](products/software-factory.md) is the automation product behind the planned software factory.

### Who it serves

Product owners, contributors, reviewers and release teams working across repositories.

### What it does not do

The suite records common decisions. It leaves implementation and release authority with the responsible projects.

## How we work

Capture the need, decision, reason and open questions as they emerge. A conversation can change intent without starting implementation. Link a short note to its journey. Expand it into a formal artifact only when a decision or handoff needs more detail.

Keep proposals, designs, decisions and implementation evidence in [separate records](index.md). Accepting an approach does not establish that it shipped. When the implementation changes, preserve the earlier result and add a dated check for the new revision. A missing check means the behavior is unknown.

Start with [one journey](journeys/adopt.md) and its [milestone](milestones/adopt.md). A small fix can use an issue and one check. When several products contribute, link their work to the same milestone and leave the evidence with its producer.

Use the [roadmap](roadmap.md) for intended outcomes and the ledger for observations and owner decisions. A passing document check alone cannot make a decision.
