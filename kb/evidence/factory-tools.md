---
type: Implementation evidence
title: What the build tools revealed
description: A MoonBit reference query missed an indirect test and sbt reported a verifiable JAR digest.
owner: Suite maintainers
revision: af3b75f8ee8b0b2be82e58b08a2c8ec3a400dc5b
method: Local macOS arm64 inspection and disposable MoonBit module, 2026-12-29.
evidence_ref: src/main/scala/moonrockz/factory/BuildFiles.scala
limits: The factory identified files. Separate tool invocations exercised references and outputs. No integration, remote cache or skip decision was verified.
---

# What the build tools revealed

At [this auto-mate revision](https://github.com/moonrockz/auto-mate/tree/af3b75f8ee8b0b2be82e58b08a2c8ec3a400dc5b),
`sbt "run inspect ."` reported `build.sbt (sbt)`. Pointing the command at
the probe below reported `moon.mod (MoonBit)`. The remaining observations
came from the tools directly. They inform the [task graph design](../designs/task-graphs.md).

## Can MoonBit identify affected tests?

One query found a direct test and a call from a helper. Changing the
function broke **two** tests. Following the helper exposed the other one.

Use Moon `0.1.20261126` (`ccd306a`) and moonc `1.0.0-rc1+3c0520448`
from [Mission Control's pin](https://github.com/moonrockz/mission-control/blob/929a9fb06c8f1aa948543cefaf01eb9d0d08cf60/.config/mise/config.toml).
Run `moon new --user example --name probe probe` in a temporary folder.
Inside the new project replace `probe.mbt` with these definitions.

```moonbit
///|
pub fn amount() -> Int {
  1
}

///|
pub fn total() -> Int {
  amount() + 1
}
```

Replace `probe_wbtest.mbt` with the two white-box tests.

```moonbit
///|
test "direct" {
  assert_eq(amount(), 1)
}

///|
test "indirect" {
  assert_eq(total(), 2)
}
```

| Command | Observation |
| --- | --- |
| `moon ide find-references amount --target js --json` | One call in `total` with `is_test=false` and one in the direct test with `is_test=true` |
| `moon ide find-references total --target js --json` | One reference in the indirect test with `is_test=true` |
| `moon test --target js` | Both passed. After changing the return value of `amount` to 2, both failed. |

The query returned locations. We identified the enclosing function and
test names from source. This example establishes a limit of one lookup.
It does not establish complete traversal across packages, generated code,
dynamic dispatch or other targets.

## What can we recover from a warm build?

On the original probe, run `moon build --target js --release --frozen --output-json`
twice. Moon ran two tasks and then reported no work. Both invocations
reported the same executable path, package and backend. Replacing `js`
with `wasm`, `wasm-gc` and `native` produced separate artifact records.
Both Wasm variants used the filename `main.wasm`. Keep the backend.

In that checkout with sbt 2.1.2 and Java 25.0.1, `sbt "show Compile / packageBin"`
reported six local disk cache hits and a 33,356-byte JAR reference.
Running `shasum -a 256` on the JAR matched the reference.

```text
cd1263dbf6a5fbca1756a986db4461c37b60b0b0dadc1357c124fc9c4c753384
```

A warm invocation gives no assurance that a different checkout can restore
those bytes or that any verification ran.

## Blood remains a research lead

Anomaly's [compiler workflow](https://github.com/anomalyco/blood/blob/dev/docs/compiler-workflow.md)
documents `blood test --list std.bytes.next_line` for finding tests that
reach a definition. The [CLI notes](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md)
describe selection limits. We reviewed documentation only. Pin the compiler
and reproduce the direct and indirect example before comparing coverage
or recording cache behavior. No Blood compiler was run.
