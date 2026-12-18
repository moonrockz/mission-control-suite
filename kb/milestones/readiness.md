---
type: Milestone
title: Explain readiness for one download
description: A reviewer can trace a target to its checks, gaps and decision authority.
owner: Suite maintainers
id: explain-download-readiness
workstream: /delivery.md
status: draft
---

# Explain readiness for one download

**Proposed outcome.** A reviewer opens the [Linux download](download.md) in Mission Control, selects a digest and asks what would prevent promotion.

## Conditions

- The reviewer sees the source revision, build identity, digest, producer and applicable policy. Each reused check explains why its inputs and trust match.
- A WebKit failure stays visible beside successful Chromium evidence. A queued macOS job, a cancelled run and a waiver are distinguishable.
- The reviewer can identify who made a decision, including an external pipeline. A score or a passed check never appears as owner approval.
- If the target revision advances, the reviewer can see which evidence still applies and which interactions need a new check.

## Evidence to collect

Link each case to the digest, policy revision, task results and observed view. Include one stale result and one interrupted run. Ask the owner to verify the explanation before recording the outcome. The [reuse experiment](../proposals/reuse.md) is one possible source of evidence.
