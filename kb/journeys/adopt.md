---
type: User journey
title: Adopt a document rule
description: A project owner checks one document without adopting a whole process.
---

# Adopt a document rule

A project owner already keeps decisions in Markdown. They want each Architecture Decision Record (ADR) to name the person or team who can revisit it.

```mermaid
flowchart TD
    Owner(["Project owner finds the shared ADR definition"])
    Owner --> Rule["Apply the owner rule to ADRs"]
    Rule --> Missing["ADR without an owner"]
    Rule --> Other["Unrelated document"]
    Missing --> Fix["See the error and add the team"]
    Fix --> Clear["Rerun and confirm the error clears"]
    Other --> Unchanged["No owner required"]
    Clear --> Goal(["The rule targets only ADRs"])
    Unchanged --> Goal
```

## Check the rule on two documents

1. Look up Architecture Decision Record in the [shared vocabulary](../decisions/0001-share-artifact-kinds-by-identifier.md). Compare it with the team's current usage.
2. Copy the owner rule into the project. Select the local document type and choose a severity and weight.
3. Run the rule against a decision with no owner. Inspect the finding and add the responsible team.
4. Run the same check again. Confirm that an unrelated document still needs no owner.

The [adoption milestone](../milestones/adopt.md) describes the evidence to keep.
