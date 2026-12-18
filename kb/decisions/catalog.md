---
type: ADR
title: Share artifact kinds by identifier
description: Use a versioned RDF vocabulary with a pinned copy in each consumer.
owner: Suite maintainers
status: stable
artifact_kind: https://moonrockz.org/standards/mission-control/artifacts#adr
---

# Share artifact kinds by identifier

## Context

A short label can have a local meaning. The [catalog check](../evidence/catalog-38c552d.md) records how the consumer resolves PRD. A project may work offline or have its own review process.

## Accepted decision

Give each document kind a stable IRI. Publish the vocabulary here. Consumers review and pin a digest. Keep the BMAD term distinct and relate it to Product Requirements Document. Keep rules, score weights and workflow choices with the adopting project.

## Alternatives and consequences

Copying definitions by hand invites drift. Fetching the latest terms during a build requires network access and can change a decision unexpectedly. Pinning costs an explicit update in each consumer. A digest checks bytes. The team still needs to trust the source.

See the [product requirement](../examples/prd.md) and [engineering requirement](../examples/erd.md).
