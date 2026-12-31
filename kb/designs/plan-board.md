---
type: Design
title: Follow different kinds of work on the Plan board
description: Keep the existing workflow lanes while adding local and dictionary-defined work items.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Follow different kinds of work on the Plan board

**Agreed direction.** Refine the existing [Plan board](https://moonrockz.github.io/mission-control#plan-board).
Give built-in [work item types](https://moonrockz.github.io/mission-control#work-item-type)
strong types in code. Let teams define more specific kinds through RDF
without editing the application.

Treat each [board](https://moonrockz.github.io/mission-control#board) as a
first-class resource. Its definition selects work, groups it into columns
and chooses what cards show. Personal and shared boards can present the
same work differently. A column may group several stages. Display the
actual stage and check transitions against the selected workflow.

A team can [adopt a shared board](factory-packages.md#can-a-team-adopt-just-the-board)
with its required resources while keeping its current workflow. Show which
type, stage or rubric each card relies on when a dependency is unavailable.

## What already works?

The MoonBit implementation at `a015fac2` provides the starting point.
These observations describe its source and guides. The [Scala inventory](https://github.com/moonrockz/mission-control-scala/blob/ed19eeb54b708c161271207425a11f81bfd3a1a7/docs/port.md)
lists web delivery as deferred.

- **Plan navigation.** [Board, Intents and Specifications](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/docs/guides/web-ui.md#open-a-workflow-from-plan)
  share a workspace. A lane opens its stage in Processes. Going back restores
  the selected work.
- **Workflow lanes.** [The board](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/apps/web/plan/view.mbt#L1495-L1585)
  groups items by stage, shows enabled stages and keeps unmatched work
  reachable. [Cards](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/apps/web/plan/view.mbt#L221-L284)
  show gate and score information but label every item “Change”.
  The [empty board](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/apps/web/plan/view.mbt#L1652-L1660)
  directs the user to OpenSpec.
- **Shared vocabulary.** The dictionary already places
  [OpenSpec Change](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.mission-control/dictionary/frameworks/openspec.ttl#L8-L12),
  [BMAD Epic and Story](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.mission-control/dictionary/frameworks/bmad.ttl#L8-L18)
  and [Spec Kit Feature](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.mission-control/dictionary/frameworks/spec-kit.ttl#L8-L12)
  under Work item. A vocabulary entry alone does not establish board support.

## Can Maya track a problem before choosing a framework?

**Proposed first journey.** [Maya finds no existing item](local-work-search.md)
about the Premium report. From Plan she chooses **New work item** and
enters “Show how long Jo waited for a person”. The card opens in the
inspector. She links the Premium requirement and later adds an OpenSpec
change without losing the original item or its history.

| Maya's question | Proposed board behavior |
| --- | --- |
| What kind of work is this? | Show the type label. A team-defined Reporting defect appears in a Bug filter when it subclasses Bug. |
| Where is it? | Use the workflow stage for the lane. Changing type alone never advances work. |
| What would move it forward? | Open the existing stage contract and show applicable checks, missing evidence and permitted actions. |
| What does the other team think? | Show each [GitHub Projects observation](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/docs/guides/link-github-projects.md) with its source and time. Preserve disagreements. |

## Can Maya keep calling it a Bug?

**Agreed direction.** Give each [semantic mapping](https://moonrockz.github.io/mission-control#semantic-mapping)
its own identity, version and origin. Teams can [share a mapping](factory-packages.md#can-a-team-adopt-just-the-board)
across boards, workflows and integrations that use it for the same purpose.

Start with read-only interpretation. Describe whether the target has
equivalent, broader, narrower or related meaning. Record any conditions,
the direction of use and what information would be lost. Declare support
for search, reporting, workflow participation and synchronization separately.
Check write permissions independently in each direction.

**Proposed example.** Maya's team calls a software fault a Bug. Another
team's board groups faults under Defect. Maya wants her reporting bug to
appear there without changing how her team handles it.

| What Maya sees | Why it matters |
| --- | --- |
| A suggestion to show Bugs under Defect | Compare dictionary definitions, RDF relationships and required fields. Explain the confidence and any gaps. |
| A preview of matching cards | Show which items the mapping includes before the team adopts it. Keep the original IDs, types and stages. |
| A second board using the same mapping | Show the adopted revision and which versions of both dictionaries it covers. Recheck compatibility when either changes. |

The shared board also tracks documentation defects. Mapping Bug to
Defect for display leaves those defects outside the local Bug filter.
It gives no permission to [change an item's type](#what-changes-when-maya-chooses-bug)
or advance its workflow. A high confidence score alone cannot authorize adoption.

## What if the other team needs one more detail?

**Proposed example.** Maya can already see her Bug on the shared board.
When she previews creating a Defect in the other team's tracker, Mission
Control asks which report is affected. The tracker requires a report ID.

1. **Fill the gap.** Maya selects the Premium report. Show its ID and
   check it against the target's allowed reports. If she skips this step,
   keep the card visible and explain why creation is unavailable.
2. **Preview the result.** Show Maya which values came from the Bug and
   which she supplied. Check the current item and mapping revisions again
   before any authorized write. Keep her answer specific to this Bug.
3. **Reuse the rule when appropriate.** If the source already links to a
   report, let the team propose a new mapping revision that reads its ID.
   Ask again when the link is missing or points to several reports.

**Proposed choice.** Maya can use the ID once or save it in a
[knowledge overlay](foundations.md#how-can-a-team-add-context-to-a-read-only-source)
for this Bug. Updating the source tracker requires a separate action.
If the tracker later names a different report, show both IDs and their
origins. Pause any write that depends on that choice until it is resolved.

**Proposed limit on equivalence.** A valid report ID can complete this
submission. To claim equivalence for reporting bugs, show that both teams
mean the same thing within that scope and that a round trip in either
direction preserves every relevant value, including the report ID.
If the return trip drops it, show the loss and keep the mapping one-way
for that operation. Documentation defects remain outside the scope.

## One item on several boards

**Agreed direction.** Show the stage for the [workflow participation](lifecycle.md#can-different-teams-progress-independently)
that each board represents. Completing the engineering checks on Maya's
feature leaves the privacy review in place. Both cards open the same item.

**Proposed default.** On a combined board, count the feature once and
show its separate stages in the inspector. If the user wants to move it,
identify the workflow and destination before requesting a transition.
When the view counts reviews instead of features, label that count explicitly.

## What does the next stage need?

**Agreed direction.** Define maturity expectations by work item type and
workflow stage. Keep capture quick. A team can ask for a problem statement
at intake and require acceptance criteria before committing to delivery.

**Proposed behavior.** In the inspector, explain
which questions matter for the next decision, what already answers them
and who can resolve a gap. Use the item's type and workflow to select
the relevant [rubric](rubrics.md). Show recommendations separately from
conditions that block a transition.

For [Maya's reporting change](lifecycle.md#which-part-of-the-promise-shipped),
the same card could answer different questions as the work matures.

| Decision | What Maya sees |
| --- | --- |
| Investigate | The customer example explains why the report is misleading. |
| Commit to delivery | The clock rules are agreed. The export still needs an acceptance example. |
| Review Release A | The daily report passed its check. The export is planned for Release B. |

If someone revises the clock rules, flag the affected checks for review.
Keep the earlier result tied to its original revision. Never advance a
stage solely because a document received a high score.

## What changes when Maya chooses Bug?

**Proposed preview.** Maya wants to [reclassify an Investigation](lifecycle.md#when-should-the-item-change-type).
The inspector explains what will change before she confirms.

| Question | Example answer |
| --- | --- |
| What stays? | The ID, conversation, customer example and link to the Premium requirement. |
| What is still useful? | The existing failing test covers the same report revision and clock rule. |
| What needs attention? | The Bug workflow requires a severity before triage. Approval to investigate covered only that decision. |
| Where will the card appear? | The Bug filter will include it. The Investigation filter will drop it. The current stage is still valid. |

Keep the [original assessments](reuse.md) available. Reassess their scope
against the new requirements. If the current stage does not exist in the
target workflow, show permitted alternatives. Require an authorized choice
before changing either the type or the stage. Cancelling preserves both.

## Checks before rollout

- Start offline with no framework. Find the same item by ID in search
  and on the board. Opening it requires no specification folder.
- Link a separate change. Preserve both identities. A link alone cannot
  merge records, award a score or satisfy a gate.
- With a custom subtype, exercise inherited rules as well as the type
  filter. If the dictionary disappears, keep the card reachable and
  report unresolved rules before any dependent transition.
- Reopen an existing OpenSpec project. Check lane counts, scores, keyboard
  selection, the inspector and the return path from Processes.
- Group two stages in one column. Moving a card must respect its permitted
  transitions. If several destinations are valid, ask which stage to request.
- Put one feature in engineering and privacy review. Advance engineering,
  retry a check and confirm that privacy stays in review. Verify one feature
  in the combined count and two distinct workflow histories.
- Preview a type change, then change the applicable policy. Reject the stale
  confirmation. Check that no item was duplicated and no gate was bypassed.
- Follow one idea into two stories. Release one and verify that the original
  item still shows the remaining commitment on every board.
