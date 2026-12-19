---
type: Design
title: Share behavior across implementations
description: Set ownership boundaries for the factory, policies, workflows, actors, event history and linked data.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Share behavior across implementations

**Architecture direction.** The suite owns the cross-product behavior.
The following ownership split guides future work. A repository name or
design target makes no claim about installed or released capabilities.

## Keep the first deployment small

Prefer a strongly typed Scala library for the factory engine and Scala as
a primary authoring platform. Keep existing authoring platforms and project
languages usable. Host services with Moon-Lander Scala and Kyo when needed.
Keep pure decisions embeddable. A CLI should work without a server, Mission
Control or a distributed runtime. Use Mission Control to manage the suite
and build the factory with its own tasks.

Start with journey milestones in Mission Control. Validate a second use
before extracting a separately versioned product. The proposed home is
`moonrockz/mission-control-software-factory` within the suite. Its creation
and final naming remain open. Keep the [product charter](../products/software-factory.md)
and cross-product intent here meanwhile.

## Where decisions belong

Use the [shared policy design](policy-contracts.md) for rule packs,
knowledge projection, policy refinement, parameter binding and scoring.
Keep each product's implementation plan and execution evidence with its code.

| Responsibility | Boundary and first consumer |
| --- | --- |
| Policy evaluation | A shared evaluator explains inherited obligations, delegated authority, exceptions and decisions. A new assessment starts as advice. Explicit policy controls enforcement. |
| Workflow and state machines | A portable transition model connects [product and engineering lifecycles](lifecycle.md). Separate timers, storage and execution. Check revision and authority at each handoff. |
| Evidence and assessment | Use the [rubric design](rubrics.md) to explain inputs, missing coverage and confidence. A score cannot authorize a transition. |
| Event history | Use Moonrockz Eventing by default. Append decisions with an expected revision. Rebuild derived views without repeating external effects. |
| Linked data | Use [RDF Scala](../decisions/0002-treat-rdf-as-a-shared-moonrockz-foundation.md) for portable identities and graphs. Keep JVM integrations at the edge. |

Keep organization-specific vocabulary and responsibility models extensible
through RDF. A subtype must behave as its recognized parent. Use
`https://moonrockz.github.io/` for Moonrockz identifiers, preserve external
vocabulary identities and version early shared contracts in the `0.x.0`
series. Do not rename an identifier during a routine package upgrade.

## Check existing foundations before expanding them

### Language support

- **Rego.** [ADR 0004](../decisions/0004-extract-rego-and-port-it-to-scala.md)
  sets the direction for `moonrockz/rego.mbt` and `moonrockz/rego-scala`.
  Start with one policy and a shared comparison. Keep authority, evidence
  and product configuration outside both engines.

### Runtime and integration

- **Eventing Scala.** Read the [port contract](https://github.com/moonrockz/eventing-scala/blob/b20d60f9682f86aa1d5332a163e254b4c21d4f57/PORTING.md)
  and its manifest first. Compare its primary and supplemental pins with
  the MoonBit source. Report actual gaps affecting replay, optimistic
  concurrency, duplicate delivery and cancellation. A catch-up pass is a
  hypothesis. Avoid moving pins to resolve a gap the consumer cannot show.

- **Moon-Lander.** Compare [existing actor specifications](https://github.com/moonrockz/moon-lander/tree/20c7061dacdb0ed83aa881b4f9327136e37c07ae/openspec/specs)
  with the [live workspace design](https://github.com/moonrockz/mission-control-scala/blob/649892dafba7e27efebfa6578f1337cfa937f7d8/docs/live-workspaces.md).
  Use a common runtime for typed and virtual actors within each language.
  Logical identity, activation, ordering, retirement and recovery should have
  shared conformance examples. Event sourcing is optional for actors. Keep
  Pekko optional and defer distributed placement until a user needs it.

### Data and documentation

- **RDF Scala.** Keep the [portable data type decision](../decisions/0003-reuse-kyo-data-types-in-portable-rdf.md).
  Run one identity and query fixture on JVM, Scala.js and Native. Check the
  runtime dependency graph for JMH leakage. Keep RDF4J or a future Jena
  adapter replaceable. Decide whether another parser is needed from the
  first missing consumer operation.

- **Scala documentation.** Use Laika with checked snippets and Scaladoc
  where applicable. Keep local site generation independent of credentials.
  Verify navigation through an assembled site and check published URLs
  separately after an authorized deployment.

## Define the first boundary by a journey

A product owner changes a shared term. The workspace observes a new
revision, projects its effects, marks earlier assessments stale and shows
who can decide. Try that path locally before introducing services. Each
participating repository should keep its own executable fixtures and
revision-specific evidence. A snapshot of a proposal is never proof of
a working integration.
