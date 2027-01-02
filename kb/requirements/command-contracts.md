---
type: PRD
title: Use the same Mission Control operations from the CLI and UI
description: Give each product operation one shared command contract, a tool registry entry and equivalent CLI and UI behavior.
owner: Suite maintainers
status: stable
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#prd
outcome: A maintainer can discover an operation in either interface and reproduce the same result, evidence and permission checks in the other.
---

# Use the same Mission Control operations from the CLI and UI

A maintainer follows an unexpected result in the UI. A teammate wants to
reproduce it from a terminal. Both need to know which operation ran, which
inputs it used and why it returned that answer.

**Product requirement.** This applies to every version of
[Mission Control](../products/mission-control.md), including MoonBit,
Scala, Blood and future implementations. It covers user-facing operations
such as comparing impact, editing a definition or recording a milestone
decision. Opening a menu, choosing a terminal color and similar presentation
controls are local to their interface.

## Requirements

### Functional requirement: command-1 Share one command contract

Each product operation SHALL have a stable identifier and a versioned, typed contract shared across implementations and interfaces.

#### Acceptance criteria

- The contract defines inputs, defaults, validation, results, errors, source references where relevant and observable effects. Implementations of the same operation agree on their meaning.
- A renamed button, CLI alias or translation keeps the operation's identity. An incompatible change is distinguishable by contract version.
- Each implementation routes CLI and UI requests to the same typed handler. Formatting text, serializing a response and drawing a view belong to the interface adapters. A UI can use an in-process handler or a service.

### Functional requirement: command-2 Register and discover tools

Each implementation SHALL maintain a canonical tool registry covering every product operation it implements.

#### Acceptance criteria

- Each operation has one entry with its identifier, version, namespace, purpose, input and output schemas, errors, effect, scope and exposure policy. The entry identifies the handler and how to reach it from the CLI and UI.
- Users can list available operations and inspect an operation in either interface without invoking it. A machine-readable description carries the same contract information.
- Aliases resolve to the same entry. A missing registration, duplicate identity or interface mapping to an unknown operation fails the coverage check.

### Functional requirement: command-3 Provide CLI and UI parity

Every user-facing product operation SHALL be discoverable and executable from both the CLI and UI.

#### Acceptance criteria

- A user can start from either interface and reproduce the operation in the other with equivalent inputs, including scope, defaults and relevant options. The UI provides an action and the CLI provides an invocable command.
- Given the same workspace snapshot, effective permissions and request, both preserve the same domain values, identifiers, evidence, warnings, failures and state changes. Layout and interaction may differ.
- A capability delivered in only one interface is partial. Record the missing path explicitly, including when an implementation has no UI yet. A registry entry alone cannot establish parity.

### Non-functional requirement: command-4 Enforce the same authority

Mission Control SHALL enforce the operation's declared scope, permissions and confirmation requirements regardless of the calling interface.

#### Acceptance criteria

- Read-only actions leave protected state unchanged. A denied mutation has no effect even when invoked directly by identifier. Both interfaces require the same authority for an allowed change.
- Registration grants no permission to an external client. Additional adapters, including agents and MCP, respect the declared exposure policy and deny access when authorization is absent.

## Verification

Use the [shared checks](command-contracts-tests.md) and
[requirement map](command-contracts-map.md) for each implementation and
revision. An implementation can use its own language and runtime. The
[MoonBit command contracts](https://github.com/moonrockz/mission-control/blob/e4cf9feed3c25559a9baf072128bd142f9b2a234/pkgs/contracts/README.md)
and [tool registry](https://github.com/moonrockz/mission-control/blob/e4cf9feed3c25559a9baf072128bd142f9b2a234/pkgs/contracts/app/tool_registry.mbt)
illustrate the approach. Each implementation needs its own verification.
