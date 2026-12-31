---
type: Design
title: Plan a build across toolchains
description: Follow a change through a task graph and explain who suggested, ran or reused each check.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Plan a build across toolchains

**Agreed direction.** A developer should be able to ask what will run,
what can be reused and why. The [factory](factory.md) owns the portable
contract. Mission Control shows the reasoning in Delivery. Today
[auto-mate can identify build files](../evidence/factory-tools.md).
The graph, protocol and adapters below are design work.

See the [coverage register](../factory-coverage.md) for decisions,
experiments, proposed requirements and remaining questions by capability.

## A version changes before release

A maintainer bumps Mission Control's version. The web sources look
unchanged. Would someone downloading the native app still see yesterday's
version? Start at the download and trace what the server embeds.

```mermaid
flowchart TD
    JS["Compile MoonBit for JS"] --> B["Bundle with Bun"]
    V["Version and generated assets"] --> B
    B --> N["Build the native server with the bundle"]
    N --> P["Package a download"]
    P --> S["Check the packaged version"]
    S --> D["Explain the result in Delivery"]
```

The version belongs among the bundle inputs. If the bundle changes,
consumers of those bytes need reassessment. An unrelated Wasm GC library
check can still qualify for reuse. A debug test stub cannot supply the
optimized native download. See the [reuse experiment](../proposals/reuse.md).

## Three independent ways to extend the factory

| Role | Contribution | Example |
| --- | --- | --- |
| Author | Describe work, dependencies, inputs, outputs and required capabilities | Scala DSL, a MoonBit script with a manifest or a wrapped command |
| Analyze | Supply observations or predictions, with their scope and limits | Compiler references, build dependencies, a requirement map or historical results |
| Execute | Interpret a plan within granted authority and report attempts | Local process, CI job or a delegated Dagger subgraph |

A task written in MoonBit could request an sbt build. Scala could request
a MoonBit check. Start with a command adapter and explicit declarations.
A versioned exchange format should also support independent SDKs and
structured results. Native Scala callers should retain typed references.
Keep wire records independent of Scala classes, JVM paths and Kyo internals.

**Cost.** Separate adapters need conformance examples and version negotiation.
A universal shell command would lose typed dependencies. Requiring an
in-process plugin would exclude teams that can only change a build script.

## What can I learn before setup?

**Agreed direction.** Open an existing project without running an initializer
or writing an auto-mate definition. Use what the project already declares.
Let a contributor add an `automate.scala` or `factory.scala` definition later
to describe missing relationships. Keep the same preview available to
the CLI and Mission Control.

**Proposed first example.** A developer asks what prepares the web bundle
in a Mission Control checkout. The [local inspection results](../evidence/local-inspection.md)
show why even a partial answer helps.

| Source | What the preview can say | What remains open |
| --- | --- | --- |
| `moon.work` | The workspace lists `apps/web`. | Which tasks consume the module? |
| `.config/mise/config.toml` | `web:bundle` declares `web:assets` as a prerequisite. | Which files does the script actually read? |
| `build.sbt` in auto-mate | This checkout has an sbt build file. | Which tasks would the loaded build expose? |

Read supported declarations as data within the selected folder. Show the
source for each claim. Keep a tool convention distinguishable from a task
the project declares. Missing dependencies in a manifest leave an open
question. They cannot justify skipping work.

