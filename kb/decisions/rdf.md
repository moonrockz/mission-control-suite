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

Decide how to package the Scala implementation and which parsers to reuse.
The decision leaves room for RDF4J, Apache Jena and other platform libraries.
Cross-platform support remains to be demonstrated.
