---
type: ADR
title: Extract the MoonBit Rego engine and port it to Scala
description: Give both engines a shared behavioral contract and keep Mission Control responsible for product policy.
owner: Suite maintainers
status: stable
decision-status: accepted
date: 2026-12-19
decision-makers: [Suite maintainers]
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
---

# Extract the MoonBit Rego engine and port it to Scala

## Context and Problem Statement

A reviewer checks an accepted decision that has no owner. The same policy
should identify the same missing owner in the MoonBit CLI and on a JVM
where the organization cannot deploy MoonBit-built software.

Mission Control already contains the [MoonBit engine](https://github.com/moonrockz/mission-control/blob/51ab24cbfbfe01038b8068b93117b09dad08b8ff/pkgs/rego/moon.mod).
The [Scala roadmap](https://github.com/moonrockz/moonbase/blob/82c4668eff6bfda7f2bf172f584350aa36d031b4/kb/plans/scala-ports.md)
calls for independently runnable tooling. We need to maintain a common
policy language as the two products evolve.

## Decision Drivers

- Let other Moonrockz projects evaluate Rego without taking a Mission Control dependency.
- Keep existing MoonBit consumers working during extraction.
- Verify the same policies on an approved JVM without a MoonBit runtime or remote service.
- Expose compatibility gaps before moving a consumer.

## Considered Options

- Keep the engine inside Mission Control
- Extract MoonBit and run its Wasm engine from Scala
- Extract MoonBit and maintain a Scala implementation

## Decision Outcome

We chose option "Extract MoonBit and maintain a Scala implementation", because independent runtimes can serve both deployment environments while a shared set of cases makes differences visible.

We rejected option "Keep the engine inside Mission Control", because independent consumers would still depend on the product's release cycle and the Scala deployment gap would remain.

We rejected option "Extract MoonBit and run its Wasm engine from Scala", because even a JVM host would still need a MoonBit-built engine in the restricted deployment.

### Repository responsibilities

On 19 December 2026 we agreed on two repository destinations.
Creation, extraction, releases and switching consumers remain future work.

| Destination | Responsibility |
| --- | --- |
| `moonrockz/rego.mbt` | Maintain the extracted engine, preserve the `moonrockz/rego` module identity and publish versioned conformance cases. |
| `moonrockz/rego-scala` | Develop a Scala implementation against those cases. Begin with JVM execution and report coverage by capability and target. |
| Mission Control Suite | Own the [shared behavior and conformance cases](../designs/policy-contracts.md) for the product hosts. |
| Mission Control and Mission Control Scala | Implement knowledge projection, rule packs, scoring, settings, permissions, diagnostic presentation and workflow decisions in each host. |

The [shared policy contract](../designs/foundations.md) still allows
Scala policies and external providers. An engine evaluates a query. The
host decides which result applies and who can act on it.

### Consequences

- Good, because a Scala consumer can evaluate local policies independently and compare results with a pinned reference.
- Bad, because two implementations require ongoing compatibility work, independent release coordination and explicit ownership of shared cases.

### Confirmation

Start with the [existing decision-owner example](https://github.com/moonrockz/mission-control/blob/51ab24cbfbfe01038b8068b93117b09dad08b8ff/pkgs/knowledge/packs/rego_policy_test.mbt).
Use the same source, query and projected inputs for a missing owner and
a supplied owner. Compare the finding and its disappearance. Add an
invalid policy and a bounded evaluation failure. A failed evaluation
must never look like a clean result.

The [MoonBit CLI observation](../evidence/rego-owner-51ab24cb.md)
separates the rule result from a document status warning. The extracted
engine and Scala comparisons remain open.

Follow the [Moonbase conformance guidance](https://github.com/moonrockz/moonbase/blob/82c4668eff6bfda7f2bf172f584350aa36d031b4/kb/standards/conformance-cases.md).
Record case IDs, fixture digest, upstream and implementation revisions,
target and outcomes. Run the JVM independently with MoonBit executables
and generated binaries absent. A successful first case establishes only
that case. Keep unsupported capabilities visible.

## Pros and Cons of the Options

### Keep the engine inside Mission Control

- Good, because there is one workspace and the existing tests run there.
- Bad, because product and engine changes share release coordination.

### Extract MoonBit and run its Wasm engine from Scala

- Good, because a transitional comparison can reuse an engine that already executes the policies.
- Bad, because a successful comparison would prove host integration while leaving independent JVM evaluation unverified.

### Extract MoonBit and maintain a Scala implementation

- Good, because each engine can use its platform's libraries and deployment model.
- Bad, because behavior can drift across parsers, numeric semantics, built-ins and resource limits.

## More Information

### Decision Confidence

Medium, because the [module and engine test inventory](https://github.com/moonrockz/mission-control/blob/51ab24cbfbfe01038b8068b93117b09dad08b8ff/tests/README.md#rego-syntax-engine-and-stdlib-tests) provides a reference. Independent dependency resolution and the effort to reach Scala parity remain unverified.

### Assumptions

- The existing module can retain its public identity with independently resolvable dependencies.
- Portable cases can express observable results without imposing the MoonBit implementation on Scala.

### Reconsideration Triggers

- If an isolated build requires unpublished workspace dependencies, then the MoonBit maintainer should resolve ownership before moving consumers.
- If required cases diverge or the JVM distribution still needs MoonBit-built software, then the Scala maintainer should pause the affected migration and review the gap.

See the [implementation handoffs](../proposals/handoffs.md#extract-and-port-the-rego-engine)
for the order of work. The rule pack milestones can proceed against the
existing engine during extraction.
