---
type: Product
title: Software factory
description: Plan and verify delivery across projects and execution environments.
suite: /suite.md
owner: Suite maintainers
---

# Software factory

## Charter

### Why it exists

A contributor can explain why a check runs, what evidence still applies and which steps require a decision. An OSS project should be able to start from its existing build tasks.

### Who it serves

Teams using local builds, hosted CI or an existing enterprise pipeline.

### What it does not do

It does not require a specific planning framework or take control of an external pipeline.

## Product direction

Start in Mission Control and test a second use case before extracting shared behavior. The [architecture design](../designs/factory.md) describes the intended core. The [factory roadmap](../factory-roadmap.md) proposes how to demonstrate it. For the existing workflow definitions, see the [source inspection](../evidence/workflows-473db45b.md).
