---
type: ADR
title: Share artifact kinds by identifier
description: Use a versioned RDF vocabulary with a pinned copy in each consumer.
owner: Suite maintainers
status: stable
decision-status: accepted
date: 2026-12-18
decision-makers: [Suite maintainers]
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
---

# Share artifact kinds by identifier

## Context and Problem Statement

A project needs to recognize the same artifact across repositories while keeping local terms intact. In Mission Control, PRD already names a BMAD concept. The [catalog check](../evidence/catalog-38c552d.md) records how the consumer resolves it. A team must also be able to repeat a review offline using the definitions in force when the review began.

## Decision Drivers

- Recognize the same document kind in every repository.
- Preserve local terminology and review policies.
- Repeat reviews offline with the original inputs.

## Considered Options

- Copy definitions into each project
- Fetch the latest vocabulary during the build
- Pin a shared vocabulary by digest

## Decision Outcome

We chose option "Pin a shared vocabulary by digest", because the digest fixes the exact definitions used in a review, even offline. A stable IRI distinguishes the suite's product document from the BMAD concept. Reproducing the review matters more than receiving updates immediately.

We rejected option "Copy definitions into each project", because two projects can use the same label without knowing which definition the other reviewed.

We rejected option "Fetch the latest vocabulary during the build", because repeating a review could silently change its inputs.

Give each document kind a stable IRI. Publish the vocabulary here. Consumers review and pin a digest. Keep the BMAD term distinct and relate it to Product Requirements Document. Keep rules, score weights and workflow choices with the adopting project.

Use `https://moonrockz.github.io/` for Moonrockz schemas, knowledge resources and IRIs. Moonrockz controls this namespace. The domain used in the first catalog is outside our control.

Keep Moonrockz catalogs on `0.x.0` while their contracts evolve. Advance the
minor version when publishing a changed catalog. Preserve the version and
digest of each existing snapshot.

### Consequences

- Good, because teams can share terms and choose their own rules.
- Bad, because each consumer must verify the publisher and review new pins. A digest alone cannot identify the publisher.

### Confirmation

Run the [catalog test plan](../examples/test-plan.md) with the network disconnected. Check the snapshot digest and look up both meanings of PRD. The [earlier catalog check](../evidence/catalog-38c552d.md) covers its recorded revision only.

## Pros and Cons of the Options

### Copy definitions into each project

- Good, because each team can edit its copy offline.
- Bad, because definitions drift independently.

### Fetch the latest vocabulary during the build

- Good, because a correction reaches consumers immediately.
- Bad, because builds depend on network access and a changing source.

### Pin a shared vocabulary by digest

- Good, because each project can verify its local snapshot offline.
- Bad, because each update needs a review and a new pin.

## More Information

### Decision Confidence

Medium, because the [local catalog checks](../evidence/catalog-38c552d.md)
showed that two repositories could resolve the same terms while preserving
a local meaning of PRD. Those checks covered an earlier snapshot and did
not measure how quickly consumers adopt corrections.

### Assumptions

- Each consumer can keep an approved snapshot available offline.
- Maintainers can review a new pin before a correction becomes urgent.

### Reconsideration Triggers

- If the same approved snapshot resolves a term differently in two projects, then suite maintainers should revisit the identity and lookup rules.
- If a required correction misses its adoption deadline while awaiting a pin update, then suite maintainers should review how updates reach consumers.

### Adopt the current catalog

Select `moonrockz/mission-control-artifacts@0.2.0` explicitly. Earlier
snapshots used higher version numbers. A consumer that already uses the
GitHub Pages identifiers only needs to update its selection, lock and snapshot.

For a workspace using the original domain, move the four artifact kinds to the new prefix. Keep the same paths and fragments. For example, the product document kind is now `https://moonrockz.github.io/standards/mission-control/artifacts#prd`. The suite dictionary uses the same prefix with `mission-control#` and each existing term name.

Update the pinned vocabulary, active document references, RDF relationships and workflow rules together. Check that each workflow still recognizes its intended kinds. Preserve past evidence with the version and digest it originally assessed. A reference to the earlier identifier needs explicit migration before it can satisfy a current rule.

See the [product requirement](../examples/prd.md) and [engineering requirement](../examples/erd.md).
