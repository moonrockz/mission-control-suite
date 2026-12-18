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

## Scope

Try guidance in Mission Control first. Its software factory owns the first version of the milestone guidance. Extract shared behavior after a second use case tests it. The suite's general factory is planned.

The intended core is an embeddable Scala library using Moon-Lander, with event-sourced history and RDF vocabulary. Existing tools and build languages remain usable. GitHub Actions and Jenkins can supply execution and evidence. A fixed enterprise pipeline may own scheduling and decisions. Record that authority explicitly.

Use the factory to build itself and Mission Control to track the results. No hosted scheduler or external retention service is required for this first journey.
