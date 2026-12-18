---
type: Milestone
title: Adopt one rule offline
description: A project owner can reuse one shared document kind and test its rule offline.
id: adopt-one-rule
owner: Suite maintainers
workstream: /delivery.md
---

# Adopt one rule offline

## Conditions

- At the start of the [journey](../journeys/adopt.md), the suite and Mission Control resolve the same four IRIs from the same digest without contacting the publisher.
- A decision without an owner produces an error. Adding the owner clears it. Other document types do not trigger the owner rule.
- The owner can distinguish the presence of a test plan from the result of executing it.

## Evidence to collect

See [local catalog results](../evidence/catalog-38c552d.md) for partial evidence. Use the [test plan](../examples/test-plan.md). Link the suite revision, consuming revision, catalog digest and results for each condition to `milestone:adopt-one-rule`. Keep failed attempts and retries. The suite owner records the outcome after checking each condition.
