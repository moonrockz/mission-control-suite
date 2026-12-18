---
type: ADR
title: Treat RDF as a shared Moonrockz foundation
description: Keep resource identity consistent across products and runtimes.
owner: Suite maintainers
status: stable
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
---

# Treat RDF as a shared Moonrockz foundation

## Context

A product owner needs the same requirement to have the same identity in
a browser and in a local tool. Mission Control Scala already reads Turtle
with RDF4J on the JVM. We want the core graph operations to work on
Scala.js and Scala Native too. The team has limited time to build and
maintain parsers, query engines and storage.

## Options considered

| Option | Benefit | Cost or risk | Outcome | Reason |
| --- | --- | --- | --- | --- |
| Adopt a JVM library's model throughout | RDF4J already reads our files and Jena offers broader server capabilities. | The shared model would expose Java library types. | Rejected | The browser and native clients need to use the model without a JVM. |
| Implement the entire stack in Scala | One team controls every layer on every target. | We would maintain parsers and advanced query capabilities before the product needs them. | Rejected | Replacing working libraries would delay the first offline impact comparison. |
| Own the portable model and adapt existing libraries | Products share identities and graph operations while reusing working parsers. | Adapters can disagree about the same input. | Chosen | We can test shared behavior independently and keep the existing JVM reader. |

## Accepted decision

Moonrockz will maintain an independent RDF implementation as a shared
foundation. Products should be able to exchange linked data and agree on
the identity of a resource across runtimes. The [artifact catalog](catalog.md)
and [impact analysis](../designs/impact.md) are two consumers of that capability.

## Rationale

The first [impact journey](../journeys/requirement-impact.md) depends on
distinguishing two meanings of Account and tracing the right relationships.
Those semantics must travel with the client. The choice of Turtle parser
can vary by platform. This boundary keeps the first journey small enough
to test without committing every consumer to a server.

## Consequences

Clients can work directly with the same graph model. We take on the cost
of conformance tests and of keeping adapters compatible. A passing graph
test leaves file support on each platform unproven. Revisit an adapter if
it changes identity or loses information in a round trip.

## Repository and module boundaries

Develop the Scala implementation in `moonrockz/rdf-scala`. Mission Control
Scala will be its first consumer. Keep the library usable independently of
Mission Control, Moon-Lander and the software factory. Leave the MoonBit
implementation in Mission Control until there is a concrete reason to extract it.

The first four modules target the JVM, Scala.js and Scala Native from the
start. A platform can implement a parser without exposing its own types
through the shared interfaces.

| Planned module | Responsibility |
| --- | --- |
| `rdf-core` | Represent RDF terms, triples, quads and datasets. |
| `rdf-vocabulary` | Define typed vocabularies and support extensions. |
| `rdf-query` | Match and traverse graphs in memory. |
| `rdf-io` | Define contracts for reading and writing RDF. |
| `rdf-rdf4j` | Adapt the existing JVM Turtle reader to the shared contracts. |
| `rdf-kyo` | Offer optional Kyo integration for streaming, resource management and persistence. |
| `rdf-conformance` | Check common behavior across runtimes and adapters. |

## Effect systems

The [decision on Kyo data types](rdf-data.md) explains why shared modules
can use `Result` and `Maybe` while callers choose their own effect runtime.

## Proposed first use

Use the [requirement map](../requirements/requirement-impact-map.md) to
trace `impact-3` to two engineering requirements and their planned checks.
Keep the distinction between a planned check and an observed result.
Compare identifiers, relationships and source references across runtimes.

Keep product rules separate from RDF representation. For example, impact
analysis can require a stable IRI for a requirement while the dataset
still accepts blank nodes. Two independently parsed documents may use the
same blank node label for different things.

## Open choices

Parsers for Scala.js and Scala Native remain open. Consider Apache Jena
when a specific use case calls for it. Verify each runtime against shared
examples and report parser coverage separately from graph operations.
