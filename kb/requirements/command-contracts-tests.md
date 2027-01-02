---
type: Test Plan
title: Check command parity across interfaces
description: Verify registry coverage, repeat an operation in both interfaces and check permissions and effects.
owner: Suite maintainers
status: draft
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#test-plan
environment: A pinned Mission Control build, its CLI and UI, a disposable workspace and identities with read-only and write access.
---

# Check command parity across interfaces

**Planned verification.** Run these cases for each implementation against
the [product requirements](command-contracts.md). Record the build, contract
version, operation ID, CLI invocation, UI action, workspace revision and
effective permissions. Use equivalent clean copies for state-changing runs.

## Cases

1. **Check coverage in both directions.** Inventory user-facing commands and UI actions independently. Resolve each to its registered contract and handler, then follow every registry entry back to its CLI and UI paths. Check the schemas and policy metadata. In a test copy, remove an entry, duplicate an identifier and point a UI action to the wrong operation. Each defect must be detected.
2. **Discover without executing.** List and inspect a permitted operation in each interface. Compare its machine-readable description with the accepted contract. Confirm discovery has no command effects. Change a display label or use a CLI alias and check that the same identifier and version still resolve.
3. **Repeat a read.** Use the [Harbor Desk comparison](../examples/harbor-desk.md) as an example. Start in the UI with Bot and Human agent, then reproduce the request in the CLI. Both must reach the pilot review and only Human agent must reach the Premium promise. Compare term IRIs, paths and evidence, including the source of the promise. Start from the CLI with an unknown term and reproduce the same error in the UI. Check the input files remain unchanged.
4. **Check a write.** In a disposable workspace, attempt the same dictionary edit from each interface and by direct invocation. With read-only access expect denial and unchanged state. With write access and any required confirmation, expect the same single change on each fresh copy. If an external adapter exists, check that it cannot call an operation excluded by policy.

5. **Compare implementations.** Repeat case 3 on two implementations that support the same contract version. Compare the operation identity, defaults, term IRIs, shared effects and error category. Allow different checkout paths and presentation. An unsupported version must be identifiable before a caller relies on the result.

## Record the result

Repeat the relevant read or write cases for each operation. Compare
structured results and observed effects. Preserve any ordering defined by
the contract. Capture separate observations for CLI, UI and registry,
including missing interfaces and untested cases. Mark a one-interface
implementation as partial and a conflicting result as a failure. Keep
the [coverage map](command-contracts-map.md) separate from execution evidence.
