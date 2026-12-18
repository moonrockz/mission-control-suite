---
type: ERD
title: Resolve terms offline
description: Verify the installed vocabulary and preserve project terminology.
owner: Suite maintainers
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#erd
verification: Compare lookup results in two clean checkouts.
---

# Resolve terms offline

## Requirements

| ID | Type | Requirement |
| --- | --- | --- |
| catalog-2 | Non-functional | [Resolve terms offline](catalog-2.md) |
| catalog-3 | Functional | When a user looks up PRD in Mission Control, the CLI shall return the existing BMAD term without ambiguity. |
| catalog-4 | Functional | When a decision has no owner, validation shall report its path and the missing owner field. |
| catalog-5 | Functional | The validator shall load the project owner rule for ADR documents. |

## Acceptance criteria

For catalog-2, follow the [disconnected check](catalog-2.md). For catalog-3, require exactly one match for PRD, with the BMAD identifier and no ambiguity warning. The full suite IRI must still resolve separately.

For catalog-4 and catalog-5, run the validator with the project rules active. A decision missing its owner must produce one `adr-owner` error with the file path and field. Adding the owner must clear it. See the [requirement relationships](relationships.md).

## Traceability

For catalog-3, compare the [consumer dictionary](https://github.com/moonrockz/mission-control/blob/151757c25259145c658ecbf12e38d18289d04756/.mission-control/dictionary/frameworks/bmad.ttl) with [test case 1](test-plan.md) and the [local lookup result](../evidence/catalog-38c552d.md). See the [product requirement](prd.md) for the user journey.
