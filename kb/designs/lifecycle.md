---
type: Design
title: Product and delivery responsibilities
description: Agreed design for connecting product outcomes, engineering work and accountable decisions.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Product and delivery responsibilities

**Agreed design.** A product suite should run its own workflows and coordinate work across products. A product owner, developer, reviewer or release manager should be able to follow the same outcome in the Delivery perspective.

## Follow one outcome

1. In the product development lifecycle (PDLC), record a need and the observable conditions for a user journey. A conversation can create a useful record without starting engineering work.
2. At handoff, identify the exact intent revision, its owner and the work that contributes to it. Allow a brief issue, a plain text specification or a framework such as OpenSpec. Add a formal document when it helps someone make or check a decision.
3. In the software development lifecycle (SDLC), link changes, artifacts and checks to the relevant conditions. If intent changes, show which work still addresses the earlier revision.
4. Return the results to the product owner. A working download can satisfy a condition. The owner decides whether the milestone is achieved. Feedback may start a new revision.

## How does an idea become a release?

**Agreed direction.** Let an item start as an idea or a business requirement.
People can add context, decisions, acceptance criteria and supporting
documents as they learn. [Work item maturity](https://moonrockz.github.io/mission-control#work-item-maturity)
depends on the decision at hand. An idea can be ready for investigation
while the team still needs examples before it can estimate the work.

**Agreed identity rule.** Keep the item's ID and history while the
team clarifies the same need. Link separately versioned documents to it.
Create linked work items when someone needs to plan, assign or release
part of the work independently. Record which requirement revision each
story addresses. Several stories can serve one requirement and a story
can serve several requirements.

### When should the item change type?

**Agreed direction.** Allow explicit, policy-controlled
[work item reclassification](https://moonrockz.github.io/mission-control#work-item-reclassification).
Keep the original ID, history and relationships. The existing
[workflow vocabulary](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.mission-control/dictionary/delivery-model.ttl#L126-L133)
uses “transition” for changing stage. Changing type alone never advances the item.

Suppose Maya opens an Investigation because the Premium report looks wrong.

| What she learns | What to do |
| --- | --- |
| Jo waited seven minutes for a person. | Enrich the Investigation with the example. |
| The report counts a bot reply against a promise that requires a person. The same team owns the correction. | Reclassify the item as a Bug if the workflow permits it. |
| The report and the export need fixes with separate owners and release dates. | Link two independently tracked items to the Investigation. |

**Proposed safeguard.** Preview the [effects on the board](plan-board.md#what-changes-when-maya-chooses-bug)
before applying a change. Record the old and new types, actor, reason,
item revision and governing policy. If the item or applicable rules change
during review, show the revised proposal before accepting it.

### Which part of the promise shipped?

In [Jo's chat](../journeys/harbor-desk.md), the bot replied in eight
seconds. Jo waited seven minutes for a person. Maya's first note is
“Show how long customers actually wait for a person.”

Suppose the team agrees to show both times in the daily report and in
the export. The Product Requirements Document (PRD) records that promise.
The Engineering Requirements Document (ERD) specifies which events start
and stop each clock. An internal AI draft stops neither clock.

```mermaid
flowchart TD
    Idea["Maya's note"] -->|same item, more detail| Intent["Report both reply times"]
    Intent -->|documented in| PRD["PRD · Report and export"]
    PRD -->|refined by| ERD["ERD · Clock rules"]
    Intent -->|planned as| Epic["Epic · Make waiting time visible"]
    Epic --> Report["Story · Update the daily report"]
    Epic --> Export["Story · Update the export"]
    ERD -.->|informs| Report
    ERD -.->|informs| Export
    Report -->|verified in| A["Release A"]
    Export -->|planned for| B["Release B"]
```

In this example, the release owner can show Maya a check against Release A
where the report shows both times. The export still shows eight seconds
alone. The [board](plan-board.md#what-does-the-next-stage-need) should say
which part shipped and which part remains open. Whether customers receive
faster support is a separate outcome to measure.

The diagram illustrates one team's choices. A smaller change can keep its
acceptance criteria on the original item and go straight to verification.
A workflow can require specific documents at a particular handoff.

## Can different teams progress independently?

**Agreed direction.** One item can participate in several workflows at
once. Each [workflow participation](https://moonrockz.github.io/mission-control#workflow-participation)
keeps its own stage, responsibilities, maturity expectations and decisions.
A small project can start with a single workflow and board.

Suppose Maya wants to know whether Harbor Desk can release the revised
Premium report. Everyone is looking at the same feature.

| Workflow | Current stage | What the team can do |
| --- | --- | --- |
| Product | Criteria accepted | Maya can confirm which definition the report must use. |
| Engineering | Verification | The team can keep testing the calculation. |
| Privacy | Review | The reviewer can check which customer details appear in the export. |
| Delivery | Preparing release | The release owner can prepare the report while the export awaits review. |

**Proposed coordination rule.** Require privacy approval for the export
at the point of publishing it. Keep independent work moving. If a release
includes the export, explain which decision is missing and who can supply it.
If the export changes after approval, reassess the approval against that
revision before publishing. Keep the previous decision in history.

Choose [who decides what happens next](workflow-coordination.md) for each
interaction. The suite can direct a sequence of requests or let teams
respond independently under shared rules. Both forms of
[workflow coordination](https://moonrockz.github.io/mission-control#workflow-coordination)
preserve the authority of each participant.

### Which stage belongs to which workflow?

The MoonBit vocabulary relates an item to a
[workflow](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.mission-control/dictionary/delivery-model.ttl#L149-L153)
and a [stage](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.mission-control/dictionary/delivery-model.ttl#L202-L206).
Two lists alone cannot reliably pair each workflow with its stage.

**Proposed representation.** Give each participation a stable identity
linking the item, workflow revision and current stage. Link [live runs](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.mission-control/dictionary/delivery-model.ttl#L105-L108)
to that participation. Retrying a run preserves the item and its place
in the workflow. A [board](plan-board.md#one-item-on-several-boards)
can then name exactly which participation a move affects.

## Choose how to describe the work

**Agreed direction.** A team can use spec-driven development (SDD) for
work items and knowledge base documents. Teams can also work directly
in Mission Control without a framework or an external tracker.

**Proposed example.** Maya creates [a work item about the Premium report](local-work-search.md)
and links it to the existing promise of a reply from a person. The teams
working on that same item can choose different ways to describe their work.

| Team choice | What Maya can follow |
| --- | --- |
| No framework | The item, the promise and a check of the corrected report |
| Plain Markdown | A relevant section of the reporting team's `SPECS.md` |
| OpenSpec | A change and the specific requirements it addresses |
| Superpowers | A design and the implementation plan based on it |

Start from either side. A contributor can link an existing specification
to the item or select a requirement in the knowledge base and find the
work that addresses it. Keep the source, identity and revision of each
linked artifact. Archiving a change alone cannot close the item or prove
the promise was met.

**Proposed default.** Adding a link leaves the source document untouched.
Offer generation or synchronization only where the adapter supports it.
Show proposed edits and conflicts before writing. If the source changes
during review, refresh the comparison before applying it.

The MoonBit [intent guide](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/docs/guides/intent-sync.md)
and [acceptance scenarios](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/tests/intent-sync-acceptance/features/intent_sync.feature)
cover OpenSpec and Superpowers integration for product intent. The broader
work item journey above still needs verification in each implementation.

## Inspect intent separately from implementation

Use the [shared foundation for reuse](reuse.md) to trace a change in a requirement through review, verification and delivery.

Let a reader switch between proposed changes, agreed direction and implementation evidence for the same product or suite. Show which revision and method each result covers. If a requirement lacks evidence, display the gap. The score of a PRD or ERD describes the document. It cannot establish that its requirements have been delivered.

## Make responsibility explicit

Use RACI by default. For the [download journey](../milestones/download.md), a release engineer could be **Responsible** for verifying the package, a product owner **Accountable** for the outcome, a platform specialist **Consulted** on a failure and support **Informed** of availability. This is an example assignment.

A small project can let one maintainer fill multiple roles. An organization may require independent reviewers. Model alternative responsibility schemes through RDF. Check actual authority under the governing policy at the point of action. A role label or a confidence grade alone cannot authorize promotion.

## Support planning without imposing process

Let people compare combining and splitting changes, including the cost of repeated work, dependencies, review size and mandatory limits. Show generated volume separately while retaining provenance checks. Keep advisory thresholds distinct from enforcement.

A confidence assessment should expose the evidence used, missing checks, exclusions and uncertainty. Allow organization-specific measures and reports. AI can suggest a plan. The same policy checks must work without it.

## Open questions

The first confidence rubric and visualization remain open. Start live updates with filesystem observation. How the MoonBit and Scala implementations divide responsibility during migration is undecided.
