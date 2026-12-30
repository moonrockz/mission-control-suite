---
type: Implementation evidence
title: What the factory experiments established
description: Read the limits of the Kyo, Safe Scala, shell, toolchain and CLI description experiments.
owner: Suite maintainers
revision: af3b75f8ee8b0b2be82e58b08a2c8ec3a400dc5b
method: Local disposable Scala compilations, shell argument probes and tool metadata inspection on macOS arm64.
evidence_ref: https://github.com/moonrockz/mc-factory/blob/af3b75f8ee8b0b2be82e58b08a2c8ec3a400dc5b/build.sbt
limits: The revision pins the reference project only. No production adapter, security certification or cross-platform equivalence was tested.
---

# What the factory experiments established

**Exploration evidence.** These are observations from disposable probes
during the design discussion. The revision below identifies the factory
build settings used for comparison. The probes were outside that repository.
They add no commands to the released CLI. See also the
[MoonBit and sbt measurements](factory-tools.md).

## Could Scala declarations preserve parallel work?

On Scala 3.9.0 with Kyo Direct 1.0.0-RC7 a helper named `declare` emitted
a node through `Emit` and returned a typed reference. The test collected
the nodes, swapped the independent declarations and compared the sorted
node lists and final output reference.

```text
compile     []
bundleWeb   []
packageApp  [compile, bundleWeb]
result      packageApp
```

Both orders gave the same dependencies. This supports the distinction
between sequencing declarations and scheduling tasks. It proves neither
concurrent execution nor serialization of arbitrary closures. The sample
was intentionally small. The [task design](../designs/task-model.md)
keeps execution separate.

## What could Safe Scala restrict?

Compile this selector with Scala 3.9.0, `-experimental` and
`-language:experimental.safe`. Use a separate compilation for the trusted host.

```scala
trait Snapshot:
  def changed(module: String): Boolean

def select(snapshot: Snapshot^): List[String] =
  if snapshot.changed("web") then List("web:bundle") else Nil
```

| Probe | Observation |
| --- | --- |
| Compile the selector with the supplied snapshot | Accepted |
| Reference `System.getenv` or `java.nio.file.Files.readString` directly | Rejected in Safe Mode |
| Compile the Kyo Direct and Emit sample in ordinary mode | Accepted |
| Compile the same Kyo sample in Safe Mode | Rejected references including Kyo runtime internals |
| Feed the separately compiled selector to a trusted Kyo host | A web change emitted `web:bundle`. A docs change emitted no task. |

[Scala 3.9 Safe Mode](https://scala-lang.org/api/3.9.0/docs/experimental/capture-checking/safe.html)
is experimental. This exercised a narrow API, not hostile plugin isolation.
It established no process, network, dependency or resource guarantees.
See [authority limits](../designs/factory-authority.md).

## Which arguments reached a process?

On macOS, the probes used an external argument printer under Bash, Zsh
and PowerShell 7.7. Each form was passed as written. These were shell
tests, independent of the proposed selector parser.

| Argument | Observation |
| --- | --- |
| `server:compile@backend=wasm,profile=release` | One intact argument in all three |
| `'server:compile{backend=wasm,profile=release}'` | One intact argument in all three |
| `server:compile{backend=wasm,profile=release}` | Bash and Zsh expanded it into two words. PowerShell rejected the expression. |
| `server:compile{backend=wasm}` | Passed through Bash and Zsh. PowerShell interpreted a script block. |

An earlier unquoted bracket selector also failed in Zsh. Keep quoted
expressions in [query examples](../designs/task-selection.md).
Windows-native process argument handling remains unverified.

## Effective toolchains

The local sbt launcher lived under a `1.12.5` installation. Running
`sbt -batch 'show sbtVersion'` in the [factory checkout](https://github.com/moonrockz/mc-factory/blob/af3b75f8ee8b0b2be82e58b08a2c8ec3a400dc5b/project/build.properties)
reported sbt 2.1.2 on Java 25.0.1. The launcher path alone would have
given the wrong build version.

The [MoonBit installation instructions](https://github.com/moonrockz/mission-control/blob/929a9fb06c8f1aa948543cefaf01eb9d0d08cf60/.config/mise/config.toml)
call for completing the core library installation. The checked local
toolchain contained `lib/core`. No clean-machine installation was tested.

## CLI generation

With mise 2026.12.4 and Usage 6.11.1, compare the full description with a
standalone excerpt of the `which` command. The first pipeline below is
expected to fail for these versions.

```sh
mise usage | usage generate json -f -
mise usage | sed -n '/^cmd which /,/^}/p' | usage generate json -f -
```

- The excerpt preserved a read effect and the conflict between `--plugin`
  and `--version`. The full conversion rejected `complete` under `arg`.
- A separate Scala 3.9.0 probe using [Kdl4J](https://github.com/kdl-org/kdl4j)
  parsed 79 top-level commands and six such completion nodes. Omitting
  those nodes in a disposable comparison let Usage convert the copy.
- The comparison narrows the failure to the reader's interpretation.
  Removing data loses completion semantics and is unsuitable as an importer.
  No portable Scala parser, SDK or command parity was demonstrated.

The [integration design](../designs/factory-tools.md) keeps syntax,
command semantics and execution authority separate.
