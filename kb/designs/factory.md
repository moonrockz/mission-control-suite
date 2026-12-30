---
type: Design
title: Software factory architecture
description: Agreed design for a portable factory that can run locally or participate in an existing pipeline.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Software factory architecture

**Agreed design.** This describes how the [software factory](../products/software-factory.md) should work. The [roadmap](../factory-roadmap.md) identifies the outcomes that would demonstrate it.

The [ownership map](foundations.md) identifies shared capabilities and the [execution design](execution.md) shows how to participate in an externally controlled pipeline.

The [coverage register](../factory-coverage.md) connects the design
to its decisions, evidence and unresolved alternatives.

## Start with an existing build

A contributor should be able to point the factory at a project and inspect its tasks before configuring a service. Use project defaults, show inferred inputs and ask only for missing information that changes a decision. Keep planning and execution usable without AI.

Use Scala for the strongly typed, embeddable core and as a first-class authoring language. Prefer Moon-Lander Scala for the application around it. Keep existing authoring tools usable. A project built with MoonBit, Zig, TypeScript or Scala should be able to supply tasks through the same contract. Use the factory to build itself and Mission Control to inspect its delivery.

Follow [a version change through a task graph](task-graphs.md) to see
how independent authors, analysis providers and executors contribute
to a plan. The [tool observations](../evidence/factory-tools.md) show
what sbt and MoonBit already expose.

| A contributor asks | The plan should show |
| --- | --- |
| What will run? | Selected tasks and the paths to their prerequisites |
| What can I keep? | Matching outputs, missing evidence and the applicable policy |
| What will change locally? | Destinations, ownership and any required permission |

## Build Scala documentation

Use Laika by default for Scala project sites and guides. Keep Scaladoc
for API references and compiler-checked Scala examples. When a project
uses both, keep one source for each guide and check the assembled site
so readers can follow links between examples and API types.

Keep site generation separate from publication. A local build should
let a contributor inspect the output without deployment credentials.
The [Scala site checks](../evidence/scala-sites-dac73ff.md) record which
features each repository has verified.

## Preserve the reasoning

Use the [shared foundation for reuse](reuse.md) to explain which task results remain applicable when a revision, input or policy changes.

Use the Moonrockz eventing model as the default backing store. Keep the request, input identities, policy revision, producer, result and decision linked so readers can reconstruct why a task ran. Derive views from events. Use stable RDF identifiers and linked data for shared terms. A project extension should inherit its parent's behavior.

Separate workflow transitions and policy evaluation from storage, timers and scheduling. Share those capabilities with Mission Control and Moon-Lander. Make persistence and integration adapters selectable. The extra boundary costs contract tests, but lets a small team start without operating a cluster.

## Respect who controls execution

| Environment | Factory responsibility | Authority to record |
| --- | --- | --- |
| Local build | Plan or execute a task and report its inputs | The local producer and its permitted scope |
| GitHub Actions or Jenkins | Submit supported work or run inside a supplied job | The actual runner and workflow that produced the result |
| Fixed enterprise pipeline | Expose build tasks and import reports or attestations | The external system that selected, approved or waived the work |

Plan around dependencies, urgency, cost and runner availability. Show which scheduler owns a wait, especially on macOS and Windows. Preserve an explicit request for a particular revision. If a newer request replaces queued work, show what it replaced and why. An observer cannot promise a start time.

## Decisions still open

- **Storage.** Check eventing-scala parity before choosing a migration sequence.
- **Concurrency.** Evaluate virtual actors if serializing work for one identity
  helps the workload. Pekko remains optional.
- **Deployment.** The [first experiment](../proposals/reuse.md) can run
  locally. A separate scheduler and a permanent service remain optional.
