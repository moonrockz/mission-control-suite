---
type: Design
title: Describe work before running it
description: Trace a task from a typed declaration to a validated plan, including work discovered later.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Describe work before running it

**Agreed direction.** A contributor wants to know whether fixing one test
will recompile the server. The answer depends on what the package consumes
and what publication requires. [ADR 0006](../decisions/0006-version-the-task-graph.md)
records why those relationships travel in a portable graph.

## What a test edit changes

```mermaid
flowchart LR
    C[Compile] -->|classes| T[Test]
    C -->|classes| P[Package]
    P -->|archive| U[Publish]
    T -.->|verification evidence| U
```

If the test changes, reconsider its result. If the classes and packaging
inputs still match, keep the archive. A failing check can block publication
while the package remains available for investigation.

| Relationship | What a planner needs to know |
| --- | --- |
| [Data](https://moonrockz.github.io/mission-control#data-dependency) | Which named output or field is consumed? Diagnostics can change while class bytes stay identical. |
| [Ordering](https://moonrockz.github.io/mission-control#ordering-dependency) | If both tasks run, which goes first? This constraint alone selects neither. |
| [Discovery](https://moonrockz.github.io/mission-control#discovery-dependency) | Which result determines whether a task belongs in the plan or which prerequisites it has? |
| [Execution](https://moonrockz.github.io/mission-control#execution-dependency) | Must a predecessor actually run successfully for this request? A historic pass cannot fulfill that condition. |
| [Service](https://moonrockz.github.io/mission-control#service-dependency) | Which typed value must a [live service](execution.md#when-can-browser-tests-use-a-development-server) provide, and how long must it stay available? |
| Verification | Which evidence qualifies, for what subject and destination? |
| Resource | Which tool, capacity or granted capability is needed? |
| Optional | What explicit fallback applies if an input is absent? Record that choice. |

## Follow the identities

A [task definition](https://moonrockz.github.io/mission-control#task-definition) describes a transformation from typed inputs to
outputs with required effects. A reusable compiler definition can produce
a [task instance](https://moonrockz.github.io/mission-control#task-instance) for one module, backend and profile. A [task request](https://moonrockz.github.io/mission-control#task-request)
selects instances against a revision. A retried [execution attempt](https://moonrockz.github.io/mission-control#execution-attempt) has
its own identity. Preserve failed and cancelled attempts beside successes.

The independently versioned intermediate representation (IR) should let
a reader distinguish the definition, graph, [execution plan](https://moonrockz.github.io/mission-control#execution-plan), attempt
record, artifact manifest and analysis report. They refer to each other by
identity. A plan predicts work. Only an observation can say who did it.
Keep Scala values in-process, exchange portable schema versions and
project relationships into RDF. Reject unsupported required semantics
before scheduling. The wire format remains open.

## Compare the authoring styles

| Style | Use | Trade-off |
| --- | --- | --- |
| Declarative descriptions | Inspect tasks without loading project code | Limited to the shared vocabulary and supported extensions |
| Functional composition | Project a field with `map`, combine independent references with `zip`, derive later work with `flatMap` | Arbitrary functions need an identified implementation or a recorded expansion |
| Scala direct style | Declare typed references sequentially with [Kyo Direct](https://getkyo.io/latest/kyo-direct/) | Authoring can execute Scala code. Load it only with permission. |

The following sketch asks for **references**. Reversing the first two
lines should preserve the edges. A real wait for output bytes would change
what can be planned up front.

```scala
direct {
  val classes = declare[Classes]("compile").now
  val web = declare[Bundle]("bundleWeb").now
  declare[Archive]("packageApp", classes, web).now
}
```

Prefer existing Kyo effects and contextual parameters where they fit.
Consider a custom `ArrowEffect` for typed requests with several handlers
and `ContextEffect` for scoped context. The [local experiment](../evidence/factory-probes.md)
used `Emit`. It did not need a new runtime.

## How much work does a preview require?

**Agreed direction, pending implementation.** Tasks are lazy by default.
Declaring a reference to server sources starts no scan. Asking for
`server:compile` brings its prerequisites into scope. A scan used only
by an unrelated desktop build stays idle.

A partially resolved plan can still explain the known paths. For each gap,
show which decision is pending, what could resolve it and which tasks it
affects. For example, a missing module manifest may leave the server's
dependencies unknown while the web bundle's inputs are fully known.
Keep the affected work unresolved until its prerequisites are known.

## When discovery changes the plan

Start with a static graph. Model module discovery as ordinary typed work
whose result can be reused when its own inputs match. A [graph expansion](https://moonrockz.github.io/mission-control#graph-expansion)
links the original plan, discovery result, input snapshot, new nodes and
edges, policy revision and revised cost estimate.

1. Show unresolved regions in an offline preview. Never run discovery silently.
2. Validate new producer types, cycles, shared prerequisites, authority
   and resource limits before admitting new work.
3. Preserve the original forecast. A changed module list invalidates
   affected choices. A missing provider leaves a gap.

If discovery runs again and finds the same modules, the new attempt alone
leaves compiler inputs unchanged. If a compiler also reads a flag from
a manifest, record that flag as a data dependency. Changing it can
invalidate compilation even when the module list stays the same.

[Task impact analysis](task-graphs.md#who-said-this-test-matters) combines
compiler, requirement and historical observations. A confidence grade
cannot authorize a skip. See [planned checks 1, 2 and 6](../requirements/factory-tests.md).
