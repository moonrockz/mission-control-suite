---
type: ADR
title: Treat RDF as a shared Moonrockz foundation
description: Keep resource identity consistent across products and runtimes.
owner: Suite maintainers
status: stable
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#adr
---

# Treat RDF as a shared Moonrockz foundation

## Accepted decision

Moonrockz will maintain an independent RDF implementation as a shared
foundation. Products should be able to exchange linked data and agree on
the identity of a resource across runtimes. The [artifact catalog](catalog.md)
and [impact analysis](../designs/impact.md) are two consumers of that capability.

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
| `rdf-conformance` | Check common behavior across runtimes and adapters. |

## Why

A product owner should be able to follow the same requirement from a
browser or a local tool. Choosing a JVM parser for one application should
leave that journey open to Scala.js and Scala Native. Owning the shared
semantics brings a continuing cost in conformance tests and compatibility
across implementations.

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
