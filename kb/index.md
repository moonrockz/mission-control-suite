---
okf_version: "0.3"
title: Mission Control Suite
description: Shared product knowledge, milestones and artifact examples.
---

# Mission Control Suite

## Start with Harbor Desk

Harbor Desk is our fictional reference product. Read the customer story
first, then try the same question in Mission Control.

- [Did Jo get help in time?](journeys/harbor-desk.md) - A customer needs a missing lamp and a product owner has to decide when a bot should answer.
- [Which wait did the report measure?](examples/harbor-desk.md) - Trace the two meanings of reply time in Harbor Desk with the Scala CLI.
- [Who gets Maya's clarification?](designs/promotion.md) - Follow a local contribution into a shared dictionary and see which teams use it.

## Implementation evidence

Each entry states what was observed, how and at which revision. Source inspection cannot prove runtime behavior. An absent entry means this index has no evidence for that claim.

- [What the build tools revealed](evidence/factory-tools.md) - A MoonBit reference query missed an indirect test and sbt reported a verifiable JAR digest.
- [What a local checkout reveals before setup](evidence/local-inspection.md) - Compare the current auto-mate inspector with the declarations in Mission Control's MoonBit and mise files.
- [What the factory experiments established](evidence/factory-probes.md) - Read the limits of the Kyo, Safe Scala, shell, toolchain and CLI description experiments.
- [Check a shared decision with Mission Control](evidence/policy-authoring.md) - Three edits to the same ADR exposed independent checks for ownership, reasoning and filename layout.
- [Check an accepted decision with the MoonBit CLI](evidence/rego-owner-51ab24cb.md) - The missing-owner finding cleared after repair while a separate status warning remained.
- [Pack-local Rego helpers at 3ceeb765](evidence/rego-3ceeb765.md) - Four local documentation fixtures passed with inline helpers shared by checks in one rule pack.
- [Mission Control workflow definitions at 473db45b](evidence/workflows-473db45b.md) - Source inspection of browser checks, smoke tests and experimental publication.
- [Local catalog checks at 38c552d and 151757c2](evidence/catalog-38c552d.md) - Local CLI results for pinned terms and a missing decision owner in two repository snapshots.
- [Requirement scorecards at c7a62ae](evidence/requirements-c7a62ae.md) - Local scorecard results for PRDs and ERDs with and without requirement statements.
- [Requirement formats and OpenSpec mappings at 7b81cad](evidence/formats-7b81cad.md) - Local scorecards and resource facts for grouped, tabular and mixed examples.
- [Link scoring and requirement relationships at 1ea96ec](evidence/links-1ea96ec.md) - Local scorecard checks for missing files, incorrect references and restored links.
- [Catalog checks for the impact proposal at 065b12e](evidence/impact-065b12e.md) - Check requirement identities, document scores and relationship validation in a larger bundle.
- [Engineering catalog checks at 4b30b54](evidence/impact-4b30b54.md) - Local validation of the impact ERD, requirement map and test plan.
- [ADR scorecards at 89069e7](evidence/decisions-89069e7.md) - Local scores for real decisions, incomplete comparisons and missing rationale.
- [MADR scorecards at 6491ddc](evidence/madr-6491ddc.md) - Verify option counts and separate rationale scoring after the MADR migration.
- [Decision confidence checks at 3eb8ef1](evidence/decision-confidence-3eb8ef1.md) - Verify that explaining uncertainty earns equal credit at every confidence level.
- [ADR filename checks at b0dc0e0](evidence/adr-filenames-b0dc0e0.md) - Measure the penalty for malformed filenames and duplicate ADR numbers.
- [Journey diagram checks at 2ea838c](evidence/journey-diagrams-2ea838c.md) - Verify one deduction per journey and recovery when a diagram returns.
- [Scala documentation and RDF checks at dac73ff](evidence/scala-sites-dac73ff.md) - Trace two planned checks through the portable RDF model and verify the three local Laika sites.
- [Trace mapped requirements at 1f215b5](evidence/scala-trace-1f215b5.md) - A packaged JVM query reproduced all 19 relationships in the two suite maps.
- [Compare verification scenarios at 4b3a962](evidence/scala-planning-4b3a962.md) - Three local proposals showed how the point of verification changes the predicted effects on access and publishing.
- [Reopen and reassess forecasts at 775771b](evidence/scala-history-775771b.md) - Separate JVM processes preserved the original gap, a failed import check and its passing retry in a local Eventing history.
- [Explain evidence applicability at 7c5f307](evidence/scala-applicability-7c5f307.md) - Five offline comparisons distinguished a changed Account definition from a change to the accepted reviewer.
- [Inspect the import gap at 42a5e8b](evidence/scala-gap-42a5e8b.md) - The import gap retained its original assignments and both forecasts while a newer result was available for inspection.
- [Check the offline journey at f4c9c19](evidence/scala-offline-f4c9c19.md) - The staged CLI kept a missing result, a failure and an unconfirmed pass visible alongside four resolved scope links.
- [Trace Harbor Desk reply times at 4a3fc0d](evidence/scala-support-4a3fc0d.md) - Two offline comparisons traced the report and Premium promise to different definitions of a reply.
- [Combine Harbor Desk and suite folders at 855be0e](evidence/scala-folders-855be0e.md) - The staged Scala CLI traced suite requirements beside Harbor Desk with both checkouts protected from writes.

## Proposals

- [Keep Rego in files beside a rule pack](proposals/rule-pack-sources.md) - Let a policy author edit one Rego file and see every affected check without copying source into YAML.
Ideas awaiting a decision or experiment.

- [Choose the next delivery thread](proposals/handoffs.md) - Copy one assignment with its owner, starting point, dependencies and acceptance checks.
- [Compare task reuse with full verification](proposals/reuse.md) - Proposed experiment to measure savings and detect unsafe reuse before changing required checks.
- [Combine scorecards for one document](proposals/scorecards.md) - Help an author see which checks ran and which words still need a precise meaning.

## Agreed designs and decisions

The intended behavior and its rationale. Agreement alone says nothing about implementation or release.

- [Plan a build across toolchains](designs/task-graphs.md) - Follow a change through a task graph and explain who suggested, ran or reused each check.
- [Describe work before running it](designs/task-model.md) - Trace a task from a typed declaration to a validated plan, including work discovered later.
- [Find the right build variant](designs/task-selection.md) - Resolve a short command, a graph query or a shared link to the same task selection.
- [Keep a build when the workspace changes](designs/snapshot-reuse.md) - Separate snapshot history, task equivalence, artifact integrity and the continuing value of a test result.
- [Explain who may sign a build](designs/factory-authority.md) - Trace capability requests, grants, delegation and observed use separately from the build graph.
- [Use the same output in different workspaces](designs/factory-resources.md) - Follow a promised output to verified bytes while keeping mutable compiler caches separate.
- [Update an ejected file without taking it over](designs/resource-bindings.md) - Keep local ownership through refresh, merge, reconciliation and explicit adoption.
- [Share a package across projects](designs/factory-packages.md) - Distribute related resources once while letting each consumer choose ownership and installation policy.
- [Resolve a tool and describe its invocation](designs/factory-tools.md) - Use existing project pins, distinguish a launcher from the effective toolchain and reuse bindings outside the factory.
- [Explain the same policy result in both products](designs/policy-contracts.md) - Follow an ADR from its source document to the check, finding, score and authority behind the result.
- [Explain who scheduled work and why](designs/execution.md) - Connect task inputs, authority, capacity, attempts and costs to the delivery decision.
- [Share behavior across implementations](designs/foundations.md) - Set ownership boundaries for the factory, policies, workflows, actors, event history and linked data.
- [From candidate to recoverable release](designs/release-identity.md) - Keep the same bytes through promotion, late platform delivery and recovery.
- [Software factory architecture](designs/factory.md) - Agreed design for a portable factory that can run locally or participate in an existing pipeline.
- [Who decides what happens next?](designs/workflow-coordination.md) - Compare orchestration and choreography when a release needs a privacy review.
- [Product and delivery responsibilities](designs/lifecycle.md) - Agreed design for connecting product outcomes, engineering work and accountable decisions.
- [Explain what a change affects](designs/reuse.md) - Share evidence and reassess only the work affected by a change.
- [Follow different kinds of work on the Plan board](designs/plan-board.md) - Keep the existing workflow lanes while adding local and dictionary-defined work items.
- [Find a work item and the knowledge behind it](designs/local-work-search.md) - Follow a support issue across a board, a shared dictionary and a product requirement.
- [Compare predicted and observed impact](designs/impact.md) - Trace a change across products before and after it happens, even without the software factory.
- [Compare planning scenarios](designs/scenarios.md) - Explore alternatives against a common baseline without changing the workspace.
- [Compose rubrics and explain results](designs/rubrics.md) - Trace a product assessment through each contributing scorecard to the findings and evidence.
- [Delivery direction](decisions/delivery.md) - Keep delivery decisions separate from the evidence that supports them.
- [Share artifact kinds by identifier](decisions/0001-share-artifact-kinds-by-identifier.md) - Use a versioned RDF vocabulary with a pinned copy in each consumer.
- [Treat RDF as a shared Moonrockz foundation](decisions/0002-treat-rdf-as-a-shared-moonrockz-foundation.md) - Keep resource identity consistent across products and runtimes.
- [Reuse Kyo data types in portable RDF](decisions/0003-reuse-kyo-data-types-in-portable-rdf.md) - Share error and absence types while leaving the effect runtime optional.
- [Extract the MoonBit Rego engine and port it to Scala](decisions/0004-extract-rego-and-port-it-to-scala.md) - Give both engines a shared behavioral contract and keep Mission Control responsible for product policy.
- [Share policy contracts in the suite](decisions/0005-share-policy-contracts-in-the-suite.md) - Give both Mission Control implementations one place to check expected policy behavior.
- [Version the portable task graph](decisions/0006-version-the-task-graph.md) - Give different authors, planners and readers one inspectable description of work.
- [Scope reuse to task inputs](decisions/0007-scope-reuse-to-task-inputs.md) - Keep execution history tied to a snapshot while checking artifacts and evidence on their own merits.
- [Preserve ownership on update](decisions/0008-preserve-ownership-on-update.md) - Let a developer refresh an ejected binary or merge upstream changes into a user-owned workflow.

## Products and ownership

Charters describe purpose and responsibility.

- [Mission Control Suite](suite.md) - The shared home for product decisions, terms and delivery outcomes.
- [Mission Control](products/mission-control.md) - Connect product knowledge to the work and evidence behind it.
- [auto-mate](products/software-factory.md) - Define repeatable automations, including the Moonrockz software factory.

## Journeys and plans

These are targets. Check the ledger for results and owner decisions.

- [Mission Control product roadmap](mission-control-roadmap.md) - Help a maintainer choose work across projects, trace a change and decide where to adopt it.
- [Mission Control Blood roadmap](blood-roadmap.md) - Extend the local comparison CLI to trace consumers, read plans and review verification results.
- [Mission Control Blood](blood.md) - Deliver local Mission Control workflows through an independent native Blood CLI.
- [Suite roadmap](roadmap.md) - First share a document rule, then trace a working download.
- [Software factory roadmap](factory-roadmap.md) - A proposed path from a working download to a deliberate Stable promotion.
- [Software factory coverage register](factory-coverage.md) - Find the decision, design, proposed requirements, planned checks and gaps behind each factory capability.
- [Scala Primary roadmap](scala-roadmap.md) - Ordered milestones for the Scala 3 + Kyo port of Moon-Lander, Rego, Eventing, and Mission Control.
- [Delivery](delivery.md) - Connect a product need to a verified result across repositories.
- [Scala Primary](scala-primary.md) - Deliver the Moonrockz Scala 3 and Kyo ecosystem port and emerging Scala-first Mission Control capabilities.
- [Adopt a document rule](journeys/adopt.md) - A project owner checks one document without adopting a whole process.
- [Choose where to require verification](journeys/requirement-impact.md) - A product owner explores two ways to protect publishing before changing a requirement.
- [Choose the next review across projects](milestones/maintainer-plan.md) - A maintainer can find the next decision and the person responsible in each selected project.
- [Find affected consumers across repositories](milestones/consumer-impact.md) - A maintainer can explain which consumers to investigate and what remains unknown.
- [Review checks for an exact consumer and producer](milestones/consumer-checks.md) - A maintainer can tell which revision pairs were checked and which still need evidence.
- [Track adoption by consumer](milestones/consumer-adoption.md) - Project owners can adopt, defer or reverse the same change independently.
- [Compare selected folders in Blood](milestones/blood-folders.md) - A local comparison can follow declared links from a library to a consumer in another checkout.
- [Read a local roadmap in Blood](milestones/blood-planning.md) - A maintainer can inspect milestone order and confidence from a suite knowledge bundle offline.
- [Inspect saved compatibility results in Blood](milestones/blood-results.md) - A maintainer can review a saved check alongside a dependency path without rerunning it.
- [Assess a requirement change offline](milestones/requirement-impact.md) - A product owner can compare two changes and explain the consequences before committing to either.
- [Adopt one rule offline](milestones/adopt.md) - A project owner can reuse one shared document kind and test its rule offline.
- [Run a verified Linux download](milestones/download.md) - A Linux user gets a working Insiders download without waiting for another platform.
- [Explain readiness for one download](milestones/readiness.md) - A reviewer can trace a target to its checks, gaps and decision authority.
- [Promote verified bytes to Stable](milestones/promote.md) - A release owner can promote an optimized artifact and finish remaining targets safely.
- [Moon-Lander Scala Wave J1 parity](milestones/moon-lander-j1-parity.md) - Complete Wave J1 core, diagnostics, configuration, logging, and hosting parity across JVM, Scala.js, and Scala Native.
- [Moon-Lander Scala Wave J2 parity](milestones/moon-lander-j2-parity.md) - Verify actor semantics (A1) and close remaining Wave J2 mediator, actor, and eventing parity gaps.
- [Moon-Lander Scala Wave J3.3 SignalR compatibility](milestones/moon-lander-j3-signalr.md) - Verify SignalR cross-peer wire compatibility and retire temporary kyo-http WebSocket workarounds.
- [Moon-Lander Scala Wave J4 ecosystem slices](milestones/moon-lander-j4-slices.md) - Deliver OpenRPC rollout, notebooks, plugins (+ TCK), and Sigstore (+ TCK) modules in moon-lander-scala.
- [Pure-Scala OPA Rego engine (RE1–RE3)](milestones/rego-scala.md) - Establish MoonBit Rego conformance cases, extract rego.mbt, and deliver a clean-JVM moonrockz/rego-scala engine integrated with mission-control-scala.
- [Mission Control Scala P1 core journeys](milestones/mc-scala-p1.md) - Deliver Scala mission-control-tools validation, project CLI, and headless JVM server on Moon-Lander Scala.
- [Mission Control Scala P2 agents and polyglot extensions](milestones/mc-scala-p2.md) - Run Kyo-bounded concurrent agents and optional polyglot extension runtimes in mission-control-scala.
- [Software factory TCK automation and clean-JVM verification](milestones/factory-conformance.md) - Add a Mission Control TCK conformance agent with progressive skills and verify enterprise checkouts without MoonBit binaries.
- [Eventing Scala parity and release hardening](milestones/eventing-scala-hardening.md) - Harden Maven Central sbt-release publishing, resolve Scala Native PostgreSQL connectivity on macOS, and verify E1 Eventing parity.

## Requirements and test plans

The following product requirements apply to every Mission Control implementation.

- [Use the same Mission Control operations from the CLI and UI](requirements/command-contracts.md) - Give each product operation one shared command contract, a tool registry entry and equivalent CLI and UI behavior.
- [Check command parity across interfaces](requirements/command-contracts-tests.md) - Verify registry coverage, repeat an operation in both interfaces and check permissions and effects.
- [Trace command requirements to parity checks](requirements/command-contracts-map.md) - Link each shared command requirement to the cases that exercise it.
- [Recover when a running Mission Control gets in the way](requirements/instance-recovery.md) - Explain why an installation is stuck, and repair only what is safe to repair, in every Mission Control implementation.
- [Check recovery from a stuck instance](requirements/instance-recovery-tests.md) - Exercise diagnosis and repair against older, newer, busy, silent and abandoned instances.
- [Trace recovery requirements to their checks](requirements/instance-recovery-map.md) - Link each recovery requirement to the cases that exercise it.

Proposed requirements and examples of planned verification.

- [Explain a portable build plan](requirements/factory-erd.md) - Let a developer inspect dependencies and challenge a proposed reuse decision before execution.
- [Know what a build will change](requirements/factory-prd.md) - Let developers and release owners inspect a plan and decide which outputs and permissions they can rely on.
- [Trace the factory checks](requirements/factory-map.md) - Follow a portable build requirement to its prerequisites and planned verification.
- [Trace the execution requirements](requirements/factory-execution-map.md) - Follow a shared browser check from its execution policy to server readiness and shutdown.
- [Challenge a build plan before trusting it](requirements/factory-tests.md) - Check dependency paths, incomplete analysis, invalid reuse and externally controlled execution.
- [Compare rule pack readers](requirements/rule-pack-tests.md) - Check sources, imports, metadata, policy settings and reuse against one set of examples.
- [Preview the impact of a requirement change](requirements/requirement-impact.md) - Compare two verification policies and show affected users, evidence gaps and responsibilities.
- [Evaluate two requirement changes offline](requirements/requirement-impact-erd.md) - Isolate alternatives, trace effects and preserve the evidence behind a saved forecast.
- [Trace the impact requirements](requirements/requirement-impact-map.md) - Connect the six product requirements to engineering conditions and planned checks.
- [Check the offline Account comparison](requirements/requirement-impact-tests.md) - Test isolated alternatives, evidence gaps, reviewer decisions and a return to a saved forecast.

- [Adopt one artifact kind](examples/prd.md) - Let a project owner reuse a shared term and keep local policy.
- [Trace the owner check](examples/relationships.md) - Follow product intent to engineering requirements, checks and evidence.
- [Resolve terms offline](examples/erd.md) - Verify the installed vocabulary and preserve project terminology.
- [Resolve terms without the publisher](examples/catalog-2.md) - Check offline use of the pinned catalog in two repositories.
- [Test the catalog journey](examples/test-plan.md) - Check offline reuse, rule selection and workflow evidence.
