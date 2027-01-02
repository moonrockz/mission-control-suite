---
type: Roadmap
title: Mission Control product roadmap
description: Help a maintainer choose work across projects, trace a change and decide where to adopt it.
owner: Suite maintainers
status: draft
milestones:
  - milestone: /milestones/maintainer-plan.md
    confidence: high
  - milestone: /milestones/consumer-impact.md
    confidence: medium
  - milestone: /milestones/requirement-impact.md
    confidence: medium
  - milestone: /milestones/consumer-checks.md
    confidence: medium
  - milestone: /milestones/consumer-adoption.md
    confidence: low
---

# Mission Control product roadmap

**Proposed order.** You maintain projects in three ecosystems. A change is
ready upstream. Which repositories need your attention, which checks would
settle the question, and who can decide whether to take the change?

This is the plan for [Mission Control](products/mission-control.md) across
MoonBit, Scala and Blood. The [suite roadmap](roadmap.md) also covers goals
shared with other products.

At every milestone, check [command parity across interfaces](requirements/command-contracts.md).
Record which operations a maintainer can discover and run in each interface
and where coverage is still partial.

## Three decisions to try

These are candidate exercises. Each project chooses its own policy and
participants. Start with local examples before asking a project to adopt anything.

| Ecosystem | Maintainer question | What would help decide? |
| --- | --- | --- |
| [Moonrockz](https://github.com/moonrockz) | Can Mission Control Blood take a new [Moon-Lander Blood](https://github.com/moonrockz/moon-lander-blood) host revision? | Identify the pinned consumer, then compare Harbor Desk output and failure behavior before and after the update. |
| [Morphir](https://github.com/finos/morphir) | If a version of the Morphir intermediate representation changes, which readers need work? | Follow one versioned example to the [MoonBit reader](https://github.com/finos/morphir-moonbit) and a second implementation. See which can still read the previous example and where a compatibility result is missing. |
| [Eleven19](https://github.com/Eleven19) | Can a plug-in built with a newer [Extism PDK](https://github.com/Eleven19/extism-blood-pdk) run in the existing [Blood SDK](https://github.com/Eleven19/extism-blood-sdk) host? | Try the same exported function with the old and new plug-ins. Keep the host revision fixed and record the result for each pair. |

## What to deliver

1. [Choose the next review](milestones/maintainer-plan.md). See work from selected projects together, then return to one project's owners, milestones and access rules.
2. [Find affected consumers](milestones/consumer-impact.md). Start with a shared definition, find which projects use it and trace the consequences of changing it.
3. [Compare alternatives offline](milestones/requirement-impact.md). Reuse the publishing example on the [Scala roadmap](scala-roadmap.md) to test whether a maintainer can reopen a decision with its assumptions intact.
4. [Check the affected combinations](milestones/consumer-checks.md). Compare predictions with actual results and identify the next useful check.
5. [Track adoption separately](milestones/consumer-adoption.md). One consumer can upgrade while another stays pinned. Return later to see why.

## How the tools fit

**Mission Control is the knowledge, planning and decision layer.** A
maintainer can start with a term like “compatible”, find the definition
each project uses and trace it to a requirement, a check and the decision
it informed. When a team [shares a clarification](designs/promotion.md),
each project can decide whether to adopt it. Earlier decisions should
still point to the definition that applied at the time.

[auto-mate](products/software-factory.md) can contribute a repeatable check
to the plan. A project can also keep its existing command or CI job.
[Moon-Lander](https://github.com/moonrockz/moon-lander-suite) supplies
application hosting and diagnostics for tools that use it. A maintainer
should be able to inspect a plan offline without installing those tools.

The [Blood roadmap](blood-roadmap.md) starts with the Moonrockz dependency
because we can change a local copy and check the result ourselves. Try
Morphir and Eleven19 next to expose assumptions about languages, repository
layouts and release authority.

Confidence describes how sure we are of reaching each milestone. Record the
implementation, revision, inputs, result and limits for each condition in the
workflow ledger.
A milestone shared by two roadmaps has one owner decision. Keep separate
evidence for each implementation, including any that remain untested.
