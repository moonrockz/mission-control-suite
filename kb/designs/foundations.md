---
type: Design
title: Share behavior across implementations
description: Set ownership boundaries for the factory, policies, workflows, actors, event history and linked data.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Share behavior across implementations

**Architecture direction.** The suite owns the cross-product behavior.
The following ownership split guides future work. A repository name or
design target makes no claim about installed or released capabilities.

## Keep the first deployment small

Prefer a strongly typed Scala library for the factory engine and Scala as
a primary authoring platform. Keep existing authoring platforms and project
languages usable. Host services with Moon-Lander Scala and Kyo when needed.
Keep pure decisions embeddable. A CLI should work without a server, Mission
Control or a distributed runtime. Use Mission Control to manage the suite
and build the factory with its own tasks.

Start with journey milestones in Mission Control. The shared factory now
lives in [moonrockz/auto-mate](https://github.com/moonrockz/auto-mate).
Keep the [product charter](../products/software-factory.md) and
[portable task design](task-graphs.md) in the suite. Validate a second
consumer before extracting further shared libraries.

## Where decisions belong

Use the [shared policy design](policy-contracts.md) for rule packs,
knowledge projection, policy refinement, parameter binding and scoring.
Keep each product's implementation plan and execution evidence with its code.

| Responsibility | Boundary and first consumer |
| --- | --- |
| Policy evaluation | A shared evaluator explains inherited obligations, delegated authority, exceptions and decisions. A new assessment starts as advice. Explicit policy controls enforcement. |
| Workflow and state machines | A portable transition model connects [product and engineering lifecycles](lifecycle.md). Separate timers, storage and execution. Check revision and authority at each handoff. |
| Evidence and assessment | Use the [rubric design](rubrics.md) to explain inputs, missing coverage and confidence. A score cannot authorize a transition. |
| Event history | Use Moonrockz Eventing by default. Append decisions with an expected revision. Rebuild derived views without repeating external effects. |
| Linked data | Use [RDF Scala](../decisions/0002-treat-rdf-as-a-shared-moonrockz-foundation.md) for portable identities and graphs. Keep JVM integrations at the edge. |

Keep organization-specific vocabulary and responsibility models extensible
through RDF. A subtype must behave as its recognized parent. Use
`https://moonrockz.github.io/` for Moonrockz identifiers, preserve external
vocabulary identities and version early shared contracts in the `0.x.0`
series. Do not rename an identifier during a routine package upgrade.

## How can a team add context to a read-only source?

**Agreed direction.** Mission Control should support a
[knowledge overlay](https://moonrockz.github.io/mission-control#knowledge-overlay)
wherever a team needs to add properties or relationships while leaving
the original resource intact. This applies across the suite, including
work that uses no external tracker or specification framework.

**Proposed examples for Harbor Desk**

| Resource | What Maya adds | What remains unchanged |
| --- | --- | --- |
| [Tracked Bug](plan-board.md#what-if-the-other-team-needs-one-more-detail) | The affected report ID | The issue in the source tracker |
| Shared dictionary term “first human reply” | A link to the Premium plan's five-minute promise | The definition used by other products |
| Product requirement | A link to a failing check | The requirement text and the recorded test result |

**Proposed behavior.** Link each addition to the subject's stable ID.
Record who supplied it, the source revision they saw and where the
addition applies. Keep these records when rebuilding the
[local search index](local-work-search.md). Let Maya [contribute one
clarification](promotion.md) without sharing the rest of her overlay.

When a [knowledge projection](policy-contracts.md) includes an overlay,
identify its revision and the origin of each value. A check asking what
the source itself declares should still report a missing field. A check
that accepts local additions can use the supplied value and explain why.

**Proposed check.** Add the promise to the Premium workspace. Find the
term from that promise and confirm that another product using the same
term sees no local link. Remove the overlay and rebuild the index. The
link should disappear while the original term and promise remain.

## What changes when Maya turns off an overlay?

**Agreed direction.** Give each overlay its own identity and version.
Teams can [share overlays independently](factory-packages.md#can-a-team-adopt-just-the-board)
and combine them at personal, workspace, team, product, product suite
and organization scopes. Let people turn individual overlays on and off
while exploring. Use [policy](policy-contracts.md) to resolve disagreements.
Scope alone gives no authority to override a value.

**Proposed example.** Maya sees two times on the Premium report.
Which one should the team use to assess Jo's seven-minute wait?

| Source | What it says | What happens when Maya hides it |
| --- | --- | --- |
| Organization | Measure the first reply from a person. | The assessment still excludes the bot's reply. |
| Product | Premium customers have a five-minute guarantee. | The guarantee still applies to Jo. |
| Team | Aim to reply in three minutes. | The team target disappears from Maya's view. |
| Personal | Ask Sam about the delay. | Maya's reminder disappears. It stays private either way. |

Jo waited two minutes longer than promised. Hiding the product overlay
cannot change that result.

Show which overlays a shared assessment used, including their revisions
and any authorized refinements. Keep exploration settings separate from
those inputs. If a required overlay is unavailable, flag the gap before
making a decision that depends on it.

**Proposed check.** Have two teams supply different IDs for the same
[affected report](plan-board.md#what-if-the-other-team-needs-one-more-detail).
With no policy selecting one, reverse the load order and hide one overlay.
The write should remain blocked in both cases. Then apply a policy that
delegates the choice to the reporting team. Show the selected ID and
the rule that gave that team authority.

## Check existing foundations before expanding them

### Language support

- **Rego.** [ADR 0004](../decisions/0004-extract-rego-and-port-it-to-scala.md)
  sets the direction for `moonrockz/rego.mbt` and `moonrockz/rego-scala`.
  Start with one policy and a shared comparison. Keep authority, evidence
  and product configuration outside both engines.

### Runtime and integration

- **Eventing Scala.** Read the [port contract](https://github.com/moonrockz/eventing-scala/blob/b20d60f9682f86aa1d5332a163e254b4c21d4f57/PORTING.md)
  and its manifest first. Compare its primary and supplemental pins with
  the MoonBit source. Report actual gaps affecting replay, optimistic
  concurrency, duplicate delivery and cancellation. A catch-up pass is a
  hypothesis. Avoid moving pins to resolve a gap the consumer cannot show.

- **Moon-Lander.** Compare [existing actor specifications](https://github.com/moonrockz/moon-lander/tree/20c7061dacdb0ed83aa881b4f9327136e37c07ae/openspec/specs)
  with the [live workspace design](https://github.com/moonrockz/mission-control-scala/blob/649892dafba7e27efebfa6578f1337cfa937f7d8/docs/live-workspaces.md).
  Use a common runtime for typed and virtual actors within each language.
  Logical identity, activation, ordering, retirement and recovery should have
  shared conformance examples. Event sourcing is optional for actors. Keep
  Pekko optional and defer distributed placement until a user needs it.

### Data and documentation

- **RDF Scala.** Keep the [portable data type decision](../decisions/0003-reuse-kyo-data-types-in-portable-rdf.md).
  Run one identity and query fixture on JVM, Scala.js and Native. Check the
  runtime dependency graph for JMH leakage. Keep RDF4J or a future Jena
  adapter replaceable. Decide whether another parser is needed from the
  first missing consumer operation.

- **Scala documentation.** Use Laika with checked snippets and Scaladoc
  where applicable. Keep local site generation independent of credentials.
  Verify navigation through an assembled site and check published URLs
  separately after an authorized deployment.

## Define the first boundary by a journey

A product owner changes a shared term. The workspace observes a new
revision, projects its effects, marks earlier assessments stale and shows
who can decide. Try that path locally before introducing services. Each
participating repository should keep its own executable fixtures and
revision-specific evidence. A snapshot of a proposal is never proof of
a working integration.
