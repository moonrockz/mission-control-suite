---
type: Requirement map
title: Trace the factory checks
description: Follow a portable build requirement to its prerequisites and planned verification.
owner: Suite maintainers
status: draft
---

# Trace the factory checks

## Follow an example

Start at `build-4` to see who can change an installed file. Follow
`factory-11` to Case 11 for an explicit refresh and `factory-12` to
Case 12 for two builds finishing out of order.

The [product requirements](factory-prd.md) identify the intended outcomes.
The [engineering requirements](factory-erd.md) describe proposed behavior
for [portable task graphs](../designs/task-graphs.md). The [test plan](factory-tests.md)
identifies checks we still need. The [tool observations](../evidence/factory-tools.md)
motivate the checks without claiming fulfillment.

For cases 16 and 17, follow the [execution requirements](factory-execution-map.md)
from a shared test to the server it needs.

## Relationships

| Source | Relation | Target |
| --- | --- | --- |
| [factory-1](factory-erd.md) | refines | [build-1](factory-prd.md) |
| [factory-2](factory-erd.md) | refines | [build-2](factory-prd.md) |
| [factory-3](factory-erd.md) | refines | [build-2](factory-prd.md) |
| [factory-4](factory-erd.md) | refines | [build-3](factory-prd.md) |
| [factory-5](factory-erd.md) | refines | [build-6](factory-prd.md) |
| [factory-6](factory-erd.md) | refines | [build-1](factory-prd.md) |
| [factory-7](factory-erd.md) | refines | [build-1](factory-prd.md) |
| [factory-8](factory-erd.md) | refines | [build-2](factory-prd.md) |
| [factory-9](factory-erd.md) | refines | [build-3](factory-prd.md) |
| [factory-10](factory-erd.md) | refines | [build-4](factory-prd.md) |
| [factory-11](factory-erd.md) | refines | [build-4](factory-prd.md) |
| [factory-12](factory-erd.md) | refines | [build-4](factory-prd.md) |
| [factory-13](factory-erd.md) | refines | [build-4](factory-prd.md) |
| [factory-14](factory-erd.md) | refines | [build-5](factory-prd.md) |
| [factory-15](factory-erd.md) | refines | [build-5](factory-prd.md) |
| [factory-2](factory-erd.md) | depends-on | [factory-1](factory-erd.md) |
| [factory-3](factory-erd.md) | depends-on | [factory-1](factory-erd.md) |
| [factory-4](factory-erd.md) | depends-on | [factory-1](factory-erd.md) |
| [Case 1](factory-tests.md) | verifies | [factory-1](factory-erd.md) |
| [Case 2](factory-tests.md) | verifies | [factory-2](factory-erd.md) |
| [Case 3](factory-tests.md) | verifies | [factory-3](factory-erd.md) |
| [Case 4](factory-tests.md) | verifies | [factory-4](factory-erd.md) |
| [Case 5](factory-tests.md) | verifies | [factory-5](factory-erd.md) |
| [Case 6](factory-tests.md) | verifies | [factory-6](factory-erd.md) |
| [Case 7](factory-tests.md) | verifies | [factory-7](factory-erd.md) |
| [Case 8](factory-tests.md) | verifies | [factory-8](factory-erd.md) |
| [Case 9](factory-tests.md) | verifies | [factory-9](factory-erd.md) |
| [Case 10](factory-tests.md) | verifies | [factory-10](factory-erd.md) |
| [Case 11](factory-tests.md) | verifies | [factory-11](factory-erd.md) |
| [Case 12](factory-tests.md) | verifies | [factory-12](factory-erd.md) |
| [Case 13](factory-tests.md) | verifies | [factory-13](factory-erd.md) |
| [Case 14](factory-tests.md) | verifies | [factory-14](factory-erd.md) |
| [Case 15](factory-tests.md) | verifies | [factory-15](factory-erd.md) |
