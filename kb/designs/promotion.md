---
type: Design
title: Who gets Maya's clarification?
description: Follow a local contribution into a shared dictionary and see which teams use it.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Who gets Maya's clarification?

Maya adds a note to her [Harbor Desk](../journeys/harbor-desk.md)
workspace. “The first human reply is the first message a person sends
to the customer. An internal draft doesn't count.” Two other teams
have the same question. How can she share the answer without sending
her private notes or changing anyone else's report?

**Agreed direction.** Share a model for promotion and adoption across
Mission Control and auto-mate. **Promotion never overrides a consumer's
policy, ownership or local edits.** The journey below describes proposed
behavior for both Mission Control implementations.

## From a private note to a shared definition

1. **Choose what to share.** Maya selects one statement from her
   [knowledge overlay](foundations.md#how-can-a-team-add-context-to-a-read-only-source).
   She previews the wording, permitted citations and destination. She
   keeps the customer conversation and her reminder to Sam private.
2. **Review the contribution.** Her team can accept the clarification
   locally and offer it to the shared dictionary owner. The owner reviews
   the exact change against the current definition. If the wording
   changes, the owner reviews the new revision.
3. **Verify the result.** Check what actually reached the authoritative
   source. Record the accepted revision and its origin. The publisher
   includes it in dictionary version `0.4.0`. An open request or an
   approval alone cannot establish what shipped.
4. **Check each consumer.** Maya's project still uses `0.3.0`. Keep her
   clarification active until the project uses the new meaning. Then
   offer to retire the redundant statement, preserving its history and
   every unrelated annotation.

A small project can take one suggestion straight to the dictionary owner.
An organization can require review at several scopes. Each handoff has
its own destination and authority.

## Which decision changed what?

| Decision | Effect |
| --- | --- |
| [Contribution](https://moonrockz.github.io/mission-control#contribution) | A reviewer receives a proposed change for a named destination. |
| [Promotion](https://moonrockz.github.io/mission-control#promotion) | The approved revision becomes authoritative there. |
| [Revision adoption](https://moonrockz.github.io/mission-control#revision-adoption) | A consumer begins using a particular revision under its own policy. |
| [Resource adoption](https://moonrockz.github.io/mission-control#resource-adoption) | The owner explicitly returns control to a provider after reviewing [local differences](resource-bindings.md). |
| [Resource reconciliation](https://moonrockz.github.io/mission-control#resource-reconciliation) | Compare local and incoming changes, explain conflicts and apply only authorized resolutions. |

**Proposed record.** Link the contribution to its source revision and
destination, the exact change reviewed, the actor or policy authorizing
each step and the verified outcome. For each consumer, record the prior
and resulting revisions and why it updated, stayed pinned or needs review.
Keep private evidence under its original access rules.

## What can we reuse from Mission Control?

These MoonBit OpenSpec requirements at `a015fac2` cover parts of the
journey. The combined journey still needs implementation evidence.

| Existing contract | Behavior to reuse |
| --- | --- |
| [Learning review](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/openspec/specs/app/improvement-plans/spec.md#L9-L44) | Preserve citations and bind acceptance to a specific revision. |
| [Feedback handoff](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/openspec/specs/app/feedback-outcomes/spec.md#L18-L41) | Check permission to send the selected material and confirm delivery separately. |
| [Ledger publication](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/openspec/specs/app/workflow-ledger/spec.md#L61-L82) | Preview just the selected shareable facts and handle retries. |
| [Workflow promotion](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/openspec/specs/app/workflow-promotion/spec.md#L9-L80) | Verify the actual merge and recheck each participant before adoption. |
| [Dictionary extensions](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/openspec/specs/app/data-dictionary/spec.md#L187-L230) | Preserve local mappings and identify both sources of a conflict. |

Keep the checks specific to each resource. A workflow can keep active
runs on their original revision. A [policy package](policy-contracts.md#adopt-a-version-deliberately)
needs a compatible reader. [Stable promotion](release-identity.md)
still needs a manual decision and verified artifact identity, integrity
and provenance.

## How would we verify the journey?

**Planned acceptance checks.** Use disposable workspaces with the same
two dictionary revisions. Run each case against both implementations.
Inspect the effective definition, ownership and decision history.

| Case | Expected result |
| --- | --- |
| Automatic update | A compatible revision passes the team's policy. Replaying the publication applies it once. |
| Pinned project | The project stays on `0.3.0` and shows `0.4.0` as available. Maya's note remains useful. |
| Local conflict | A local edit disagrees with `0.4.0`. Show both sources and preserve the working copy until someone resolves it. |
| Changed destination | The shared definition changes during review. Request a fresh preview and leave every consumer untouched. |
| Selective disclosure | Inspect the outgoing contribution. Neither the conversation nor the private reminder travels with it. |
| Rollback | An authorized team returns to `0.3.0`. Reassess any retired clarification, retain both decisions and leave other teams on their chosen revisions. |
