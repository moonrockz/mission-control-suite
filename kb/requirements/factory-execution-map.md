---
type: Requirement map
title: Trace the execution requirements
description: Follow a shared browser check from its execution policy to server readiness and shutdown.
owner: Suite maintainers
status: draft
---

# Trace the execution requirements

Start with [cases 13 through 15](factory-tests.md#can-we-install-and-invoke-the-right-tools)
to trace installation, tool selection and invocation.

Two browser suites can share a server while each needs a fresh test.
[Case 16](factory-tests.md#can-two-browser-suites-share-a-live-server)
checks which work may be shared. Case 17 checks when the server can
accept requests and who may stop it. Both are planned checks.

See the [factory map](factory-map.md) for the related history and
cancellation checks in case 4.

[Case 18](factory-tests.md#did-the-result-cover-the-latest-edit) follows a
local edit while a browser check is running. The session groups requests
while each result stays linked to its own inputs.

[Case 19](factory-tests.md#can-a-task-change-runners) checks how a team
can move an existing verification task to auto-mate and switch back.

## Relationships

| Source | Relation | Target |
| --- | --- | --- |
| [factory-13](factory-erd.md) | refines | [build-4](factory-prd.md) |
| [factory-14](factory-erd.md) | refines | [build-5](factory-prd.md) |
| [factory-15](factory-erd.md) | refines | [build-5](factory-prd.md) |
| [Case 13](factory-tests.md) | verifies | [factory-13](factory-erd.md) |
| [Case 14](factory-tests.md) | verifies | [factory-14](factory-erd.md) |
| [Case 15](factory-tests.md) | verifies | [factory-15](factory-erd.md) |
| [factory-16](factory-erd.md) | refines | [build-7](factory-prd.md) |
| [factory-17](factory-erd.md) | refines | [build-7](factory-prd.md) |
| [factory-17](factory-erd.md) | depends-on | [factory-16](factory-erd.md) |
| [Case 16](factory-tests.md) | verifies | [factory-16](factory-erd.md) |
| [Case 17](factory-tests.md) | verifies | [factory-17](factory-erd.md) |
| [factory-18](factory-erd.md) | refines | [build-8](factory-prd.md) |
| [Case 18](factory-tests.md) | verifies | [factory-18](factory-erd.md) |
| [factory-19](factory-erd.md) | refines | [build-9](factory-prd.md) |
| [Case 19](factory-tests.md) | verifies | [factory-19](factory-erd.md) |
