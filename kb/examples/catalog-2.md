---
type: Requirement
title: Resolve terms without the publisher
description: Check offline use of the pinned catalog in two repositories.
id: catalog-2
category: Non-functional
owner: Suite maintainers
---

# Resolve terms without the publisher

WHILE the publisher is unreachable, the CLI SHALL resolve the four catalog IRIs from the committed lock and snapshot in both checkouts without a network request.

## Acceptance criteria

1. Start with clean copies of the suite and the consumer, with the CLI installed. Disable network access for the test process.
2. Verify the installed digest and look up each full IRI. Require the same digest, identifiers and preferred labels in both copies.
3. Check for attempted network access and retain the result with the two revisions.

## Traceability

[Engineering requirements](erd.md) reference this ID. The [standards installer](https://github.com/moonrockz/mission-control/blob/151757c25259145c658ecbf12e38d18289d04756/apps/openspec-ext/host/standards_install.mbt) and [test case 1](test-plan.md) describe the relevant code and check.

**Partial evidence.** The [recorded lookup](../evidence/catalog-38c552d.md) used installed copies on a connected host. Disconnected operation remains unverified.
