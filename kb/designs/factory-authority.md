---
type: Design
title: Explain who may sign a build
description: Trace capability requests, grants, delegation and observed use separately from the build graph.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Explain who may sign a build

**Agreed direction.** A developer requests a distribution. The coordinator
can arrange signing even when it has no access to the signing key. A
reviewer needs to see both who could sign and who influenced the bytes.

```mermaid
flowchart TD
    Build[Coordinator] -->|requests| Sign[Signing task]
    Package[Packaging task] -->|artifact reference| Sign
    Owner[Release authority] -->|scoped grant| Sign
    Sign -->|authorized operation| Service[Signing service]
    Service -->|observed result| History[Execution record]
```

## Read three different paths

| View | Question | Example |
| --- | --- | --- |
| Task dependencies | What must finish first? | Package before signing |
| Data dependencies | What influenced these bytes? | Web bundle embedded in the executable |
| [Authority graph](https://moonrockz.github.io/mission-control#authority-graph) | Who may act on this resource? | A restricted worker may sign this digest |

Derive the views from shared records. Mission Control should let reviewers
overlay them. A data path from an untrusted input to a privileged task
needs review even if the input producer never holds a grant.

## Follow the permission through execution

1. A **definition** identifies an operation and scope. Examples include
   reading a file set, invoking a compiler, contacting a service, attesting
   a test, querying a dictionary or publishing an archive.
2. A [capability request](https://moonrockz.github.io/mission-control#capability-request) names the subject, action and resource.
   Inferred requirements still require authorization.
3. A [capability grant](https://moonrockz.github.io/mission-control#capability-grant) records authority, policy revision, limits,
   delegation rights and expiry. Delegation may narrow rights. Additional
   rights need a separate decision. Check revocation before acting and
   disclose limitations of in-flight cancellation.
4. The provider supplies a constrained **implementation**. Pass a handle
   to the signer. Keep keys and reusable credentials out of the portable
   graph, cache and events.
5. [Capability evidence](https://moonrockz.github.io/mission-control#capability-evidence) records enforcement and observed use, including
   gaps. A grant alone says nothing about whether it was exercised.

A team can extend the RDF vocabulary. Unknown operations confer no rights.
A fixed enterprise pipeline may supply decisions or attestations directly.
Preserve who made them. An observer cannot authorize a retry.

## Choose protection by operation

Record requested and achieved [execution isolation](https://moonrockz.github.io/mission-control#execution-isolation) separately. A
remote worker may offer fewer guarantees than a local one. Compare the
actual controls against the destination policy before reusing its work.

| Control | Choices under consideration |
| --- | --- |
| Language | Trusted Scala and Kyo, restricted Scala, or a restricted guest interface |
| Files | Live checkout, observed reads, isolated materialization or enforced declared inputs |
| Process | Same process, child process, container or virtual machine |
| Network and budgets | Allowed endpoints, offline operation, CPU, memory, storage and time limits |
| Location and trust | Local, hosted CI or enterprise worker with identified tool and dependency provenance |

Start with low overhead for ordinary local work. A stronger requirement
must produce a visible gap if the selected provider cannot enforce it.
Qualify existing bytes first. A required producer change is a separate
build decision.

## What the probes establish

[Mission Control extensions](https://github.com/moonrockz/mission-control/blob/929a9fb06c8f1aa948543cefaf01eb9d0d08cf60/docs/guides/extensions.md)
illustrate narrow input and output interfaces and digest-bound permits.
The [Safe Scala experiment](../evidence/factory-probes.md) suggests a
restricted selector with a trusted Kyo host. A compiler check alone leaves
processes, dependencies, resource exhaustion and host defects unresolved.
Safe Scala remains experimental. See [planned case 9](../requirements/factory-tests.md).
