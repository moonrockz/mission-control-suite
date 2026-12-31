---
type: PRD
title: Know what a build will change
description: Let developers and release owners inspect a plan and decide which outputs and permissions they can rely on.
owner: Suite maintainers
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#prd
status: draft
outcome: A contributor can explain the planned work and control local copies while a release owner can identify missing evidence and authority.
---

# Know what a build will change

**Proposed product requirements.** A maintainer changes the web version,
previews the work and refreshes a development installation. A release
owner then asks whether the same archive can be signed. An answer must
show what changed, who can act and what remains uncertain.

## From preview to a local update

```mermaid
flowchart TD
    Ask[Choose a target] --> Plan[Inspect variants and inputs]
    Plan --> Reuse[Review usable outputs and gaps]
    Reuse --> Local[Refresh a development copy]
    Reuse --> Gate[Review signing authority and evidence]
    Gate --> Choice[Owner decides whether to proceed]
```

The journey ends with an informed choice. Publication and retention
changes require separate decisions. Start from [the coverage register](../factory-coverage.md)
or follow the [requirement map](factory-map.md).

## Requirements

### Functional requirement: build-1 Preview a change

WHEN a developer selects work across projects, Mission Control and the factory SHALL explain which variants and prerequisites the request reaches.

#### Acceptance criteria

- The developer can trace a shared output, see unresolved discovery and compare two selections before executing project code.

### Functional requirement: build-2 Keep valid work

WHEN a new revision or policy arrives, the factory SHALL explain what can be reused and what additional evidence is needed.

#### Acceptance criteria

- An unrelated edit keeps eligible bytes available. A changed embedded version or stale target forces a fresh assessment at the affected boundary.

### Functional requirement: build-3 Understand authority

WHEN an operator reviews a privileged step, Mission Control SHALL show both who could authorize it and what the environment actually enforced.

#### Acceptance criteria

- The operator can trace one signing request and distinguish an observed action, a permitted action and an unknown outcome.

### Functional requirement: build-4 Control local copies

WHEN a developer updates a generated or installed resource, the factory SHALL preserve the chosen ownership and show conflicts before a destructive change.

#### Acceptance criteria

- The developer can refresh a binary and compare a local workflow with its origin. Both remain user-owned until explicit adoption.

### Functional requirement: build-5 Use the existing toolchain

WHEN a team opens a project, the factory SHALL explain what tools are usable and what action would be needed to satisfy missing requirements.

#### Acceptance criteria

- The team can inspect a proposed invocation, see provider limits and use a binding in an application without installing the factory runtime.

### Non-functional requirement: build-6 Start offline

WHILE remote services are unavailable, the factory SHALL support planning from supplied local descriptions and identify what it cannot establish.

#### Acceptance criteria

- A developer can start without CI credentials, an AI service or a daemon. The preview causes no installs or workspace writes.
- An existing project needs no initialization or auto-mate definition to show supported local declarations and unresolved questions.

### Functional requirement: build-7 Run checks against a live service

WHEN a developer runs checks against a service, the factory SHALL explain when the checks can start and how cancellation affects other users of the service.

#### Acceptance criteria

- A developer can see why two checks can share a live server, when a fresh observation is required and who may stop the server.

### Functional requirement: build-8 Check the latest local edit

WHEN a developer edits a file during a local check, the factory SHALL explain whether the result covers the current work and what remains to verify.

#### Acceptance criteria

- The developer can distinguish a check of an earlier edit from a current result and see when the available evidence is insufficient.
- The first preview works on one machine without starting a background service or changing the checkout.

### Functional requirement: build-9 Adopt automation one task at a time

WHEN a team moves an existing task to auto-mate, a contributor SHALL be able to identify which implementation will run and continue using unrelated tasks unchanged.

#### Acceptance criteria

- The team can compare a candidate with the existing task before switching and restore the previous route independently.
- The standalone CLI and Mission Control explain the same selection given the same project, inputs and permissions.
