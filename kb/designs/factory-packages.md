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

## Keep specialized behavior with its reader

- **Moonbase** can publish shared conventions, standards and definitions.
  Other organizations can substitute their own source.
- **mc-factory** can resolve, install, generate, compare and reconcile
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
