---
type: ADR
title: Treat RDF as a shared Moonrockz foundation
description: Keep resource identity consistent across products and runtimes.
owner: Suite maintainers
status: stable
decision-status: accepted
date: 2026-12-18
decision-makers: [Suite maintainers]
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
---

# Treat RDF as a shared Moonrockz foundation

## Context and Problem Statement

A product owner needs the same requirement to have the same identity in
a browser and in a local tool. Mission Control Scala already reads Turtle
with RDF4J on the JVM. We want the core graph operations to work on
Scala.js and Scala Native too. The team has limited time to build and
maintain parsers, query engines and storage.

## Decision Drivers

- Keep resource identity consistent across JVM, browser and native clients.
- Reuse the existing Turtle reader where possible.
- Deliver the first offline impact comparison with a small team.

## Considered Options

- Adopt a JVM library's model throughout
- Implement the entire stack in Scala
- Own the portable model and adapt existing libraries

## Decision Outcome

We chose option "Own the portable model and adapt existing libraries", because the [impact journey](../journeys/requirement-impact.md) relies on distinguishing two meanings of Account on every client. We can share those semantics and test graph operations independently while keeping the working JVM reader.

We rejected option "Adopt a JVM library's model throughout", because browser and native clients need to use the model without a JVM.

We rejected option "Implement the entire stack in Scala", because replacing working libraries would delay the first offline impact comparison.

Moonrockz will maintain an independent RDF implementation as a shared
foundation. Products should be able to exchange linked data and agree on
the identity of a resource across runtimes. The [artifact catalog](0001-share-artifact-kinds-by-identifier.md)
and [impact analysis](../designs/impact.md) are two consumers of that capability.

### Consequences

- Good, because clients can work directly with a common graph model.
- Bad, because the team must maintain conformance tests and check that adapters preserve identity.

### Confirmation

Use the [requirement map](../requirements/requirement-impact-map.md) to trace `impact-3` to two engineering requirements and their planned checks. Compare identifiers, relationships and source references across runtimes. Keep planned checks distinct from observed results. Test file support separately on each platform.

## Pros and Cons of the Options

### Adopt a JVM library's model throughout

- Good, because RDF4J already reads our files and Jena offers broader server capabilities.
- Bad, because the shared model would expose Java library types.

### Implement the entire stack in Scala

- Good, because one team controls every layer on every target.
- Bad, because we would maintain parsers and advanced query capabilities before the product needs them.

### Own the portable model and adapt existing libraries

- Good, because products share identities and graph operations while reusing working parsers.
- Bad, because adapters can disagree about the same input.

## More Information

### Decision Confidence

Medium, because the [Scala impact reader](https://github.com/moonrockz/mission-control-scala/blob/443f75b05b1c0dd071ea29815bf3813b7d7836d8/src/main/scala/moonrockz/missioncontrol/TurtleWorkspace.scala)
already separates Turtle parsing from graph traversal. The first portable
build checks dependencies. We still need to compare actual RDF results
across all three runtimes.

### Assumptions

- A shared model can preserve the distinctions the impact query needs across adapters.
- Clients can traverse a graph without depending on the parser that produced it.

### Reconsideration Triggers

- If a round trip changes an identifier or loses a relationship, then RDF maintainers should review the adapter's mapping.
- If the same dataset yields different impact paths on two targets, then RDF maintainers should revisit the shared traversal semantics.

### Repository and module boundaries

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

### Effect systems

The [decision on Kyo data types](0003-reuse-kyo-data-types-in-portable-rdf.md) explains why shared modules
can use `Result` and `Maybe` while callers choose their own effect runtime.

### Product rules

Keep product rules separate from RDF representation. For example, impact
analysis can require a stable IRI for a requirement while the dataset
still accepts blank nodes. Two independently parsed documents may use the
same blank node label for different things.

### Open choices

Parsers for Scala.js and Scala Native remain open. Consider Apache Jena
when a specific use case calls for it. Verify each runtime against shared
examples and report parser coverage separately from graph operations.
