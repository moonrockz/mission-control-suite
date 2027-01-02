---
type: PRD
title: Recover when a running Mission Control gets in the way
description: Explain why an installation is stuck, and repair only what is safe to repair, in every Mission Control implementation.
owner: Suite maintainers
status: draft
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#prd
outcome: A person whose command fails after an upgrade can see the cause and get back to work without searching for hidden files or losing work.
---

# Recover when a running Mission Control gets in the way

Maya upgrades Mission Control and opens her project. The command fails with
a message about a reply it does not know. Nothing is wrong with her project.
The service she started last week is still running the earlier version, and
two agents are still working in it.

She needs to know three things: what is in the way, what it is doing now and
which step is safe.

**Product requirement.** This applies to every version of
[Mission Control](../products/mission-control.md), including MoonBit,
Scala, Blood and future implementations. It describes what a person can
rely on. Each implementation chooses its own files, protocol and language.

## Words used here

- An **instance** is one separate copy of Mission Control on a machine, with its own state.
- A **service** is a Mission Control process that keeps running after the command that started it ends.
- **Runtime files** exist only to run the service, such as a record of its address. **User data** is everything a person would miss, such as projects, settings, credentials and knowledge.
- **Active work** is work that stopping the service would interrupt, such as an agent's turn or a request that is still running. It includes work that has been accepted and is still starting. An open window with nothing running is not active work.

## Requirements

### Functional requirement: recovery-1 Diagnose without changing anything

Each implementation SHALL provide a diagnosis of its installation and the selected instance that leaves both unchanged.

#### Acceptance criteria

- Each check has a stable identifier, a status, what was found and, when something needs attention, the next step. A machine-readable result carries the same information.
- A caller can tell from the exit status whether anything is broken. A warning alone does not count as broken.
- The diagnosis works while the service is stopped, silent or a different version.
- A check that could not be completed says so. It never appears as healthy. An implementation without a service or saved instance state reports those checks as not applicable.

### Functional requirement: recovery-2 Identify what is running

WHEN a service of the selected instance is running, the diagnosis SHALL identify its implementation, version and build and compare them with the program the person ran.

#### Acceptance criteria

- The result distinguishes the same build, an older one, a newer one, a different build whose order is unknown, a service that does not answer and a record in a newer format.
- Versions and build numbers are ordered only within one implementation. MoonBit 0.20 and Blood 0.20 are different programs.
- Two builds with the same version and different source are reported as different when the builds can be identified. When a service does not report its build, the order is unknown.
- When version and build number point in opposite directions, the order is unknown.

### Functional requirement: recovery-3 Explain a mismatch where it is met

IF a command fails because the service does not know the request or the program cannot read the reply, THEN the implementation SHALL name both versions and the next step in that failure.

#### Acceptance criteria

- The message names the operation that failed and a command the person can copy, including the instance when it is not the default.
- An older service leads to repair when the repair can act. If it would refuse, the message names the explicit stop command instead and says that stopping ends active work. A newer service leads to upgrading the program. No message suggests deleting files.

### Functional requirement: recovery-4 Repair only what is safe

WHEN a person asks for a repair, the implementation SHALL change only the selected instance and SHALL limit itself to stopping an older idle service and removing abandoned runtime files.

#### Acceptance criteria

- A service is stopped only when it belongs to the same implementation, is known to be older and reports no active work. The check for active work and the stop happen as one step, so work that starts in between is not lost.
- When active work is present or cannot be determined, the service keeps running. The result says why and names the explicit stop command.
- Runtime files are removed only while the repair holds exclusive ownership of the instance. A record that explains why the last start failed is reported and kept.
- User data stays byte for byte the same, even when it is damaged. The repair uses no network and installs no update.
- The result lists each change, each refusal and the condition after the repair. Repeating the repair changes nothing more.

### Non-functional requirement: recovery-5 Keep instances and authority separate

Diagnosis and repair SHALL affect no instance other than the selected one and SHALL require the same authority as the underlying operations.

#### Acceptance criteria

- Instances can run different versions on purpose. A healthy neighbor with another version is not reported as a problem.
- No option that forces a different repair widens what an instance repair may stop or delete.
- Diagnosis and repair are product operations. They follow the [shared command contract](command-contracts.md), and a missing interface is recorded as partial coverage. At least one interface works without the service.

## Where each implementation stands

Read from source on 2 January 2027. This is not evidence of runtime behavior.

| Implementation | What can get in the way | Applies now | Intent |
| --- | --- | --- | --- |
| [MoonBit at 96538e5](https://github.com/moonrockz/mission-control/tree/96538e51) | A background service for each instance. `doctor` checks configuration and repository setup but not the service. | All five | [Checks and repairs of an instance](https://github.com/moonrockz/mission-control/tree/main/openspec/changes/add-doctor-instance-repair) |
| [Blood at 0f515eb](https://github.com/moonrockz/mission-control-blood/tree/0f515eb) | A browser session that lives as long as its command. It reads page files from disk on each request, so a new page can meet an older session. No diagnosis or version command was found. | recovery-1, and recovery-2, 3 and 5 between the page and its session | [Recover from a stuck Blood session](https://github.com/moonrockz/mission-control-blood/blob/main/kb/requirements/instance-recovery.md) |
| [Scala at ed19eeb](https://github.com/moonrockz/mission-control-scala/tree/ed19eeb) | Nothing keeps running. It is an offline command. No diagnosis or version command was found. | recovery-1 and recovery-5. All five with the [planned JVM server](../milestones/mc-scala-p1.md). | [Recover when Mission Control gets in the way](https://github.com/moonrockz/mission-control-scala/blob/main/docs/instance-recovery.md) |

An implementation takes on every requirement in the first release of a
service that outlives its command. A service that ships without identity,
active work and an idle stop cannot be repaired safely by a later version.

## Verification

Use the [shared checks](instance-recovery-tests.md) and
[requirement map](instance-recovery-map.md) for each implementation and
revision. Keep the observed results with the implementation that produced them.
