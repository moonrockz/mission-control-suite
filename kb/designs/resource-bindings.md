---
type: Design
title: Update an ejected file without taking it over
description: Keep local ownership through refresh, merge, reconciliation and explicit adoption.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Update an ejected file without taking it over

**Agreed direction.** A developer wants a working development binary in
`bin/` after each successful build. A second developer wants to edit a
workflow that originally came from a package. Both want later updates.
Only one wants automatic replacement.

A [resource binding](https://moonrockz.github.io/mission-control#resource-binding) links a source and destination with a stable
identity, last applied content, origin, owner, synchronization rule and
update strategy. Use separate bindings for multiple destinations.
[ADR 0008](../decisions/0008-preserve-ownership-on-update.md) explains why.

## Choose the operation

| Operation | Effect |
| --- | --- |
| Emit | Produce a named output for downstream work |
| Materialize | Make a verified resource available where a consumer needs it |
| Install or export | Place a copy in an installation layout or an external destination |
| Update | Apply a new result to a declared destination, including tracked generated code |
| [Resource ejection](https://moonrockz.github.io/mission-control#resource-ejection) | Hand control to the user and retain the origin and comparison base |
| [Resource adoption](https://moonrockz.github.io/mission-control#resource-adoption) | Review differences and explicitly transfer control back to a provider |

Choosing [which revision to use](promotion.md#which-decision-changed-what)
leaves ownership intact. A team can update a user-owned file and still
review each future change itself.

[Zig's source update step](https://ziglang.org/learn/build-system/#mutating-source-files-in-place)
motivated an explicit write to tracked files. Ejection adds ownership
semantics. A generated file can be user-owned. A user-owned file may
still follow a successful build by explicit choice.

## Refresh the development binary

```mermaid
flowchart TD
    Source[Change settles] --> Plan[Plan affected work]
    Plan --> Bytes[Build or resolve existing binary]
    Bytes --> Check{Current request and expected destination?}
    Check -->|Yes| Install[Verify and replace]
    Check -->|No| Review[Keep last working copy and explain]
    Install --> Record[Record digest and owner]
```

Check origin, destination authority and eligibility separately. Stage a
verified replacement and condition the write on the observed destination
and current request. Use atomic replacement where supported. If the host
cannot guard a required update, report the limitation and leave it pending.
A failed build or superseded attempt must leave the last working copy intact.

The following commands illustrate a possible interface. They have no
implementation in the inspection CLI.

```sh
auto-mate resources diff ci/github
auto-mate resources eject ci/github
auto-mate resources update ci/github --merge
auto-mate resources adopt ci/github
```

## Compare an edited workflow

Compare the last applied base, the current local copy and the incoming
version. Keep their identities even when the upstream source moves.

| Observation | Suggested default |
| --- | --- |
| Neither changed, or both now agree | Avoid rewriting identical bytes |
| Local edit only | Preserve it and show its origin |
| Upstream change only | Offer the update. Apply automatically only under an active binding. |
| Both changed differently | Preview a three-way merge or report conflict |
| Missing base, unsupported merge or changed destination | Keep local content and explain the gap |

A user can explicitly request replacement, regeneration or a supported
merge while retaining ownership. Compare binary digests and replace a
binary as a unit. For text, structured configuration, RDF, rule packs
and workflows, validate the result before applying a proposed merge.
If history contains only a digest, a three-way merge may require retrieving
the base. Do not silently start retaining copies.

## Reconcile without a background service

Keep origin, ownership, local drift, availability and synchronization
independent. Manual and detached bindings stay quiet. On-demand,
on-change, on-success, scheduled and continuous behavior are distinct
choices. Start with an active foreground watch. Embedded and persistent
hosts may share the same records.

1. Observe complete scans, group rapid changes and ignore self-generated
   events that make no effective change. Avoid cycles between bindings.
2. Evaluate desired state and show a preview. Permission to observe a
   difference gives no authority to change a file.
3. Authorize and apply each affected binding. Preserve unrelated successes.
   A tracked update produces a new snapshot.
4. Record creation, activation, requested work, attempts, completion,
   conflicts, ejection and adoption. Show the reason in Delivery.

[Existing file triggers](https://github.com/moonrockz/mission-control/blob/929a9fb06c8f1aa948543cefaf01eb9d0d08cf60/docs/guides/trigger-sources.md)
provide prior art for quiet periods and incomplete scans. They do not
establish that factory synchronization works. See
[planned cases 11 and 12](../requirements/factory-tests.md).
