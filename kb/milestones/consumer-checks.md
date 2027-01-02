---
type: Milestone
title: Review checks for an exact consumer and producer
description: A maintainer can tell which revision pairs were checked and which still need evidence.
id: consumer-checks
owner: Suite maintainers
workstream: /delivery.md
products:
  - /products/mission-control.md
  - /products/software-factory.md
status: draft
---

# Review checks for an exact consumer and producer

**Proposed outcome.** An Eleven19 maintainer can decide whether a new
plug-in needs another test with an existing host. Use the
[Extism example](../mission-control-roadmap.md) and a second project's check.

## Conditions

- From a [predicted effect](consumer-impact.md), identify the exact producer, consumer, inputs and command to check. Preview an [auto-mate task](../designs/task-model.md) before any authorized run.
- Compare results from the task and a project's existing command or CI job. Trace each observation to the runner, toolchain, revisions and artifact digest.
- Show a failure, a passing retry and an untested pair together. Replacing the host or plug-in leaves the old result attached to the original pair.
- Identify the next missing check offline. Opening a result neither reruns it nor approves an upgrade.

## Evidence to collect

Save the plan, both execution records, the artifact identities and the
maintainer's explanation of what remains untested. Include a case where
two files have the same name but different contents.
