---
title: three
description: Decision rule example.
type: ADR
owner: Test team
status: stable
---

# three

## Context

Reviewers need to repeat a check without a connection.

## Options considered

| Option | Benefit | Cost or risk | Outcome | Reason |
| --- | --- | --- | --- | --- |
| Pin a copy | Works offline | Manual updates | Chosen | Preserves the reviewed input |
| Fetch on demand | Always current | Requires a network | Rejected | Fails on a disconnected laptop |
| Copy by hand | Simple setup | Changes go unnoticed | Rejected | Cannot identify the reviewed version |

## Accepted decision

Keep a pinned copy of the rules.

## Rationale

Reproducing a review offline matters more than receiving changes immediately.

## Consequences

Reviewers can work offline but must check for new versions.
