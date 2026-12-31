---
type: Requirement map
title: Trace the execution requirements
description: Follow a shared browser check from its execution policy to server readiness and shutdown.
owner: Suite maintainers
status: draft
---

# Trace the execution requirements

Two browser suites can share a server while each needs a fresh test.
[Case 16](factory-tests.md#can-two-browser-suites-share-a-live-server)
checks which work may be shared. Case 17 checks when the server can
accept requests and who may stop it. Both are planned checks.

See the [factory map](factory-map.md) for the related history and
cancellation checks in case 4.

## Relationships

| Source | Relation | Target |
| --- | --- | --- |
| [factory-16](factory-erd.md) | refines | [build-7](factory-prd.md) |
| [factory-17](factory-erd.md) | refines | [build-7](factory-prd.md) |
| [factory-17](factory-erd.md) | depends-on | [factory-16](factory-erd.md) |
| [Case 16](factory-tests.md) | verifies | [factory-16](factory-erd.md) |
| [Case 17](factory-tests.md) | verifies | [factory-17](factory-erd.md) |
