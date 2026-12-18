---
type: ADR
title: Reuse Kyo data types in portable RDF
description: Share error and absence types while leaving the effect runtime optional.
owner: Suite maintainers
status: stable
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
---

# Reuse Kyo data types in portable RDF

## Context

The [portable RDF library](rdf.md) needs to distinguish an invalid query
from a successful lookup with no match. Moonrockz developers already use
Kyo data types in Eventing Scala. A caller may have a different effect
runtime, and a benchmark dependency must never be required to query RDF.

## Options considered

| Option | Benefit | Cost or risk | Outcome | Reason |
| --- | --- | --- | --- | --- |
| Reuse Kyo data types | Familiar error and absence handling across Moonrockz libraries | Consumers depend on the data module and its version | Chosen | The data types can be used without adopting the Kyo effect runtime. |
| Build our own result type | Control its API and dependency graph | Maintain another type and conversions for existing callers | Rejected | We have no unmet requirement that justifies the extra implementation and compatibility work. |

## Decision

Keep RDF values, vocabulary definitions and in-memory queries pure Scala.
The shared modules, including the reader and writer contracts in `rdf-io`,
may use `Result` for expected errors and `Maybe` for optional values from
`kyo-data`. Consumers take a dependency on those data types. They can
still choose their own effect runtime.

## Rationale

Runtime independence was the deciding constraint. A lookup can return
`Result[QueryError, Maybe[Term]]` directly. The caller can distinguish
failure, absence and a match without starting a scheduler. A custom result
type would add conversions without improving that property.

## Consequences

Existing Kyo callers can reuse their handling of failures and missing
values. Other callers inherit a public dependency on the data module.
Revisit this choice if a supported target loses that separation or callers
cannot reconcile library versions.

## Verification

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

To verify this boundary, build a small consumer on the JVM, Scala.js and
Scala Native with only the four shared modules. Check its resolved runtime
dependencies for effect runtimes and JMH. Construct the same dataset in memory
and compare the results of the same query on each target. Test resource
cleanup separately in the Kyo integration.
