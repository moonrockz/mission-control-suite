---
title: missing-consequence
description: Decision rule example.
type: ADR
owner: Test team
status: stable
decision-status: accepted
---

# missing-consequence

## Context and Problem Statement

Reviewers need to repeat a check without a connection.

## Decision Drivers

- Repeat reviews offline.
- Keep rules up to date.

## Considered Options

- Pin a copy
- Fetch on demand

## Decision Outcome

We chose option "Pin a copy", because reproducing a review offline matters more than receiving changes immediately.

We rejected option "Fetch on demand", because a disconnected laptop cannot download the rules.

### Other notes

- Good, because reviewers can work offline.
- Bad, because they must check for updates.

### Confirmation

Replay a review without a network connection.

## Pros and Cons of the Options

### Pin a copy

- Good, because inputs stay available offline.
- Bad, because updates need a manual step.

### Fetch on demand

- Good, because rules stay current.
- Bad, because the review needs a connection.

## More Information

### Decision Confidence

Medium, because a local replay succeeded but we have yet to try a disconnected machine.

### Assumptions

- Reviewers can keep an approved copy on disk.

### Reconsideration Triggers

- If a disconnected review cannot load its rules, then maintainers should revisit the packaging.
