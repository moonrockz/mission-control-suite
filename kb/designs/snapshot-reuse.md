---
type: Design
title: Keep a build when the workspace changes
description: Separate snapshot history, task equivalence, artifact integrity and the continuing value of a test result.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Keep a build when the workspace changes

**Agreed direction.** Every execution binds to a [workspace snapshot](https://moonrockz.github.io/mission-control#workspace-snapshot).
A contributor edits a README after a green PR. The new snapshot matters
to history. Whether the compiler needs to run depends on its inputs.

## What belongs to the workspace?

**Agreed direction.** An [automation workspace](https://moonrockz.github.io/mission-control#automation-workspace)
can start with a single folder. It can also bring together several repositories,
linked worktrees and shared folders. A host such as Mission Control can
assemble it in memory from a suite selection without writing a new project file.

The workspace tells us **where to look**. A snapshot records **which inputs
we saw**. A [session](execution.md#what-stays-live-between-edits) tracks
**what is active**. Two worktrees of the same repository can show different
edits. Preserve each source and revision when resolving a task or
[searching across the suite](local-work-search.md). Membership alone grants
no permission to read or run project code.

## Resolve the request

| Reference | Resolve against | Preserve |
| --- | --- | --- |
| Live | The current workspace including relevant uncommitted changes | What the producer actually read and any uncertainty |
| Named | A branch, tag or named snapshot | Original name and resolved revision |
| Pinned | A specific revision or snapshot manifest | Immutable identity and availability of each input |

A suite snapshot can point to several repository revisions, task
definitions, local edits, file sets, dependencies, generated assets,
toolchains, dictionaries, policies and standards. It need not copy every
byte. Report missing content honestly.

## Follow a candidate result

1. **Find equivalent work.** Fingerprint the definition, observed and
   declared dependencies, consumed fields, effective toolchain and relevant
   environment. Version the equivalence rules. Preserve ordered arguments
   and distinguish missing files from empty files.
2. **Check the output.** Resolve the result manifest. Verify identity,
   origin and content digest before using its bytes. A cached test report
   can remain inspectable after its binary is evicted.
3. **Reassess the claim.** A test edit can invalidate verification while
   leaving the JAR usable. A policy change may require another approval
   or smoke run on the same bytes.
4. **Check the destination.** Recheck the actual landed revision and
   policy before acting. Record reused, newly run, skipped, failed and
   unobserved work separately.

| Change | What to reconsider |
| --- | --- |
| README only | Documentation tasks and any generator reading that README |
| Version bump | Generated bundle, embedded version and consuming binaries |
| New policy for network use | Evidence of enforcement and actual access. Silence in incomplete logs proves nothing. |
| Main moves during a check | Recompute affected paths on the new tree. Require an atomic landing condition or gate downstream delivery on the landed tree. |

If a live input changes during execution, establish which bytes were
consumed or mark the evidence insufficient and replan. Widen to full
applicable verification when the dependency boundary cannot be established.
Keep valid historical observations attached to their original snapshot.

## Explain what history still supports

- **Inspect** the manifest. **Replay** recorded events to reconstruct
  an earlier decision.
- **Reassess** the old evidence against a new policy. **Replan** from
  identified inputs without executing the plan.
- **Reproduce** only when the inputs and environment can be obtained.
  Report a missing binary separately from a failed check.

Use local storage first. Budget, eviction and retention are explicit
choices. Bring costly retention compromises to the owner before building
infrastructure. The [reuse experiment](../proposals/reuse.md) measures
false skips, runner minutes, time to green and time to land. The
[release design](release-identity.md) preserves manual promotion,
non-waivable identity, integrity and provenance, and retryable target delivery.

See [ADR 0007](../decisions/0007-scope-reuse-to-task-inputs.md) and
[checks 3 and 8](../requirements/factory-tests.md). No new reuse gate is active.
