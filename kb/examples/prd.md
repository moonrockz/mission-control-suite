---
type: PRD
title: Adopt one artifact kind
description: Let a project owner reuse a shared term and keep local policy.
owner: Suite maintainers
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#prd
outcome: A project can require a decision owner without requiring other documents.
---

# Adopt one artifact kind

## User need

A small team wants to find who owns a decision. It has no separate requirements process.

## Requirements

### Functional requirement: catalog-1 Find an unowned decision

WHEN a project owner checks a decision without an owner, the product SHALL identify the document and the missing field.

#### Acceptance criteria

- Checking one unowned decision and one unrelated note flags only the decision and names the owner field.
- Adding the owner clears the finding without requiring a new planning document.

## OpenSpec changes

| Change | Requirement ID |
| --- | --- |
| [add-kb-validate-command](https://github.com/moonrockz/mission-control/blob/151757c25259145c658ecbf12e38d18289d04756/openspec/changes/archive/2026-12-01-add-kb-validate-command/proposal.md) | catalog-1 |

The [Required fields check](https://github.com/moonrockz/mission-control/blob/151757c25259145c658ecbf12e38d18289d04756/openspec/changes/archive/2026-12-01-add-kb-validate-command/specs/okf/rule-packs/spec.md#requirement-required-fields-check) explains how a rule detects a missing owner. This mapping records scope only.

## Traceability

Follow catalog-1 through the [requirement relationships](relationships.md) to its engineering detail, checks and evidence.

For catalog-1, compare the [owner rule at the tested revision](https://github.com/moonrockz/mission-control-suite/blob/38c552d4617f812e7d2e45b3575e0613071214d8/rules/artifacts.yaml) with [test case 2](test-plan.md) and the [observed result](../evidence/catalog-38c552d.md). The prior run covered the example bundle. Repeat the check for a new revision before claiming it applies there.
