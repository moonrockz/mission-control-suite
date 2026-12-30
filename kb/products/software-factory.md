---
type: Product
title: auto-mate
description: Define repeatable automations, including the Moonrockz software factory.
suite: /suite.md
owner: Suite maintainers
---

# auto-mate

**Agreed direction.** [auto-mate](https://moonrockz.github.io/mission-control#auto-mate)
is the general automation product in Mission Control Suite. Its
[software factory](https://moonrockz.github.io/mission-control#software-factory)
specialization will help Moonrockz projects, including Mission Control
and Moonbase, build, verify and deliver software. The name reflects the
idea of an automated teammate that takes on repeatable work.

**Available today.** The [auto-mate repository](https://github.com/moonrockz/auto-mate)
was previously called `mc-factory`. Its
[first command identifies build files](../evidence/factory-tools.md).
We also use `mission-control` and `mission-control-tools factory` to
check the suite's knowledge and installed guidance.

Use the [coverage register](../factory-coverage.md) to distinguish
implemented behavior from agreed direction and planned checks.

## How we use it

- **Moonbase** publishes [shared resources](https://github.com/moonrockz/moonbase/blob/53d1c1c04eca37fd7ab0b8fbc9d7a7d351ea9fb9/kb/standards/shared-resources.md)
  that other projects can adopt.
- **Mission Control Suite** defines [common policy behavior](../designs/policy-contracts.md)
  and checks its own decisions with [the same tools](../evidence/policy-authoring.md).
- **Each repository** selects the rules it needs. For example, the suite
  and Mission Control Scala both pin the [Moonbase screenshot check](https://github.com/moonrockz/moonbase/blob/53d1c1c04eca37fd7ab0b8fbc9d7a7d351ea9fb9/kb/standards/ui-screenshots.md)
  at `53d1c1c` and configure their own UI paths.

See [how a build plan should work](../designs/task-graphs.md) for the
design shared by these projects.

## Charter

### Why it exists

A contributor can explain why a check runs, what evidence still applies and which steps require a decision. An OSS project should be able to start from its existing build tasks.

### Who it serves

Teams using local builds, hosted CI or an existing enterprise pipeline.

### What it does not do

It does not require a specific planning framework or take control of an external pipeline.

## Product direction

Start in Mission Control and test a second use case before extracting shared behavior. The [architecture design](../designs/factory.md) describes the intended core. The [factory roadmap](../factory-roadmap.md) proposes how to demonstrate it. For the existing workflow definitions, see the [source inspection](../evidence/workflows-473db45b.md).
