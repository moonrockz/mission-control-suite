---
type: Guide
title: Software factory coverage register
description: Find the decision, design, proposed requirements, planned checks and gaps behind each factory capability.
owner: Suite maintainers
---

# Software factory coverage register

Start here to pick up a design discussion or scope an implementation.
The first journey is a developer asking **what will build, what can I keep,
and who can change my files?** The [product requirements](requirements/factory-prd.md)
describe the outcome. The [delivery roadmap](factory-roadmap.md) follows
the separate journey from a download to promotion.

## How to read the record

- **Agreed** describes intended behavior. An accepted decision records why.
- **Proposed** marks draft requirements, interfaces, check cases and sequencing.
  **Exploration** identifies a possibility or a question that still needs a decision.
- **Observed** means an identified probe or implementation showed a specific
  result. Follow its limits before relying on it. No new runtime or release
  is certified by this register.

The checked [auto-mate revision](evidence/factory-tools.md) recognized
build markers. Read the [original graph design](designs/task-graphs.md)
for the version-change example and the [additional probes](evidence/factory-probes.md)
for the limits of the Scala and tooling experiments.

The [CI campaign examples](proposals/reuse.md#why-compare-these-cases)
explain why we separate output reuse, evidence eligibility and the reason
an attempt ended. They are historical reports, separate from the local probes.

## Find the next question

Each number below identifies `factory-N` in the
[engineering requirements](requirements/factory-erd.md) and case N
in the [test plan](requirements/factory-tests.md). The
[factory map](requirements/factory-map.md) and
[execution map](requirements/factory-execution-map.md) record the machine-readable
relationships. All cases are **planned**.

| Agreed direction | Cases | Evidence or outstanding question |
| --- | --- | --- |
| [Typed tasks and versioned graphs](designs/task-model.md) | 1, 6 | Kyo declaration order observed. Prove another reader and expansion validation. |
| [Independent analysis providers](designs/task-graphs.md#who-said-this-test-matters) | 2 | A direct MoonBit query missed an indirect test. Blood needs a pinned experiment. |
| [Module addresses, matrices and queries](designs/task-selection.md) | 7 | Shell behavior observed. Settle default scope and selection rules. |
| [Snapshots, cache equivalence and evidence](designs/snapshot-reuse.md) | 3, 8 | Local cache observations only. Compare reuse predictions with full checks. |
| [Execution history and external scheduling](designs/execution.md) | 4 | Exercise shutdown, retry and external authority separately. |
| [Incremental adoption in Mission Control](designs/factory.md#move-one-task-at-a-time) | 19 | Compare the asset check before redirecting any command. Embedding and packaging remain proposed. |
| [Local automation sessions](designs/execution.md#what-stays-live-between-edits) | 18 | Show which edit a browser check covered. Cross-process attachment remains open. |
| [Execution policies and long-running tasks](designs/execution.md#when-can-browser-tests-use-a-development-server) | 16, 17 | Test independent policy choices, readiness, loss of service and shutdown ownership. |
| [Inspect before setup](designs/task-graphs.md#what-can-i-learn-before-setup) | 5 | [Filename inspection and a separate manifest probe](evidence/local-inspection.md). Static task discovery remains proposed. |
| [Offline planning and portable readers](designs/factory.md) | 5 | Demonstrate one plan across sbt and MoonBit without loading either build. |
| [Capabilities, isolation and delegation](designs/factory-authority.md) | 9 | Restricted selector demonstrated. Enforcement and hostile-code isolation remain open. |
| [Resource references and mutable caches](designs/factory-resources.md) | 10 | Prove local materialization and a second provider before extraction. |
| [Ownership, ejection and reconciliation](designs/resource-bindings.md) | 11, 12 | Exercise edits, late builds and the absence of a comparison base. |
| [Package distribution and bindings](designs/factory-packages.md) | 13 | Check one package with two ownership policies. Manifest encoding remains open. |
| [Provisioning and effective toolchains](designs/factory-tools.md) | 14 | A launcher and build reported different versions. Test offline and externally managed setups. |
| [Portable invocations and standalone SDKs](designs/factory-tools.md#grow-support-incrementally) | 15 | Command metadata observed. Demonstrate round trips and preservation of handwritten semantics. |

## Decisions worth revisiting

- [0006 · Version the portable task graph](decisions/0006-version-the-task-graph.md)
  weighs independent readers against the cost of adapters.
- [0007 · Scope reuse to task inputs](decisions/0007-scope-reuse-to-task-inputs.md)
  explains why an unrelated commit need not invalidate a verified artifact.
- [0008 · Preserve ownership on update](decisions/0008-preserve-ownership-on-update.md)
  preserves the option to merge or replace after ejection.

For adjacent decisions see [release identity and rollback](designs/release-identity.md),
[policy contracts](designs/policy-contracts.md), [lifecycle responsibilities](designs/lifecycle.md),
[impact](designs/impact.md), [scenarios](designs/scenarios.md) and
[ownership across implementations](designs/foundations.md).

## Proposed handoffs

1. **Factory maintainers** start with a static graph for the
   [local Mission Control web edit](designs/execution.md#did-the-browser-check-exercise-my-edit).
   Use the auto-mate self-build as the second example. Show the same prerequisites and errors in
   a second reader. Leave execution disabled during preview.
2. **Integration authors** resolve only the tools for that selection.
   Record actual attempts before proposing reuse. Keep ordinary checks
   in the [shadow comparison](proposals/reuse.md).
3. **Resource and policy maintainers** exercise ownership conflicts and
   authority with disposable providers. Keep signing and publication simulated.
4. **Delivery contributors** compare the original plan, expansions,
   authority and results. Show an unknown outcome explicitly in Mission Control.

When a new decision lands, update its row and dictionary terms. Add
a requirement or case when behavior changes. Link revision-bound
evidence separately and state which gaps remain. Check approval with
the responsible owner before recording acceptance. See the
[implementation handoffs](proposals/handoffs.md) for dependencies.
