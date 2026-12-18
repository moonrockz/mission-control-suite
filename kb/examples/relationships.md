---
type: Requirement map
title: Trace the owner check
description: Follow product intent to engineering requirements, checks and evidence.
owner: Suite maintainers
---

# Trace the owner check

Start at catalog-1. The engineering work refines that product requirement. Read each row from the source in the first column to the target in the last.

## Relationships

| Source | Relation | Target |
| --- | --- | --- |
| [catalog-4](erd.md) | refines | [catalog-1](prd.md) |
| [catalog-4](erd.md) | depends-on | [catalog-5](erd.md) |
| [Owner rule at 38c552d](../evidence/catalog-38c552d.md) | satisfies | [catalog-4](erd.md) |
| [Owner check, case 2](test-plan.md) | verifies | [catalog-1](prd.md) |
| [Disconnected check, case 1](test-plan.md) | verifies | [catalog-2](catalog-2.md) |

## Scope

The satisfaction claim concerns the specific missing-field behavior in the recorded run. The [implementation at that revision](https://github.com/moonrockz/mission-control-suite/blob/38c552d4617f812e7d2e45b3575e0613071214d8/rules/artifacts.yaml) selected ADRs and required an owner. Inspect the run before relying on the claim for a different revision.

The disconnected check illustrates a gap. A test plan covers catalog-2, but the earlier run allowed network access. There is no satisfaction claim for disconnected operation. Neither relationship records owner acceptance.
