---
type: Design
title: Who decides what happens next?
description: Compare orchestration and choreography when a release needs a privacy review.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Who decides what happens next?

**Agreed direction.** Define [workflow interactions](https://moonrockz.github.io/mission-control#workflow-interaction)
independently of the workflows they connect. A suite can coordinate a release
across products. A small project can start with one rule that responds to
a pull request. Each participating workflow retains control of its decisions.

## Two ways to coordinate the same review

At [Harbor Desk](lifecycle.md#can-different-teams-progress-independently),
Maya wants to publish a customer report. The download includes an export
that needs privacy approval. Engineering finishes verification. Who asks
for a review, and who decides whether the release can proceed?

### Orchestration

In [orchestration](https://moonrockz.github.io/mission-control#orchestration),
a designated coordinator directs the overall sequence. Here the suite's
release workflow requests a privacy review for the verified export, tracks
the response and decides when to ask the release owner to publish.
The privacy reviewer retains authority to approve or refuse.

### Choreography

In [choreography](https://moonrockz.github.io/mission-control#choreography),
participants agree on what they will observe and how they may respond.
Engineering records that the export passed verification. Privacy sees that
event and opens a review under its own rules. Delivery checks for a matching
approval before offering publication to the release owner. No workflow
directs the full sequence.

Both approaches can use events. To tell them apart, trace who decides
the next step **across** workflows. A team can combine them. For example,
the release workflow can orchestrate required reviews while the support team
independently prepares release notes when it observes a verified build.

## What does an interaction need to say?

**Agreed direction.** Define a [workflow interaction contract](https://moonrockz.github.io/mission-control#workflow-interaction-contract)
as a declarative resource with its own identity and revisions. It describes
how participants coordinate. A [stage contract](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.mission-control/dictionary/delivery-model.ttl#L93-L95)
describes which artifacts a single stage requires and produces.

Keep the [workflow interaction history](https://moonrockz.github.io/mission-control#workflow-interaction-history)
separate. Two export reviews can use the same contract revision. Each has
its own identity, events and outcome. A maintainer should be able to
follow a decision back to the rule and the exact export it covered.

**Proposed example.** The release owner inspects the privacy review rule.

| Question | Example |
| --- | --- |
| Which participants does this connect? | Engineering, Privacy and Delivery for the same [work item](plan-board.md#one-item-on-several-boards). |
| What starts the interaction? | Engineering verifies an export intended for publication. |
| What must match? | The review must cover the export revision in the release. |
| Who may act? | Privacy owns the review. The release owner authorizes publication. |
| What goes in and comes back? | Supply the export revision and verification result. Expect an approval or refusal identifying that revision. |
| What if nobody responds? | After 48 hours, ask the privacy lead to follow up. Keep publication pending. |
| What waits? | Publishing that export waits. Work on the report can continue. |
| What explains the outcome? | Link the rule revision, observation, decision, actor and affected release in the event history. |

A handoff or trigger can request work. Dependencies and synchronization
points can hold a particular transition. Feedback can reopen a question.
A changed input can invalidate an earlier assessment for the new revision.
An escalation can direct attention to the accountable owner. None of
these interactions grants permission by itself.

## How does a team reuse this review?

[Workflow composition](factory-packages.md#how-can-teams-compose-a-workflow)
defines how the team assembles its release workflow. Coordination describes
who decides what happens next during a release. For example, a team can
embed the shared review in a release stage and still let Support respond
independently when approval arrives.

## What if the deadline changes during review?

**Agreed direction.** Let people inspect, simulate and compare revisions
before choosing whether to apply a change to active work. Mission Control
and auto-mate should interpret the same contract. A simulated decision
cannot serve as evidence of a real review.

**Proposed behavior.** Maya has waited 30 hours for a response. She
[compares two revisions](scenarios.md) using the same export, request
time and observation time.

| Rule | What Maya sees |
| --- | --- |
| Active revision A | Follow up after 48 hours. There are 18 hours left. |
| Proposed revision B | Follow up after 24 hours. A follow-up would be due now. |

The preview sends no reminder and changes no deadline. Saving B for new
reviews leaves this review on A. To adopt B here, show the affected review,
check current permissions and ask for confirmation. If a reviewer answers
before confirmation, refresh the preview. Record any adoption in the
history and preserve earlier decisions under A.

This proposal follows the MoonBit [trigger adoption design](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/docs/guides/automation.md#change-a-run-already-in-progress).
Its application across workflows still needs verification.

## How to check the design

Run the same example with each coordination style.

- **Matching approval.** The owner can consider publication. A ready
  release still requires the owner's decision.
- **Revised export.** Approval for the old export stays in history. Show
  why it cannot satisfy the new request. Leave unrelated work alone.
- **Repeated notification.** Deliver the same verification event twice.
  Explain the existing review without opening a duplicate.
- **Independent adoption.** Start two reviews under A. Preview B for both
  and adopt it for one. Verify that the other deadline stays unchanged
  and that each history explains the applicable rule.

These are proposed checks for Mission Control. They make no claim about
current runtime support.
