---
type: Milestone
title: Promote verified bytes to Stable
description: A release owner can promote an optimized artifact and finish remaining targets safely.
owner: Suite maintainers
id: promote-verified-bytes
workstream: /delivery.md
status: draft
---

# Promote verified bytes to Stable

**Proposed outcome.** A release owner [inspects readiness](readiness.md), selects an eligible optimized Insiders candidate, requests promotion and resumes after one target is interrupted.

## Conditions

- A green assessment alone cannot start promotion. The owner can inspect the exact candidate before acting.
- Missing or invalid identity, integrity or provenance blocks promotion even when a waiver is requested.
- Stable requires smoke evidence by default. An authorized exception leaves its scope, reason and actor visible.
- The published bytes for each target match its qualified digest. Retrying a failed target leaves completed targets intact. The release shows what remains until the full target set is available.
- The owner can identify the previous verified distribution and restore access to it without overwriting release history.

## Evidence to collect

Keep the request, source and destination digests, provenance checks, smoke results or waiver, failed attempt, retry and rollback exercise. Record the owner decision separately. This [delivery policy](../decisions/delivery.md) supplies the criteria. The milestone authorizes no publication.
