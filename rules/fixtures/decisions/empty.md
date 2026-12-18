---
title: empty
description: Decision rule example.
type: ADR
owner: Test team
status: stable
---

# empty

## Context and Problem Statement

TODO

## Decision Drivers

- Repeat reviews offline.
- Keep rules up to date.

## Considered Options

- Pin a copy
- Fetch on demand

## Decision Outcome

```text
We chose option "Pin a copy", because an example is not an outcome.
```

### Consequences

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
