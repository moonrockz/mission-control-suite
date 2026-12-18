---
type: ADR
title: Reuse Kyo data types in portable RDF
description: Share error and absence types while leaving the effect runtime optional.
owner: Suite maintainers
status: stable
decision-status: accepted
date: 2026-12-18
decision-makers: [Suite maintainers]
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
---

# Reuse Kyo data types in portable RDF

## Context and Problem Statement

The [portable RDF library](0002-treat-rdf-as-a-shared-moonrockz-foundation.md) needs to distinguish an invalid query
from a successful lookup with no match. Moonrockz developers already use
Kyo data types in Eventing Scala. A caller may have a different effect
runtime, and a benchmark dependency must never be required to query RDF.

## Decision Drivers

- Distinguish invalid queries from valid lookups with no match.
- Let applications choose their effect runtime.
- Keep benchmark tooling out of the dependency graph.

## Considered Options

- Reuse Kyo data types
- Build our own result type

## Decision Outcome

We chose option "Reuse Kyo data types", because a lookup can return `Result[QueryError, Maybe[Term]]` directly. Callers can distinguish failure, absence and a match without starting a scheduler. Runtime independence was the deciding constraint.

We rejected option "Build our own result type", because we have no unmet requirement that justifies the extra implementation and compatibility work.

Keep RDF values, vocabulary definitions and in-memory queries pure Scala.
The shared modules, including the reader and writer contracts in `rdf-io`,
may use `Result` for expected errors and `Maybe` for optional values from
`kyo-data`. Consumers take a dependency on those data types. They can
still choose their own effect runtime.

### Consequences

- Good, because existing Kyo callers can reuse their handling of failures and missing values.
- Bad, because all callers inherit a public dependency on the data module and must reconcile library versions.

### Confirmation

Build a small consumer on the JVM, Scala.js and Scala Native using only the four shared modules as they become available. Check its runtime dependencies for effect runtimes and JMH. Construct the same dataset in memory and compare query results across targets. Test resource cleanup separately in the Kyo integration.

## Pros and Cons of the Options

### Reuse Kyo data types

- Good, because Moonrockz libraries can use the same error and absence handling.
- Bad, because consumers depend on the data module and its version.

### Build our own result type

- Good, because we would control the API and dependency graph.
- Bad, because we would maintain another type and conversions for existing callers.

## More Information

### Decision Confidence

High, because the small consumer compiled on the JVM, Scala.js and Scala
Native using the pinned data module without the Kyo effect runtime. This
assessment covers the dependency boundary at that version. Compatibility
with future releases and downstream dependency graphs remains unverified.

### Assumptions

- The data module remains separable from the effect runtime on each target.
- Consumers can resolve a compatible version of the public data types.

### Reconsideration Triggers

- If a supported target starts requiring the effect runtime or bundled JMH classes, then RDF maintainers should reassess the dependency before upgrading.
- If a consumer cannot reconcile the data types with its existing dependencies, then RDF maintainers should reconsider exposing them in the public API.

### Verification details

The [initial build](https://github.com/moonrockz/rdf-scala/blob/c39c31df50fb5646d071fa29a2aa57d9762cda37/build.sbt)
includes a dependency check and a [small consumer](https://github.com/moonrockz/rdf-scala/blob/c39c31df50fb5646d071fa29a2aa57d9762cda37/modules/core/src/test/scala/DataOnlyConsumer.scala).
The following checks also cover planned modules as they become available.

Keep the Java Microbenchmark Harness (JMH) out of ordinary dependencies.
Exclude `org.openjdk.jmh` during resolution and on each Kyo dependency
in the generated Maven POM. Check both the graph and the runtime JARs
because exclusions cannot remove embedded classes.

Applications can opt into Kyo to acquire a resource, stream input through
a parser and release the resource on success, failure or cancellation.
The integration depends on the shared contracts. The shared modules have
no runtime dependency on the integration or its effect system.
