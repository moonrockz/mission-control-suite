---
type: Milestone
title: Run a verified Linux download
description: A Linux user gets a working Insiders download without waiting for another platform.
id: linux-insiders-download
owner: Suite maintainers
workstream: /delivery.md
---

# Run a verified Linux download

**Target outcome.** See the [workflow inspection](../evidence/workflows-473db45b.md) for the verified scope of the existing definitions.

## Journey

A Linux user chooses an Insiders build, downloads it and checks what they received before running it.

## Conditions

- The user can select a specific revision and see which targets and browser checks are pending or waived.
- The Linux download works while macOS is still pending. Its checksum and provenance match the chosen artifact.
- The installed command runs and reports the expected version.

## Evidence to collect

Record the page revision, target, artifact digest and verification output. A broken link keeps this milestone open even if the build passed. Retry from the page and link the new observation to the failed one. See the [delivery decisions](../decisions/delivery.md).
