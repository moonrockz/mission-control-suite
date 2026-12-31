---
type: ERD
title: Explain a portable build plan
description: Let a developer inspect dependencies and challenge a proposed reuse decision before execution.
owner: Suite maintainers
status: draft
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#erd
verification: Compare plans, observations and decisions on the local projects in the factory test plan.
---

# Explain a portable build plan

## Read the proposed conditions

The [product requirements](factory-prd.md) describe the intended
outcomes. The [design](../designs/task-graphs.md) describes
the direction. The [map](factory-map.md) connects these conditions to
planned checks. No factory capability is certified here.

## Requirements

### Functional requirement: factory-1 Trace a goal to its inputs

WHEN a contributor requests a plan, the factory SHALL resolve the requested
goal into a [task graph](https://moonrockz.github.io/mission-control#task-graph)
at an identified baseline.

#### Acceptance criteria

- Show typed inputs, output references, targets and data, ordering and discovery dependencies. Distinguish ordering from a required fresh execution.
- Defer work until requested. Explain each shared prerequisite once. Leave unrelated discovery idle.
- In a partially resolved plan, identify each pending decision, its affected tasks and what would resolve it. Withhold reuse decisions that depend on missing inputs.
- Identify which inputs were supplied, inferred or remain unknown. Report cycles and unresolved outputs before execution.

### Functional requirement: factory-2 Explain the proposed coverage

WHEN providers contribute to [task impact analysis](https://moonrockz.github.io/mission-control#task-impact-analysis),
the factory SHALL preserve each contribution and explain gaps in the proposed selection.

#### Acceptance criteria

- Show the source, version, scope, method, confidence and reasoning for each path. Retain conflicting observations.
- Missing or partial information widens verification or leaves an explicit gap. No provider alone can authorize skipping a check.

### Functional requirement: factory-3 Challenge reuse

WHEN a prior result is considered, the factory SHALL distinguish input
equivalence, output integrity and permission to rely on the result.

#### Acceptance criteria

- Show why the fingerprint matched or changed. Recheck the actual revision, output digest, producer and destination policy before reuse.
- Distinguish tool-managed work from factory-managed work. A missing output, unknown dependency or unauthorized producer cannot yield an accepted hit.

> If Jenkins reports that a job succeeded but supplies no test report,
> the job outcome is known. Individual test results are still unknown.

### Functional requirement: factory-4 Reconstruct the outcome

WHEN an executor reports work, the factory SHALL associate each attempt
with the plan and preserve the difference between requested and observed work.

#### Acceptance criteria

- Trace the declared and observed inputs and outputs, capabilities, actor and policy. Preserve unknowns, retries and decisions made by external systems.
- A reader can distinguish selection from execution and cache reuse. Neither a forecast nor a cached build establishes a fresh test pass.
- For [shared execution](../designs/execution.md#why-is-compilation-still-running-after-i-cancelled), link each request to the same attempt and account for execution cost once.
- By default, cancellation withdraws only that request. Preserve the attempt for remaining eligible consumers. Record a stop request separately from the observed outcome.

### Non-functional requirement: factory-5 Plan locally across ecosystems

WHILE external services are unavailable, the factory SHALL support a
local plan from supplied task descriptions for sbt and MoonBit.

#### Acceptance criteria

- No CI, daemon, remote cache, AI or language-specific plugin is required to read an already supplied portable description.
- Inspection leaves source files unchanged and starts no project code. An unsupported capability is visible. Stored records contain no raw secret values.
- For an existing checkout, identify the source and scope of each reported declaration. Distinguish inferred tasks and leave unobserved dependencies unresolved.

### Functional requirement: factory-6 Preserve graph semantics

WHEN a consumer reads a versioned graph or expansion, it SHALL validate its semantics before admitting work.

#### Acceptance criteria

- Resolve named typed outputs independently of declaration order. Reject unsupported required features, cycles and incompatible outputs.
- Record discovery inputs, producer, result and changes to the graph. Validate new edges and grants before scheduling.
- For local runs, allow requested work to start while independent discovery continues. Wait if outstanding discovery could change that task's inputs or prerequisites.
- Recheck affected decisions before dispatch if the plan changed while queued. Require available resources and current authority.
- When policy requires [complete planning](../designs/execution.md#can-the-web-build-start-while-the-server-scan-runs), defer execution until the whole request is resolved and validated. Explain any blocker.

### Functional requirement: factory-7 Resolve equivalent task selectors

WHEN a user selects variants, the planner SHALL resolve addresses against an identified scope and normalize equivalent bindings.

#### Acceptance criteria

- Compare the at-sign and brace forms with reordered parameters. Report invalid combinations. Expand only requested valid variants and their prerequisites.
- A declared move preserves logical identity and the historical address. Reject ambiguous aliases. Reversing ordered compiler arguments may still change the task fingerprint.

### Example of a reuse decision

Assume a release build embeds its version and ignores unrelated guide edits.

| Change | Expected assessment |
| --- | --- |
| Edit only the guide | Keep the matching build eligible for reuse |
| Change the embedded version | Invalidate the build and check consumers of its output |
| Tighten signing policy | Reassess the existing bytes before requesting another build |

### Functional requirement: factory-8 Keep history and reuse independent

WHEN an execution begins, the factory SHALL bind it to an identified snapshot and assess reuse against the relevant inputs and current destination.

#### Acceptance criteria

- Capture local edits and repository identities. Record separate conclusions for input equivalence, bytes, evidence and producer assurance.
- Uncertain reads and target changes require reassessment. Eviction preserves historical claims with their original scope.

### Functional requirement: factory-9 Bound delegated authority

WHEN a task requests a privileged operation, the executor SHALL check the permitted subject, operation, resource, scope and effective controls.

#### Acceptance criteria

- Distinguish requests, grants, observed use and missing observations. Preserve delegation, authority and policy revision. A coordination edge confers no privilege.
- Record requested and achieved isolation. Report an unmet minimum before execution and keep credential values out of persisted records.

### Functional requirement: factory-10 Separate resources from working storage

WHEN a task consumes a resource reference, the provider SHALL bind verified content at the point of use and distinguish immutable outputs from writable scratch and cache state.

#### Acceptance criteria

- Permit deferred materialization and authorized in-place consumption. Reject a substituted digest or an unresolved mandatory resource.
- Keep scratch scoped to an attempt. Separate tool cache trust domains and capture outputs only on success.

### Functional requirement: factory-11 Update without taking ownership

WHEN the user explicitly refreshes an ejected resource, the provider SHALL preserve user ownership, source identity and update history until authorized adoption.

#### Acceptance criteria

- Allow a requested binary replacement using an eligible stored artifact. Compare base, local and incoming revisions before merging supported content.
- Keep local edits on conflict or missing base. Only a distinct adoption decision restores managed ownership.

> For example, a developer can explicitly replace yesterday's binary
> and keep today's copy under manual control. A later build needs
> separate authority to write there.

### Functional requirement: factory-12 Reconcile a live binding

WHILE a binding is active, the reconciler SHALL condition each authorized update on the current request and observed destination state.

#### Acceptance criteria

- Reject late results and preserve the last working copy on failure. Detect competing destination edits and avoid self-triggered loops.
- Record the outcome and unknowns. Identical content causes no extra write. Observing drift alone starts no privileged action.

### Functional requirement: factory-13 Resolve packages independently of installation

WHEN a consumer selects a resource package, the provider SHALL verify the release and expose its resolved dependencies independently of local bindings.

#### Acceptance criteria

- Identify compatibility, exports, provenance, required capabilities and exact content. Installation never by itself grants execution.
- Allow two consumers of one release to choose different update strategies. Publishing a newer package changes neither selection automatically.

### Functional requirement: factory-14 Explain tool readiness

WHEN a project supplies tool requirements, the resolver SHALL distinguish a discovered executable from a verified effective toolchain.

#### Acceptance criteria

- Identify version sources, distribution, platform and missing components. Explain conflicts without rewriting project pins.
- In offline or externally managed mode, report unmet requirements and affected tasks without attempting an unauthorized download.

### Functional requirement: factory-15 Keep invocations portable

WHEN an author constructs a tool invocation, the binding SHALL expose a portable description that can be inspected independently of execution.

#### Acceptance criteria

- Preserve argument boundaries, references, requested effects and result semantics. Generated declarations and maintained enrichment survive regeneration separately.
- A standalone consumer can use the binding without the factory runtime. Reject unsupported required semantics and unknown exit interpretations explicitly.

### Functional requirement: factory-16 Resolve execution policy

WHEN a task is considered for execution, the factory SHALL resolve sharing, result caching, retry and interruption independently.

#### Acceptance criteria

- Explain each effective choice and its source. Enforce inherited constraints over trusted integration defaults and local preferences.
- Require support for each behavior before enabling it for an unfamiliar operation. Sharing a live attempt alone grants no permission to reuse a past result.

### Functional requirement: factory-17 Track a live prerequisite

WHILE checks depend on a [long-running task](../designs/execution.md#when-can-browser-tests-use-a-development-server), the factory SHALL track its readiness separately from its eventual outcome.

#### Acceptance criteria

- Validate the type of the requested service value before dispatch. Supply it only after readiness. Identify affected checks if the service becomes unavailable.
- Preserve other consumers when one cancels. Respect shutdown ownership and record the observed outcome.

### Functional requirement: factory-18 Track requests across local edits

WHILE an [automation session](../designs/execution.md#what-stays-live-between-edits) is active, the factory SHALL associate each request with its own inputs, authority and outcome.

#### Acceptance criteria

- Reassess affected inputs after an edit. Preserve the original result and report unknown coverage when the input chain cannot be established.
- Keep compatible work available to other authorized requests after one cancels. Release session-owned resources on close and leave external services running.

### Functional requirement: factory-19 Resolve one implementation per task

WHEN a [task address](https://moonrockz.github.io/mission-control#task-address) has a migration rule, the factory SHALL resolve one implementation and identify its origin before dispatch.

#### Acceptance criteria

- Report ambiguous routes and known forwarding cycles before invoking a task. Guard against re-entry through a delegated command.
- Preserve arguments, tool environment, prerequisites, ordering constraints and failure status. A failure alone cannot authorize a second invocation through the former runner.
