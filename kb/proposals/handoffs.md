---
type: Proposal
title: Choose the next delivery thread
description: Copy one assignment with its owner, starting point, dependencies and acceptance checks.
owner: Suite maintainers
status: draft
artifact_kind: https://mission-control.local/ns/artifact-kind#proposal
---

# Choose the next delivery thread

**Proposed work split.** Start with **R1** to shape how authors work in
Rego. A team interested in the customer journey can take **H1** independently.
For delivery cost, start with **C1**. Each block is a separate request.
Owners are roles. No thread has been assigned or started by this plan.

## How to use these assignments

1. Copy the common instructions and one assignment. Use a new working branch based on the named revision. Confirm prerequisites against the latest evidence before starting.
2. Keep implementation in the owning repository. Link a result to its scenario, exact inputs, revision, command, observed output and limits. Keep proposals, assessments and authorized decisions distinct.
3. Return acceptance evidence to the suite owner for the [roadmap](../roadmap.md). Coordinate edits to shared indexes, catalogs and fixtures through one owner.

```text
Read the owning repository's guidance first. Resolve and record the suite
baseline from moonrockz/mission-control-suite at feat/trace-suite-requirements.
Use the listed product revision or a reviewed descendant. Check for newer
work and preserve it. Work locally only. No PR, push, CI dispatch, settings,
release, storage provisioning or cleanup. Stop for unresolved design or
cost decisions. Report what ran, what failed and what remains unverified.
```

## Write and share a policy

