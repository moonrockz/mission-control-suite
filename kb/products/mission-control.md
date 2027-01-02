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

Mission Control is the suite's **knowledge, planning and decision layer**.
Teams use it to define product terms, connect requirements to their sources
and preserve the reasoning behind decisions. A maintainer can start with a
question, find what the team already knows and see who can act.

We use Mission Control to [share knowledge across projects](../designs/promotion.md)
and plan this suite.

### Who it serves

People planning a product, delivering a change or checking the evidence behind it.

### What it does not do

A displayed assessment cannot grant approval on behalf of a decision maker.

## One product across implementations

[Mission Control](https://moonrockz.github.io/mission-control#mission-control)
includes [MoonBit](https://github.com/moonrockz/mission-control),
[Scala](https://github.com/moonrockz/mission-control-scala) and
[Blood](https://github.com/moonrockz/mission-control-blood) implementations.
Use the product name for shared journeys and requirements. Name the implementation
and revision when describing what works today. A verified capability in one
implementation leaves its status in the others open.

The [suite](../suite.md) also includes [auto-mate](software-factory.md).
Our plan is for Mission Control to host automations and contribute its own tasks.

## Shared commands across interfaces

Every Mission Control implementation must give each product operation
[one shared command contract and a tool registry entry](../requirements/command-contracts.md).
People must be able to discover and run the same operation in the CLI
and UI with the same permissions, results and effects. Track gaps against
the [parity checks](../requirements/command-contracts-tests.md) for each build.

## Recovery after an upgrade

A person can [find out why Mission Control is stuck and repair it safely](../requirements/instance-recovery.md)
in every implementation. Diagnosis changes nothing. Repair never interrupts
active work and never touches user data. An implementation with no
background service needs only the diagnosis.

## Product direction

Follow the [product roadmap](../mission-control-roadmap.md) to see how a
maintainer could plan work across ecosystems. The [Blood](../blood-roadmap.md)
and [Scala Primary](../scala-roadmap.md) roadmaps show where each
implementation contributes.

Let a team [create and track work locally](../designs/local-work-search.md)
without an external tracker. Connect work items and knowledge base documents
to [spec-driven development frameworks](../designs/lifecycle.md#choose-how-to-describe-the-work)
when the team chooses one. Both remain usable without a framework.

Offer [impact analysis](../designs/impact.md) across products so people can explore a proposed change and check its actual effects without setting up a software factory.

Support a shared product vocabulary and let teams inspect [responsibilities across the lifecycle](../designs/lifecycle.md). How the implementations divide responsibilities remains open. See the [local catalog checks](../evidence/catalog-38c552d.md) for the specific CLI behavior tested.
