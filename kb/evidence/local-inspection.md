---
type: Implementation evidence
title: What a local checkout reveals before setup
description: Compare the current auto-mate inspector with the declarations in Mission Control's MoonBit and mise files.
owner: Suite maintainers
revision: 9b59f9ba167420f6776812c77440755a26680ed0
method: Local CLI runs and separate static reads of pinned Git blobs with Python 3.14.7 tomllib on 2026-12-31.
evidence_ref: https://github.com/moonrockz/auto-mate/blob/9b59f9ba167420f6776812c77440755a26680ed0/src/main/scala/moonrockz/factory/BuildFiles.scala
limits: The inspector reported filenames. The independent manifest reads establish declarations only. No task execution, effective tool configuration or reuse was verified.
---

# What a local checkout reveals before setup

## What the CLI reported

From auto-mate at `9b59f9b`, run `sbt "run inspect DIRECTORY"` with each
directory below. The MoonBit checkout (`moonrockz/mission-control`) was at
[929a9fb](https://github.com/moonrockz/mission-control/tree/929a9fb06c8f1aa948543cefaf01eb9d0d08cf60).

| Directory | Reported files |
| --- | --- |
| Mission Control root | `moon.mod` and `moon.work` (MoonBit) |
| Mission Control's `apps/web` | `moon.mod` (MoonBit) |
| auto-mate root | `build.sbt` (sbt) |

The CLI did not report mise tasks or connect the module to its workspace.
Running sbt loaded the auto-mate build itself.

## What the files declared

A separate read of the MoonBit implementation at
[a015fac2](https://github.com/moonrockz/mission-control/tree/a015fac2f6c16783c28228e313d78d1080a57e0c)
found 22 members in [moon.work](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/moon.work),
including `./apps/web`. The [mise file](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.config/mise/config.toml)
contained 107 entries under `tasks`. Three entries had a `depends` key.
One was `web:bundle`, which listed `web:assets`.

These counts cover one configuration file. Scripts may introduce further
dependencies. The [proposed preview](../designs/task-graphs.md#what-can-i-learn-before-setup)
would keep that uncertainty visible.

## Which tasks already have a separate implementation?

At the same Mission Control revision, 91 of the 107 entries used a single
`run` string of the form `moonx scripts/<name>.mbtx` with optional arguments.
They referenced **50 distinct scripts**. Of those 91 entries, 78 contained
only `description` and `run`. These counts describe the configuration.
They say little about dependencies inside a script.

- [The asset generator](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/scripts/web-assets.mbtx#L203-L238)
  uses a temporary file and compares the generated source in check mode.
- [The lint script](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/scripts/lint.mbtx#L47-L54)
  calls mise again to run two more tasks.

The [migration proposal](../designs/factory.md#move-one-task-at-a-time)
uses these examples to separate scheduling from the work a script performs.
