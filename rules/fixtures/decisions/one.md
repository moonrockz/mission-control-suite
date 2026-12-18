---
title: one
description: Decision rule example.
type: ADR
owner: Test team
status: stable
decision-status: accepted
---

# one

## Context and Problem Statement

Reviewers need to repeat a check without a connection.

## Decision Drivers

- Repeat reviews offline.
- Keep rules up to date.

## Considered Options

- Pin a copy

## Decision Outcome

We chose option "Pin a copy", because reproducing a review offline matters more than receiving changes immediately.

### Consequences

- Good, because reviewers can work offline.
- Bad, because they must check for updates.

### Confirmation

Replay a review without a network connection.

## Pros and Cons of the Options

### Pin a copy

- Good, because inputs stay available offline.
- Bad, because updates need a manual step.