If the answer requires loading a build, show what query would run and
why. Preserve the known part of the plan if permission is unavailable.
The [local session](execution.md#what-stays-live-between-edits) can revisit
that answer as files change.

## From a request to a plan

1. **Inspect safely.** Discover build markers without running project code.
   Identify which extra queries require permission to load a build.
2. **Select a goal.** Resolve the requested target and revision to a
   [task graph](https://moonrockz.github.io/mission-control#task-graph).
   Each [factory task](https://moonrockz.github.io/mission-control#factory-task)
   names its definition, declared inputs, output references and resource needs.
3. **Follow the edges.** Identify what selects a task, which outputs
   it consumes and which [constraints](task-model.md#what-a-test-edit-changes)
   govern its execution. Share common prerequisites. Report a missing
   producer, incompatible output or dependency cycle with the path involved.
4. **Explain the plan.** Show the selected work, proposed reuse and
   [unresolved dependencies](task-model.md#how-much-work-does-a-preview-require).
   Preserve the same baseline when comparing alternatives. Planning alone
   grants no permission to execute.
5. **Record what happened.** Link each attempt and
   [task result](https://moonrockz.github.io/mission-control#task-result)
   to observed inputs, outputs, runner, policy and authority. Reassess
   unexpected reads or writes before allowing reuse. Preserve external
   decisions in [the execution history](execution.md).

## Why did a new module appear in my plan?

**Agreed direction, pending implementation.** [auto-mate](../products/software-factory.md)
will use `automate.scala` by default for standalone Scala definitions.
Software factories can also use `factory.scala`. Both conventions use
capability-controlled Scala authoring. A project can
declare a fixed set of tasks first, then use discovery when the set depends
on the checkout. Reading an exported graph requires no Scala evaluation.

Suppose a contributor adds a module to a workspace of 50 modules. The
planner needs to explain where the 51st compile task came from.

1. A [discovery task](https://moonrockz.github.io/mission-control#discovery-task)
   reads the permitted module manifests. Its result identifies the modules
   it found, the scope it covered and any gaps. Record its inputs, cost and
   provenance as for any other factory task.
2. The planner uses that result to propose a
   [graph expansion](https://moonrockz.github.io/mission-control#graph-expansion).
   Check the new dependencies for cycles and compatible outputs. Check
   permission to compile separately from permission to read manifests.
3. Show the new task and the manifest that caused its inclusion. Reassess
   affected consumers. Existing modules with unchanged effective inputs
   remain candidates for reuse.

If a manifest was unreadable, show the gap. A complete scan that found
no modules and a scan that could not finish have different consequences
for [coverage](../requirements/factory-tests.md).

## What crosses the language boundary?

**Proposed protocol sketch.** Exchange stable identifiers and versioned
records. A consumer can read a task description without receiving a
closure, loading the compiler or resolving every output in advance.

| Record | Example of what another tool needs |
| --- | --- |
| Definition | A named JS compilation provides a script. The bundle refers to that output by name before the file exists. |
| Request | Build this revision for a particular target and profile, with these input values, permitted capabilities and resource limits. |
| Analysis | A provider links a changed symbol to a test in one backend. A second provider links the bundle to a release check. |
| Attempt | The executor binds the script reference to verified bytes and reports the actual tools, inputs, output identities and outcome. |
| Decision | A policy owner accepts the result for one destination and records missing evidence for another. |

Keep values, files, directory snapshots, artifact references and resources
distinct. A signing service is a capability. Its credential never belongs
in a task manifest. Link records through the [event history](factory.md#preserve-the-reasoning)
and project them into RDF for queries. Keep artifact bytes in storage.

## Who said this test matters?

Allow several [analysis providers](https://moonrockz.github.io/mission-control#analysis-provider)
to contribute to one [task impact analysis](https://moonrockz.github.io/mission-control#task-impact-analysis).
Each contribution identifies the producer and version, baseline, subject,
target, method, dependency path, confidence with reasons and known gaps.
Keep competing conclusions visible. Confidence describes the claim.
[Policy and the authorized decision maker](reuse.md) determine what can be skipped.

For example, MoonBit finds a direct test and a helper. Another query finds
the helper's test. A requirement map may point to a packaging check outside
the compiler's view. Keep all three paths. If traversal stops early, widen
verification to the affected package or target. Run the full applicable
suite when the boundary is unknown. An empty result alone cannot clear it.

Keep **selected**, **executed**, **reused** and **unobserved** distinct.
A test can be selected and then served from the tool's cache. Record both
decisions if reported. An AI suggestion can add a hypothesis. The plan
must still work offline without AI.

## Reuse across machines and languages

| Question | Record |
| --- | --- |
| What changed? | Versioned input and output schemas, declared and observed values, and readable differences |
| Is the work equivalent? | A [task fingerprint](https://moonrockz.github.io/mission-control#task-fingerprint) covering the definition, relevant inputs and comparison rules |
| Where are the bytes? | A result lookup by fingerprint and a separate [content address](https://moonrockz.github.io/mission-control#content-address) for each stored object |
| May we rely on them here? | Verify bytes, identity, provenance, destination policy and remaining qualification work |

Use a [file set](https://moonrockz.github.io/mission-control#file-set)
for sources and generated files. Include additions, removals and meaningful
relative names. Combine directory entries in deterministic Merkle trees.
Preserve ordered compiler arguments. Ignore timestamps or checkout roots
only when the task allows it. Include toolchain, target, profile and
relevant environment. Keep secret values out of persisted records.

Delegate incremental compilation to tools that understand it. Verify
reported digests or hash the output. Manage reuse at factory level only
where the inputs are sufficiently known. A single task may delegate
compilation and store the resulting archive separately. Leave operations
with external effects such as publication uncached. Recheck policy
on a policy change. Rebuild only when the existing output cannot qualify.

Start with local storage and no setup. Make budgets, eviction and retention
explicit. Seek an owner decision before adding costly retention or remote
infrastructure. Keep signed release material independent of disposable
cache entries.

## Where to try it

- **Reference integrations.** Use sbt 2.x for a self-build and MoonBit
  for a second ecosystem. Exercise native, JS, Wasm and Wasm GC separately.
  Identify native OS and architecture. Compose existing mise, moonx and Bun steps.
- **Experimental integration.** Try [Anomaly's Blood](https://github.com/anomalyco/blood)
  for definition-level test selection. Compare the requested scope, listed
  tests and actual run. Its typed effects may inform capability declarations.
  Consider Blood for task authoring as well as a build target.
  Enforce permissions in the host. [Evidence and limits](../evidence/factory-tools.md)
  identify what remains untested.
- **Other consumers.** Keep Zig, TypeScript, generic commands and externally
  controlled Jenkins pipelines viable. Dagger can supply execution where
  available. No container service is required to plan a local build.

## Implementation choices still open

Use Scala and Kyo in the engine. Try contextual parameters for authoring
and existing effects for environment, errors and resources. Consider
`ArrowEffect` for typed operations with multiple interpreters and
`ContextEffect` for scoped context. Keep graph construction separate from
execution. Evaluate Kyo Schema for records and diffs. Equivalence still
needs explicit domain rules.

Compare [Cake](https://cakebuild.net/), [MSBuild](https://github.com/dotnet/msbuild),
[Mill](https://mill-build.org/) and [Fallout](https://github.com/Fallout-build/Fallout)
when trying the DSL. Explore compatibility with
[Bazel remote APIs](https://github.com/bazelbuild/remote-apis) before
choosing a storage protocol. Wire encoding, SDK order, sandboxing, remote
execution and a separate storage library remain open.

Start with the [proposed requirements and planned checks](../requirements/factory-map.md).
Keep the shared contracts here and implementation work in
[auto-mate](https://github.com/moonrockz/auto-mate).
