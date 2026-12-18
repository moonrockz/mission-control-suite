---
type: Requirement map
title: Trace the impact requirements
description: Connect the six product requirements to engineering conditions and planned checks.
owner: Suite maintainers
status: draft
---

# Trace the impact requirements

Read each row from left to right. The [engineering requirements](requirement-impact-erd.md) refine the [product requirements](requirement-impact.md). The [test plan](requirement-impact-tests.md) describes how to check them. Reuse and coverage are separate engineering concerns under impact-3.

## Relationships

| Source | Relation | Target |
| --- | --- | --- |
| [impact-eng-1](requirement-impact-erd.md) | refines | [impact-1](requirement-impact.md) |
| [impact-eng-2](requirement-impact-erd.md) | refines | [impact-2](requirement-impact.md) |
| [impact-eng-3](requirement-impact-erd.md) | refines | [impact-3](requirement-impact.md) |
| [impact-eng-4](requirement-impact-erd.md) | refines | [impact-3](requirement-impact.md) |
| [impact-eng-5](requirement-impact-erd.md) | refines | [impact-4](requirement-impact.md) |
| [impact-eng-6](requirement-impact-erd.md) | refines | [impact-5](requirement-impact.md) |
| [impact-eng-7](requirement-impact-erd.md) | refines | [impact-6](requirement-impact.md) |
| [Case 1](requirement-impact-tests.md) | verifies | [impact-eng-1](requirement-impact-erd.md) |
| [Case 2](requirement-impact-tests.md) | verifies | [impact-eng-2](requirement-impact-erd.md) |
| [Case 3](requirement-impact-tests.md) | verifies | [impact-eng-3](requirement-impact-erd.md) |
| [Case 4](requirement-impact-tests.md) | verifies | [impact-eng-4](requirement-impact-erd.md) |
| [Case 5](requirement-impact-tests.md) | verifies | [impact-eng-5](requirement-impact-erd.md) |
| [Case 6](requirement-impact-tests.md) | verifies | [impact-eng-6](requirement-impact-erd.md) |
| [Case 7](requirement-impact-tests.md) | verifies | [impact-eng-7](requirement-impact-erd.md) |

## Evidence boundary

No row claims implementation. Add a satisfaction claim only when revision-bound evidence establishes the specific behavior. The [catalog checks](../evidence/impact-065b12e.md) concern document validation.
