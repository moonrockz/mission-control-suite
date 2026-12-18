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

A project needs to recognize the same artifact across repositories while keeping local terms intact. In Mission Control, PRD already names a BMAD concept. The [catalog check](../evidence/catalog-38c552d.md) records how the consumer resolves it. A team must also be able to repeat a review offline using the definitions in force when the review began.

## Options considered

| Option | Benefit | Cost or risk | Outcome | Reason |
| --- | --- | --- | --- | --- |
| Copy definitions into each project | Each team can edit its copy offline. | Definitions drift independently. | Rejected | Two projects can use the same label without knowing which definition the other reviewed. |
| Fetch the latest vocabulary during the build | A correction reaches consumers immediately. | Builds depend on network access and a changing source. | Rejected | Repeating a review could silently change its inputs. |
| Pin a shared vocabulary by digest | Each project can verify its local snapshot offline. | Each update needs a review and a new pin. | Chosen | A reviewer can identify the exact definitions used across repositories. |

## Accepted decision

Give each document kind a stable IRI. Publish the vocabulary here. Consumers review and pin a digest. Keep the BMAD term distinct and relate it to Product Requirements Document. Keep rules, score weights and workflow choices with the adopting project.

Use `https://moonrockz.github.io/` for Moonrockz schemas, knowledge resources and IRIs. Moonrockz controls this namespace. The domain used in the first catalog is outside our control.

Keep Moonrockz catalogs on `0.x.0` while their contracts evolve. Advance the
minor version when publishing a changed catalog. Preserve the version and
digest of each existing snapshot.

## Rationale

Reproducible offline review matters more than receiving updates immediately. The IRI distinguishes the suite's product document from the BMAD concept, and the digest fixes the definitions a particular review used. Neither a short label nor a moving download supplies both guarantees.

## Consequences

Teams can use a common vocabulary while choosing their own rules. They must review the publisher and update their pins deliberately. A digest detects changed bytes but cannot establish who published them. Revisit distribution if maintaining local snapshots prevents teams from adopting necessary corrections.

## Adopt the current catalog

Select `moonrockz/mission-control-artifacts@0.2.0` explicitly. Earlier
snapshots used higher version numbers. A consumer that already uses the
GitHub Pages identifiers only needs to update its selection, lock and snapshot.

For a workspace using the original domain, move the four artifact kinds to the new prefix. Keep the same paths and fragments. For example, the product document kind is now `https://moonrockz.github.io/standards/mission-control/artifacts#prd`. The suite dictionary uses the same prefix with `mission-control#` and each existing term name.

Update the pinned vocabulary, active document references, RDF relationships and workflow rules together. Check that each workflow still recognizes its intended kinds. Preserve past evidence with the version and digest it originally assessed. A reference to the earlier identifier needs explicit migration before it can satisfy a current rule.

See the [product requirement](../examples/prd.md) and [engineering requirement](../examples/erd.md).
