---
type: Design
title: From candidate to recoverable release
description: Keep the same bytes through promotion, late platform delivery and recovery.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# From candidate to recoverable release

**Agreed direction.** This expands the [delivery policy](../decisions/delivery.md).
The examples are illustrative. The [first download](../milestones/download.md)
still needs evidence from the actual distribution path.

## Keep three identities separate

| Question | Record |
| --- | --- |
| What product version is proposed? | The calculated version and the previous Stable trunk baseline |
| What was built? | Original trunk revision, isolated release commit, build number, configuration, producer, target and digest |
| Where can I get it? | Channel and target pointing to an eligible signed manifest revision |

A channel change must not require altering a binary. Keep channel selection
in distribution or installation state. Bind signatures and provenance to
the bytes a user actually obtains. If signing or packaging changes the
bytes, identify and qualify the final artifact before promotion.

## Build only what changed

1. Compare the effective inputs of each deliverable **before** allocating a build number or injecting generated metadata. Include runtime dependencies, assets, compiler, flags and packaging. Requalify unchanged bytes when only tests or policy changed.
2. Calculate the next version from Conventional Commits since the last Stable source baseline. Let the project configure target rules and an authorized override before building. Start with Mission Control's existing version tooling.
3. Stamp an isolated checkout. Regenerate manifests, contracts, web assets, embedded bundle, guest and desktop metadata as applicable. Verify their versions against the candidate. Preserve the original trunk parent. Tag the isolated commit without merging it back.
4. Build optimized Insiders candidates eligible for Stable by default. Check mandatory producer constraints early. Dev may be unoptimized. Clearly label an explicitly cheaper build that cannot meet its destination's production requirements.

Suppose Insiders 41 and 42 both carry 0.20.0. An owner promotes 41.
The Stable tag and candidate identify the same release commit. Build 42
keeps its history but can no longer claim 0.20.0. Serialize the claim on
product and version. A concurrent second owner must see the winning claim.

Recalculate against 41's original trunk baseline. If trunk advanced with
a deliverable change, automatically prepare a newly versioned Insiders
candidate. Reuse version-independent checks. For unchanged deliverables
wait for the next qualifying change. Stable promotion stays manual.

## Qualify and complete a release

Every channel requires verifiable identity, integrity and provenance.
A checksum alone is insufficient. No waiver, score or administrator
override can make a revoked or unverifiable artifact eligible.

Other quality requirements are waivable by an authorized actor. Default
to optimized candidates and require Stable smoke. Preserve the underlying
check outcome. Record actor, time, reason, policy, specific requirement,
artifact and promotion. A waiver cannot create missing bytes or change
how a producer actually built them.

**A delayed Mac build.** The release owner can explicitly authorize
a partial release. Linux users receive the new version. Mac users keep
the previous eligible version. The release page shows the full expected
target set, what is pending and what was waived.

- Finish a missing target from the same isolated commit and approved build configuration. Qualify it independently. Adding it to Stable needs explicit authorization.
- Issue a new signed manifest for each addition. Preserve older manifests. Make a retry idempotent and reject conflicting bytes for an existing version and target.
- Resolve recommendations independently per channel and target. Check eligibility again when serving an older manifest. A defect in published bytes needs a new version.

## Recover without rewriting history

| Action | Scope and effect |
| --- | --- |
| Withdraw | Stop offering one target on one channel. Keep the investigation visible. |
| Restore | Requalify a withdrawn artifact and explicitly re-enable it if eligible. |
| Roll back | Recommend a previous verified digest for this channel and target. Check compatibility and obtain consent before downgrading an installation. |
| Revoke | Permanently disqualify the digest everywhere, including restore, old manifests and rollback. Preserve the record and alert affected installations. |

Audit each action. A revoked digest stays barred even when an old signed
manifest points to it. A factory can stop serving it and warn users.
It cannot guarantee removal from an offline machine.

## Retention needs an owner decision

**Policy intent.** Separate disposable CI caches from release bytes,
qualification evidence, manifests and the decision history. Protect current
and prior known-good targets, explicit pins, investigations and in-progress
promotions. Keep revoked bytes out of normal distribution.

**Options to price, not configured values.** Consider 14 days for Dev,
90 days for Insiders and indefinite Stable records. Measure provider limits,
storage, operating cost, recovery time and rollback coverage. If GitHub
cannot meet a target economically, compare a shorter window, fewer builds
or another store. Show what becomes unrecoverable and let the owner choose.

This record authorizes no cleanup, pinning, storage allocation, migration
or retention engineering. Reconcile any older deletion proposal with the
approved policy before acting.
