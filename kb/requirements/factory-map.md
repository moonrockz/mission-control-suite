---
type: Requirement map
title: Trace the factory checks
description: Follow a portable build requirement to its prerequisites and planned verification.
owner: Suite maintainers
status: draft
---

# Trace the factory checks

The [engineering requirements](factory-erd.md) describe proposed behavior
for [portable task graphs](../designs/task-graphs.md). The [test plan](factory-tests.md)
identifies checks we still need. The [tool observations](../evidence/factory-tools.md)
motivate the checks without claiming fulfillment.

## Relationships

| Source | Relation | Target |
| --- | --- | --- |
| [factory-2](factory-erd.md) | depends-on | [factory-1](factory-erd.md) |
| [factory-3](factory-erd.md) | depends-on | [factory-1](factory-erd.md) |
| [factory-4](factory-erd.md) | depends-on | [factory-1](factory-erd.md) |
| [Case 1](factory-tests.md) | verifies | [factory-1](factory-erd.md) |
| [Case 2](factory-tests.md) | verifies | [factory-2](factory-erd.md) |
| [Case 3](factory-tests.md) | verifies | [factory-3](factory-erd.md) |
| [Case 4](factory-tests.md) | verifies | [factory-4](factory-erd.md) |
| [Case 5](factory-tests.md) | verifies | [factory-5](factory-erd.md) |
