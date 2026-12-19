---
type: ADR
title: Share policy contracts in the suite
description: Give both Mission Control implementations one place to check expected policy behavior.
owner: Suite maintainers
status: stable
decision-status: accepted
date: 2026-12-19
decision-makers: [Suite maintainers]
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
---

# Share policy contracts in the suite

## Context and Problem Statement

A Scala contributor needs to know why an ADR lost ten points. The answer
depends on which document the host supplied, which check applied and how
the project weighted the finding. Matching the Rego query alone leaves
those questions open. The pack proposal began in the MoonBit repository.

## Decision Drivers

- Give authors a consistent explanation across products.
- Let a JVM consumer verify its behavior offline.
- Keep teams free to choose local checks, weights and delivery policies.

## Considered Options

- Keep the MoonBit plan authoritative
- Share policy contracts in the suite

## Decision Outcome

We chose option "Share policy contracts in the suite", because both hosts can use the same examples and expected results while evolving their own readers.

We rejected option "Keep the MoonBit plan authoritative", because the Scala team would have to infer which MoonBit implementation choices are requirements for every host.

### Consequences

- Good, because an author can report a disagreement against one shared example and revision.
- Bad, because changing shared behavior now requires coordinating examples, version pins and adoption across repositories.

### Confirmation

Run the [owner cases](../designs/policy-contracts.md#check-the-decision-in-both-products)
in both products. Keep separate results for each reader.

| Input | What to compare |
| --- | --- |
| Owner missing | Rule name, document path, severity and deduction |
| Owner restored | Finding cleared and score restored |

A successful document check leaves the Scala comparison open.

## Pros and Cons of the Options

### Keep the MoonBit plan authoritative

- Good, because a maintainer can change the proposal beside the first reader.
- Bad, because product-specific details can silently become obligations for other readers.

### Share policy contracts in the suite

- Good, because each product can adopt a reviewed version independently.
- Bad, because a change can reach one product before the other. Consumers must expose which version they support.

## More Information

### Decision Confidence

Medium, because the suite already shares a vocabulary and executable rule fixtures. Independent host comparisons still need evidence.

### Assumptions

- Both hosts can identify the same document and policy inputs without running the other product.
- A pinned copy of a small case set is practical for an offline consumer.

### Reconsideration Triggers

- If a host needs the other runtime to read the cases, then suite maintainers should revisit the case format.
- If a product can only upgrade by accepting unrelated policies, then suite maintainers should revisit the package boundaries.

### References

- [Rego engine ownership](0004-extract-rego-and-port-it-to-scala.md)
- [Policy contracts](../designs/policy-contracts.md)
- [Rule pack proposal](../proposals/rule-pack-sources.md)