Read the [verified inline baseline](../evidence/rego-3ceeb765.md) and
[proposed file contract](https://github.com/moonrockz/mission-control/blob/51ab24cbfbfe01038b8068b93117b09dad08b8ff/kb/mission-control/plans/rule-pack-sources.md).
The first decision is whether one file may expose several independently
budgeted entry rules. The location of a file and the identity of its Rego
package are separate concerns.

### R1 · Review the file contract first

```text
Knowledge maintainer, moonrockz/mission-control at 51ab24cb. No dependency.
Start with kb/mission-control/plans/rule-pack-sources.md. Walk a policy
author through moving two list checks and their helper out of YAML.
Show inline, mixed and file-only layouts. Compare two entry files with
one file and two named rules. Specify pack-relative paths, storage roots,
source limits, snapshots, diagnostics, budgets and invalidation on helper
edits. Show expected failures for missing, escaping, changing or duplicate
inputs. Return a proposed grammar and test matrix for approval before code.
```

### R2 · Install the same rule in a second project

```text
Standards maintainer, moonrockz/mission-control from 51ab24cb. Wait for
an approved and tested R1 reader. Use kb/mission-control/plans/rule-pack-sources.md
and the suite's kb/milestones/adopt.md. Compare a pinned file tree with a
self-contained export of rules/user-docs.yaml. Try both offline in isolated
suite and mission-control-scala fixtures. Check reader version, module
identity, local overrides, conflicts, upgrade, rollback and identical
scores. Report differences from existing docs checks. Keep enforcement opt-in.
```

### K1 · Adopt the document catalog

```text
Suite knowledge maintainer, moonrockz/mission-control-suite. Independent
of R1. Use kb/milestones/adopt.md and kb/examples/test-plan.md. Reproduce
the four shared identities at one digest offline in two projects. Show a
missing ADR owner fails and the fix clears it without affecting other
kinds. Exercise a numbered MADR with genuine alternatives, a journey with
a diagram and a test plan without execution results. Record gaps and
observations separately. Leave milestone acceptance to the owner.
```

### D3 · Explain a grade

```text
Scoring maintainer, moonrockz/mission-control at 51ab24cb. Use existing
suite fixtures and kb/designs/rubrics.md. No R1 dependency. Own scoring
fixtures only. Follow kb/mission-control/plans/delivery-perspective.md.
Show PRD and ERD grades with zero and one functional or non-functional
requirement. Compare grouped EARS requirements with an ID table using
short descriptions or dedicated files. Penalize mixing the two patterns.
Trace an OpenSpec change to its PRD. Contrast GitHub and bank Account,
a broken link and a changed definition. Explain duplicate penalties,
confidence and missing evidence separately from fulfillment.
```

## Deliver the right download

Use the [trunk experiment](https://github.com/moonrockz/mission-control/blob/51ab24cbfbfe01038b8068b93117b09dad08b8ff/kb/mission-control/plans/trunk-verification.md),
[delivery policy](../decisions/delivery.md) and [release design](../designs/release-identity.md).
C1 can proceed alongside C2. Neither changes a live gate.

### C1 · Measure safe reuse

```text
CI maintainer, moonrockz/mission-control at 51ab24cb. Start now with
kb/mission-control/plans/trunk-verification.md. Replay one Linux task
against known outcomes in shadow mode. Cover a direct push, an integrated
tree changing during evaluation, a stale bundle and an unknown input.
Report time to green and to land, runner minutes by platform, reuse
eligibility, actual hits, missed invalidations and inconclusive cases.
Show when full checks are needed. Keep gates intact and the queue off.
```

### C2 · Trace one Linux download

```text
Release maintainer, moonrockz/mission-control at 51ab24cb. Start with
kb/mission-control/plans/trunk-verification.md and the suite download
milestone. Check the fast-track change's live evidence read-only. Rehearse
a new optimized Linux candidate locally. Verify unchanged deliverables
skip building. Trace changed inputs through version stamping, isolated
commit, generated bundle, manifest, signature, provenance and installed
version. Simulate broken links, stale versions and a delayed Mac. No
publication. Never promote dev-2.
```

### C3 · Complete or recover a Stable release

```text
Release maintainer, moonrockz/mission-control from C2's verified fixture.
Use suite kb/designs/release-identity.md. Rehearse manual promotion of the
same bytes, mandatory smoke with recorded waiver, two competing claims,
late target authorization and idempotent retry. Reject identity, integrity
or provenance failures. Demonstrate withdrawal, restore, rollback and
permanent revocation against old manifests. Report retention trade-offs
only if recovery exposes a gap. Stop before committing resources.
```

## See and plan delivery

Use the [Delivery perspective](https://github.com/moonrockz/mission-control/blob/51ab24cbfbfe01038b8068b93117b09dad08b8ff/kb/mission-control/plans/delivery-perspective.md),
[lifecycle](../designs/lifecycle.md) and [execution design](../designs/execution.md).

### D1 · Explain readiness across a suite

```text
Delivery maintainer, moonrockz/mission-control at 51ab24cb. No dependency.
Use kb/mission-control/plans/delivery-perspective.md. Replay one product
handoff and a separate suite decision with Linux available, WebKit failed
and Mac queued. Show RACI, evidence freshness, authority, waivers, actual
availability and who controls each action. Verify a sole maintainer and
a fixed external pipeline can read the report without AI or side effects.
```

### D2 · Compare splitting and combining changes

```text
Planning maintainer, moonrockz/mission-control from 51ab24cb. Use D1's
report shape and C1's input evidence. Follow the Delivery perspective
plan. Compare combined, independent and stacked PRs offline. Demonstrate
a safe split, a broken intermediate state and a beneficial combination.
Distinguish generated size, review effort, required limits, advisory
thresholds, runner cost and confidence. Do not edit branches or start jobs.
```

### F1 · Explain scheduling without taking control

```text
Factory maintainer, moonrockz/mission-control-suite. Start now with
kb/designs/execution.md. Produce replay examples for local execution,
GitHub Actions and a fixed Jenkins pipeline. Distinguish an external
decision, a shutdown, failed assertion, never-started task and protected
exact revision. Verify retry limits, supersession, trust scope, budgets
and attribution. Explain how to qualify existing bytes before considering
a rebuild. No scheduler deployment or new service.
```

### F2 · Extract only proven behavior

```text
Suite architecture maintainer, moonrockz/mission-control-suite. Wait for
C1 and F1 examples and a second consumer. Use kb/designs/foundations.md.
Check the journey milestone guidance in Mission Control first. Specify an
embeddable Scala task and policy contract with a local self-build example
and an existing non-Scala task. Show onboarding from project defaults,
optional SDD and independent adapters. Report the extraction decision
and cost. Repository name and creation require owner confirmation.
```

## Follow a change across workspaces

Begin with [Jo's experience](../journeys/harbor-desk.md) and the
[observed folder behavior](../evidence/scala-folders-855be0e.md).
Keep H1 in [pilot planning](https://github.com/moonrockz/mission-control-scala/blob/649892dafba7e27efebfa6578f1337cfa937f7d8/docs/harbor-desk-design.md)
and L1 in [workspace observation](https://github.com/moonrockz/mission-control-scala/blob/649892dafba7e27efebfa6578f1337cfa937f7d8/docs/live-workspaces.md).
Agree before either changes the shared loader or command grammar.

### H1 · Compare three ways to introduce a bot

```text
Scala planning maintainer, moonrockz/mission-control-scala at 649892da.
Start now with docs/harbor-desk-design.md. Compare staff drafts, bot-first
and customer choice against one conversation. Prove a bot greeting does
not end the wait for a person. Keep missing transfer data unknown. Verify
offline CLI and JSON, explicit save and reopen, Cucumber cases, existing
Account behavior and Laika. Keep Jo's story separate from analysis.
```

### L1 · Observe local edits

```text
Scala workspace maintainer, moonrockz/mission-control-scala at 649892da.
Start now with docs/live-workspaces.md. Observe only named local folders.
Compare every settled update with a fresh CLI read. Exercise atomic save,
rename, delete, invalid input, bursts, overflow, reconnect and shutdown.
Report latency, duplicate work and stale views. Preserve one-shot use.
No cluster, event service or second writer required.
```

### L2 · Run the MoonBit and Scala paths together

```text
Client maintainer, moonrockz/mission-control from 51ab24cb. Wait for L1's
snapshot fixture and agree a versioned read contract with the Scala owner.
Use mission-control-scala docs/live-workspaces.md. Compare one read-only
view side by side. Preserve selection, expose errors, reject stale replies
and disable Scala cleanly. Verify fallback and one authoritative writer.
```

## Check foundations only where a consumer needs them

Use the [ownership map](../designs/foundations.md). Keep these assignments
independent of the first local experiments. Report gaps before proposing
a port, a dependency or infrastructure work.

### E1 · Verify Eventing parity

```text
Eventing maintainer, moonrockz/eventing-scala. Read PORTING.md and record
both primary and supplemental pins. Compare with the MoonBit revisions
for F1 replay, expected revision rejection, duplicate delivery and
cancellation. Return a reproducible gap report or evidence of parity.
Leave pins unchanged. No port until the missing behavior is demonstrated.
```

### A1 · Check actor semantics

```text
Moon-Lander maintainers, moonrockz/moon-lander and its Scala counterpart.
Use the suite foundations design after L1 identifies an ordering or
lifecycle need. Replay one workspace identity through activation, burst,
retirement and recovery. Compare typed and virtual actors in both hosts
with a simple serialized observer. Describe any missing guarantee and
its cost before choosing a runtime. No mandatory Pekko or clustering.
```

### G1 · Verify portable linked data

```text
RDF maintainer, moonrockz/rdf-scala. Start only for a demonstrated
consumer gap in H1 or L1. Reproduce one dictionary identity and query
on JVM, Scala.js and Native. Check Kyo data dependencies for accidental
JMH and keep JVM adapters isolated. Report the smallest missing operation
and platform-specific evidence before adding a parser or another library.
```
