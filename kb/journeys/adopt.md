---
type: User journey
title: Adopt a document rule
description: A project owner checks one document without adopting a whole process.
---

# Adopt a document rule

A project owner already keeps decisions in Markdown. They want each decision to name the person or team who can revisit it.

1. Look up Architecture Decision Record in the [shared vocabulary](../decisions/0001-share-artifact-kinds-by-identifier.md). Compare it with the team's current usage.
2. Copy the owner rule into the project. Select the local document type and choose a severity and weight.
3. Run the rule against a decision with no owner. Inspect the finding and add the responsible team.
4. Run the same check again. Confirm that an unrelated document still needs no owner.

The [adoption milestone](../milestones/adopt.md) describes the evidence to keep.
