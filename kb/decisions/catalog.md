---
type: ADR
title: Share artifact kinds by identifier
description: Use a versioned RDF vocabulary with a pinned copy in each consumer.
owner: Suite maintainers
status: stable
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
---

# Share artifact kinds by identifier

## Context

A short label can have a local meaning. The [catalog check](../evidence/catalog-38c552d.md) records how the consumer resolves PRD. A project may work offline or have its own review process.

## Accepted decision

Give each document kind a stable IRI. Publish the vocabulary here. Consumers review and pin a digest. Keep the BMAD term distinct and relate it to Product Requirements Document. Keep rules, score weights and workflow choices with the adopting project.

Use `https://moonrockz.github.io/` for Moonrockz schemas, knowledge resources and IRIs. Moonrockz controls this namespace. The domain used in the first catalog is outside our control.

## Move from catalog 1 to catalog 2

Version 2.0.0 changes the identity of the four artifact kinds. Keep the same paths and fragments under the new prefix. For example, the product document kind is now `https://moonrockz.github.io/standards/mission-control/artifacts#prd`. The suite dictionary uses the same prefix with `mission-control#` and each existing term name.

Update the pinned vocabulary, active document references, RDF relationships and workflow rules together. Check that each workflow still recognizes its intended kinds. Preserve past evidence with the version and digest it originally assessed. A reference to the earlier identifier needs explicit migration before it can satisfy a current rule.

## Alternatives and consequences

Copying definitions by hand invites drift. Fetching the latest terms during a build requires network access and can change a decision unexpectedly. Pinning costs an explicit update in each consumer. A digest checks bytes. The team still needs to trust the source.

See the [product requirement](../examples/prd.md) and [engineering requirement](../examples/erd.md).
