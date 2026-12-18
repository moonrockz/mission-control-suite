---
title: three
description: Decision rule example.
type: ADR
owner: Test team
status: stable
decision-status: accepted
---

# three

## Context and Problem Statement

Reviewers need to repeat a check without a connection.

## Decision Drivers

* Repeat reviews offline.
* Keep rules up to date.

## Considered Options

* Pin a copy
* Fetch on demand
* Copy by hand

## Decision Outcome

We chose option "Pin a copy", because
reproducing a review offline matters more than receiving changes immediately.

We rejected option "Fetch on demand", because a disconnected laptop cannot download the rules.

We rejected option "Copy by hand", because we could not identify the reviewed version.

### Consequences

* Good, because reviewers can work offline.
* Bad, because they must check for updates.

### Confirmation

Replay a review without a network connection.

## Pros and Cons of the Options

### Pin a copy

* Good, because
  inputs stay available offline.
* Bad, because updates need a manual step.

### Fetch on demand

* Good, because rules stay current.
* Bad, because the review needs a connection.

### Copy by hand

* Good, because setup is simple.
* Bad, because changes can go unnoticed.

## More Information

### Decision Confidence

High, because all supported laptop images passed a disconnected review with this snapshot.

### Assumptions

- Reviewers can keep an approved copy on disk.

### Reconsideration Triggers

- If a disconnected review cannot load its rules, then maintainers should revisit the packaging.
