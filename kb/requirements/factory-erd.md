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

**Proposed conditions.** The [design](../designs/task-graphs.md) describes
the direction. The [map](factory-map.md) connects these conditions to
planned checks. No factory capability is certified here.

## Requirements

### Functional requirement: factory-1 Trace a goal to its inputs

WHEN a contributor requests a plan, the factory SHALL resolve the requested
goal into a [task graph](https://moonrockz.github.io/mission-control#task-graph)
at an identified baseline.

#### Acceptance criteria

- Show typed inputs, output references, targets, ordering constraints and data dependencies. Explain each shared prerequisite once.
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

### Functional requirement: factory-4 Reconstruct the outcome

WHEN an executor reports work, the factory SHALL associate each attempt
with the plan and preserve the difference between requested and observed work.

#### Acceptance criteria

- Trace the declared and observed inputs and outputs, capabilities, actor and policy. Preserve unknowns, retries and decisions made by external systems.
- A reader can distinguish selection from execution and cache reuse. Neither a forecast nor a cached build establishes a fresh test pass.

### Non-functional requirement: factory-5 Plan locally across ecosystems

WHILE external services are unavailable, the factory SHALL support a
local plan from supplied task descriptions for sbt and MoonBit.

#### Acceptance criteria

- No CI, daemon, remote cache, AI or language-specific plugin is required to read an already supplied portable description.
- Inspection leaves source files unchanged and starts no project code. An unsupported capability is visible. Stored records contain no raw secret values.
