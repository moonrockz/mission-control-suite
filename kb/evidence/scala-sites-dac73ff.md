---
type: Implementation evidence
title: Scala documentation and RDF checks at dac73ff
description: Trace two planned checks through the portable RDF model and verify the three local Laika sites.
owner: Suite maintainers
revision: dac73ff838196c793082986580a6085bcf55b777
method: Local sbt 2.1.2 builds, ScalaCheck, CLI checks and Chromium navigation on macOS
evidence_ref: https://github.com/moonrockz/rdf-scala/tree/dac73ff838196c793082986580a6085bcf55b777
limits: Local feature branch results only. No site deployment, parser parity, live policy evaluation or user acceptance.
---

# Scala documentation and RDF checks at dac73ff

## Follow a requirement to its planned checks

The [portable RDF decision](../decisions/0002-treat-rdf-as-a-shared-moonrockz-foundation.md)
calls for tracing `impact-3`. At [suite revision 1c0cfd7](https://github.com/moonrockz/mission-control-suite/tree/1c0cfd77adb60a751d2ad4815566ce7557de9389),
I projected the 14 rows of the [requirement map](../requirements/requirement-impact-map.md)
into a temporary Scala fixture. Each resource used its document path and
row identifier as an IRI, with spaces replaced by dashes. Each relation
used the corresponding suite dictionary IRI.

On the JVM, Scala.js under Node.js and Scala Native, incoming `refines`
links reached `impact-eng-3` and `impact-eng-4`. Incoming `verifies` links
reached Case 3 and Case 4. Neither plan had an observed outcome. The
fixture supplied the triples explicitly. Automatic Markdown import and
the [proposed comparison](../journeys/requirement-impact.md) remain separate work.

At [RDF Scala dac73ff](https://github.com/moonrockz/rdf-scala/tree/dac73ff838196c793082986580a6085bcf55b777),
the seven core and three query properties passed on all three targets.
Three additional RDF4J properties passed on the JVM. A temporary JVM check
also read both Turtle files from the Mission Control Account example and
verified graph isomorphism after export. The CLI still uses its existing reader.

## Build the reader sites

The three projects use Laika `1.4.0-RC1` in their sbt builds. Run the
following commands from each repository root.

| Revision | Command | Local observation |
| --- | --- | --- |
| [RDF Scala dac73ff](https://github.com/moonrockz/rdf-scala/tree/dac73ff838196c793082986580a6085bcf55b777) | `sbt laikaSite` | Three pages. Both Scala blocks in the Account guide ran together in a temporary JVM check. |
| [Mission Control Scala de9ab5b](https://github.com/moonrockz/mission-control-scala/tree/de9ab5b648240e1c675e812c41752385d12d08a8) | `sbt laikaSite` | Three pages with the linked Turtle files and journey feature. |
| [Eventing Scala 2f0b36a](https://github.com/moonrockz/eventing-scala/tree/2f0b36a5c6cb818e0f98652c61a5395a5f05c013) | `mise run check:docs` | 560 HTML pages including nine Laika pages and the Scaladoc reference across eleven public modules. |

I opened a guide on each site in Chromium using local responses under
project subpaths. In Eventing I followed Getting Started to the Decider API
and returned to the Laika home page. In a damaged copy, `verifyDocsSiteDir`
reported a missing Decider link, a nonexistent page and an invalid fragment.
The Eventing Strict gate passed 464 JVM, 488 JS and 465 Native tests,
including 19 executable documentation examples across those targets.
