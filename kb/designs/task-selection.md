---
type: Design
title: Find the right build variant
description: Resolve a short command, a graph query or a shared link to the same task selection.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Find the right build variant

**Agreed direction.** Keep the module hierarchy convenient to navigate
while preserving logical identity across moves. Use `scope:task`,
`@` for interactive matrix bindings and braces inside queries. The
examples below are proposed syntax. The current [inspection command](../evidence/factory-tools.md)
does not implement these queries.

## Select two builds without mixing their inputs

```sh
mc-factory run server:compile@backend=native web:compile@backend=js
mc-factory plan server/api:compile@backend=wasm,profile=release
mc-factory query 'deps(server:compile{backend=wasm})'
mc-factory query 'affected(origin/main) intersect ...:test'
```

Each suffix belongs to its own [task address](https://moonrockz.github.io/mission-control#task-address). Multiple dimensions narrow
a selection. A [task selector](https://moonrockz.github.io/mission-control#task-selector) may return several instances. Resolve
it once against an identified graph and show why each instance matched.
Planning and execution still add required prerequisites. Taking a set
difference never waives a verification policy.

| Prior art | What it contributed |
| --- | --- |
| [Moon targets](https://moonrepo.dev/docs/concepts/target) and [MQL](https://moonrepo.dev/docs/concepts/query-lang) | Distinguish task scope from project metadata filters |
| [Mill](https://mill-build.org/mill/cli/query-syntax.html) and [sbt 2](https://www.scala-sbt.org/2.x/docs/en/concepts/sbt-query.html) | Hierarchical matching, typed selections and shell-friendly wildcards |
| [Zig](https://ziglang.org/learn/build-system/) and [just](https://just.systems/man/en/setting-variables-from-the-command-line.html) | Short named parameters |
| [Bazel](https://bazel.build/query/language) and [configured queries](https://bazel.build/query/cquery) | Dependencies, reverse dependencies, paths and set algebra over distinct graphs |
| [pnpm](https://pnpm.io/filtering) | Change-aware selection relative to a baseline |

A repeated `--select` becomes awkward with several targets. A bare
`key=value` can be ambiguous about scope. [Shell probes](../evidence/factory-probes.md)
explain why the brace form needs quoting.

## Expand only the requested combinations

A [build matrix](https://moonrockz.github.io/mission-control#build-matrix) can enumerate supported tuples or constrain a product
of values. A [matrix dimension](https://moonrockz.github.io/mission-control#matrix-dimension) may come from discovery. Resolve a
[build variant](https://moonrockz.github.io/mission-control#build-variant) lazily, including only relevant dimensions at each task.

| Input | Expected effect in this example |
| --- | --- |
| JS backend and optimization | Identify the bundle build |
| Chromium, Firefox or WebKit | Select three independent checks of one bundle |
| OS and architecture | Select valid native packages and compatible runners |
| Worker count and log detail | Affect execution. Exclude from fingerprints only with an equivalence rule. |
| Destination channel | Reassess qualification. A channel label alone should not change the promoted bytes. |

Declare effects on execution, fingerprinting, artifact identity and
qualification independently. Treat unknown influence conservatively.
Named profiles could supply defaults across matrices. Show selected and
omitted variants before spending scarce runner time.

## Share a link that survives a move

Resolve a relative address against an explicit module and workspace.
A live selector follows the current state. For evidence, pin the resolved
identity, bindings and [snapshot](snapshot-reuse.md). Keep the original
address for historical display. Preserve identity through an explicit
move or alias. Flag collisions and ambiguous moves.

Normalize typed parameters, order independent keys deterministically and
encode values before issuing a link. For example, the proposed URL form
uses `?backend=wasm&profile=release`. Keep the logical IRI separate from
this navigational URL. [RDF compares IRI strings directly](https://www.w3.org/TR/rdf11-concepts/#section-IRIs).
Scope identity by repository so two modules named `server` cannot collide.

## Still to settle

- Does `:test` mean the current scope or all projects? Decide alongside
  `...:test`, absolute roots, escaping, repeated values and implicit `run`.
- Could saved queries, Scala expressions and the Delivery UI use one
  typed query representation? Distinguish metadata filters from bindings,
  and configured tasks from prior executions. Start with tasks before
  extending queries to requirements, artifacts and evidence.
- Prove a second consumer before extracting shared addressing and resolution
  from mc-factory. Try [case 7](../requirements/factory-tests.md) first.
