---
type: Design
title: Share a package across projects
description: Distribute related resources once while letting each consumer choose ownership and installation policy.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Share a package across projects

**Agreed direction.** One team wants to consume a shared rule pack in
place. Another needs a local, editable workflow. A common
[resource package](https://moonrockz.github.io/mission-control#resource-package) can describe what shipped while [bindings](resource-bindings.md)
describe how each installation uses it.

## Follow one package

1. A publisher identifies a package release, compatibility range, required
   dependencies, exported names, resource types and content digests.
2. A consumer resolves the exact package and dependency versions. Check
   integrity, provenance, compatibility and required capabilities before use.
3. A project can read the package from a verified cache, mount it for one
   execution, install a managed copy or eject a user-owned copy.
4. Compare a later release against the consumer's recorded baseline.
   A new release changes no local ownership by itself.

| Part of the contract | Example question |
| --- | --- |
| Identity, version and origin | Which publisher and immutable release supplied the workflow? |
| Compatibility and dependencies | Which readers, platforms and pinned dictionaries are needed? |
| Exports and file manifest | Which logical resource resolves to these bytes? |
| Required capabilities | Does installation request a write? Does using it request a process? |
| Integrity and provenance | Can a consumer verify each artifact and the producer? |

Avoid coupling this contract to one registry. Resolve through a local
workspace, Git, package registry or artifact repository. A lock records
the consumer's resolution. Packaging an executable never grants permission
to execute it.

## Can a team adopt just the board?

**Agreed direction.** Give workflow definitions, [interaction contracts](workflow-coordination.md),
[boards and work item types](plan-board.md), [semantic mappings](plan-board.md#can-maya-keep-calling-it-a-bug),
[knowledge overlays](foundations.md#what-changes-when-maya-turns-off-an-overlay)
and [rubrics](rubrics.md) their own identities and versions.
A resource package can distribute them together.
A team can select one resource and its required dependencies or adopt a
compatible set. The package version identifies the collection. The consumer
records the revision and origin of each resource it uses.

**Proposed example.** Harbor Desk wants to try a shared release board
without changing how the team approves exports. The board needs the
Reporting defect type and can display an optional review score.

1. Preview the board and its required type. Reuse a compatible revision
   of the same type. For a different local type, offer an applicable
   mapping or let the team install the shared type.
2. Keep the current workflow. If the team skips the rubric, omit the
   optional score. Keep every required approval in force.
3. Offer an updated board layout separately. If the new board needs a
   different type version, explain the dependency before changing either.
   Show which local edits would be affected.

Publishing a package, installing a resource and changing an active review
are separate decisions. Follow the [review deadline example](workflow-coordination.md#what-if-the-deadline-changes-during-review)
when a team wants to adopt a new interaction contract.

## How can teams compose a workflow?

**Agreed direction.** Support four operations for
[workflow composition](https://moonrockz.github.io/mission-control#workflow-composition).

| Operation | Harbor Desk example |
| --- | --- |
| Reference | Identify the shared privacy review by its resource identity and resolve a compatible revision. |
| Embed | Include that review as a child of the release preparation stage. |
| Extend | Add a check for customer details in exported files. |
| Refine | Shorten the reminder interval from 48 to 24 hours where [policy permits](policy-contracts.md). |

These operations can combine. A stage can embed a referenced review
without copying its source. A team that wants to edit a local copy can
choose a separate [resource binding](resource-bindings.md). Show the
effective steps and the source of each change.

The MoonBit [workflow pack guide](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/docs/guides/workflow-packs.md#nested-sub-workflows-steps-roles-gates-and-model-hooks)
describes named child workflows and [layer permissions](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/docs/guides/workflow-packs.md#layers-and-permits).
The wider package design remains to be demonstrated across both implementations.

## Keep specialized behavior with its reader

- **Moonbase** can publish shared conventions, standards and definitions.
  Other organizations can substitute their own source.
- **auto-mate** can resolve, install, generate, compare and reconcile
  resources. Tool definitions and SDKs must also be usable independently.
- **Mission Control** can catalog origins and dependencies and show which
  consumers diverged, which version each adopted and why.
- **Specialized readers** can add semantics for [Rego and rule packs](policy-contracts.md),
  dictionaries, workflows, templates, agent skills, task libraries,
  executable distributions and SDKs.

## Why extend the installation model?

The [existing factory lock](https://github.com/moonrockz/mission-control/blob/929a9fb06c8f1aa948543cefaf01eb9d0d08cf60/apps/tools/README.md#the-factory-lock)
guards against accidental edits using file digests. Automatic overwrite
would discard local work. Permanent detachment would lose useful upstream
comparisons. Keeping origin and binding state costs metadata and conflict
handling but permits deliberate updates.

The manifest syntax, dependency conflict resolution, offline mirror policy
and specialized merge implementations remain open. Start with one package,
two bindings and [case 13](../requirements/factory-tests.md). Keep
consumer lock changes independent of publishing a new vocabulary release.
