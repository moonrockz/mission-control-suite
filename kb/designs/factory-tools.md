---
type: Design
title: Resolve a tool and describe its invocation
description: Use existing project pins, distinguish a launcher from the effective toolchain and reuse bindings outside the factory.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Resolve a tool and describe its invocation

**Agreed direction.** A developer opens a checkout and asks whether it can
build offline. A binary on the path answers only part of the question.
A compiler may need a core library, and a launcher may select a different
version from the one in its installation path.

## Find what the selected task needs

| Stage | What to capture |
| --- | --- |
| Discover | Read existing pins and supported build markers. Identify queries that would run project code. |
| Resolve | Match a [tool requirement](https://moonrockz.github.io/mission-control#tool-requirement) to a distribution, platform and version. Explain conflicts and input sources. |
| Verify | Check the effective [toolchain](https://moonrockz.github.io/mission-control#toolchain), supporting files, native dependencies and provider evidence. |
| Provision | Ask the authorized [tool provider](https://moonrockz.github.io/mission-control#tool-provider) for missing components only when allowed. |
| Bind | Supply the resolved environment to a task without changing unrelated projects. |

A suite may need different Bun versions in different projects. Resolve
workspace, project, module and task requirements explicitly. Isolate
incompatible installations or explain the conflict. Do not silently rewrite
a project pin or mutate a global installation.

Show which tasks remain usable. Distinguish discovery, verification,
provisioning on demand, pre-provisioning, offline use and externally
managed environments. A policy may forbid downloads while permitting
approved tools already present.

## What to delegate

- [mise](https://mise.jdx.dev/dev-tools/mise-lock.html) and [proto](https://moonrepo.dev/docs/proto/plugins)
  suggest reading project pins and delegating provisioning to adapters.
- [Nix](https://nix.dev/guides/recipes/sharing-dependencies) suggests
  describing shared build and development dependencies once.
- [Coursier](https://get-coursier.io/docs/cli-overview) supplies a model
  for selecting a JVM and resolving Scala applications.
- [Dagger](https://docs.dagger.io/reference/api/container/) provides a
  possible execution environment when containers are available.

A single mandatory manager would simplify one adapter and force some teams
to duplicate their existing configuration. Delegation needs conformance
checks and honest reporting when a provider cannot verify a dependency.

## Describe work before launching it

A [tool definition](https://moonrockz.github.io/mission-control#tool-definition) describes supported commands and options. A
[tool binding](https://moonrockz.github.io/mission-control#tool-binding) builds a typed [tool invocation](https://moonrockz.github.io/mission-control#tool-invocation). Only execution
starts a process. This Scala sketch illustrates the desired separation.

```scala
val request = MoonBit.build(target = Wasm, profile = Release, frozen = true)
val preview = request.arguments
```

For the pinned probe, the intended argument vector after `moon` would be
`["build","--target","wasm","--release","--frozen","--output-json"]`.
Preserve argument order, working directory, declared environment, resource
references, requested capabilities and expected result shape. Represent
secrets by protected references. Do not persist credentials in previews.

A compiler result might expose artifacts, diagnostics, statistics and
evidence. Interpret exit status according to the tool and command. Preserve
unknown failures. Distinguish an assertion, bad arguments, an infrastructure
shutdown and a cached result before considering retries.

## Grow support incrementally

| Proposed level | What the integration adds |
| --- | --- |
| 0 · Command | Explicit executable and argument vector |
| 1 · Typed | Arguments, alternatives, validation and completion |
| 2 · Structured | Parsed diagnostics and output references |
| 3 · Incremental | Relevant inputs, fingerprints and reuse |
| 4 · Semantic | Native dependency analysis, impact queries and cache cooperation |

Advertise actual capabilities per operation. A structured build command
does not imply equivalent support for tests. Keep definitions and generated
SDKs independently usable by ordinary applications, scripts, Moon-Lander
and Mission Control. [Resource packages](factory-packages.md) can distribute
them without a full factory installation.

## Keep generation honest

Import versioned descriptions from [Usage](https://usage.jdx.dev/cli/reference/),
native metadata or handwritten definitions. Keep generated argument code
separate from maintained semantics such as output mapping, authority and
cache eligibility. Treat reported effects as claims to validate. Reject
unsupported required semantics with a diagnostic.

The [mise probe](../evidence/factory-probes.md#cli-generation) separates
parsing KDL from interpreting Usage. An optional Scala reader, platform
adapters and an independent portable implementation were explored.
Choosing [KDL](https://kdl.dev/spec/) as a preferred format, creating a
library and generating Usage from case-app remain separate questions.
Keep the first graph milestone independent of those choices.

See [checks 14 and 15](../requirements/factory-tests.md).
