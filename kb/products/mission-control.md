---
type: Product
title: Mission Control
description: Connect product knowledge to the work and evidence behind it.
suite: /suite.md
owner: Suite maintainers
---

# Mission Control

## Charter

### Why it exists

A team can inspect a decision, see which delivery conditions it affects and find who can act. Mission Control is also the workspace we use to plan this suite.

### Who it serves

People planning a product, delivering a change or checking the evidence behind it.

### What it does not do

A displayed assessment cannot grant approval on behalf of a decision maker.

## One product across implementations

[Mission Control](https://moonrockz.github.io/mission-control#mission-control)
includes both the [MoonBit implementation](https://github.com/moonrockz/mission-control)
and the [Scala implementation](https://github.com/moonrockz/mission-control-scala).
Use the product name for shared journeys and requirements. Name the implementation
and revision when describing what works today. A verified capability in one
implementation leaves its status in the other open.

The [suite](../suite.md) also includes [auto-mate](software-factory.md).
Our plan is for Mission Control to host automations and contribute its own tasks.

## Product direction

Let a team [create and track work locally](../designs/local-work-search.md)
without an external tracker. Connect work items and knowledge base documents
to [spec-driven development frameworks](../designs/lifecycle.md#choose-how-to-describe-the-work)
when the team chooses one. Both remain usable without a framework.

Offer [impact analysis](../designs/impact.md) across products so people can explore a proposed change and check its actual effects without setting up a software factory.

Support a shared product vocabulary and let teams inspect [responsibilities across the lifecycle](../designs/lifecycle.md). The split between MoonBit and Scala remains open. See the [local catalog checks](../evidence/catalog-38c552d.md) for the specific CLI behavior tested.
