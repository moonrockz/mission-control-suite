---
type: Design
title: Explain who scheduled work and why
description: Connect task inputs, authority, capacity, attempts and costs to the delivery decision.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Explain who scheduled work and why

**Agreed direction.** Start with a read-only explanation for one developer.
This complements the [factory design](factory.md) and the
[task reuse experiment](../proposals/reuse.md). No scheduler changes are active
by virtue of this design.

## First useful result

Open an existing repository. Discover tasks from the build system and
existing CI. Show proposed inputs, dependency edges and uncertain areas.
Ask only when a missing fact changes the decision. An issue, `SPECS.md`,
OpenSpec, another framework or no formal specification can supply intent.

Measure elapsed time to the first useful answer, required fields,
mandatory tools and questions. A new user should need no service, paid
runner, AI account or organization hierarchy. Use the same deterministic
plan when AI suggestions are disabled.

## A task moves between systems

A developer checks a change locally. GitHub verifies the PR. A fixed
Jenkins pipeline runs internal tests, a restricted worker signs the final
package and an external repository hosts it. Mission Control shows one
history even where the factory can only provide a build task and receive
an attestation.

| Question | What to preserve |
| --- | --- |
| Who selected the work? | Request, exact revision, reason, dependencies, policy version and decision authority |
| Who could act? | Provider capabilities for planning, reporting, execution, cancellation, signing and publication |
| Who did the work? | Actual producer, environment, task inputs, outputs, attempt and externally assigned decisions |
| Why trust it here? | Destination, scope, matched evidence, missing evidence, applicable exceptions and expiry |

Apply mandatory inherited constraints before delegated project choices.
Keep source control, execution, attestation and artifact storage replaceable
independently. Record an external approval as external. Unknown authority
does not grant permission. Accept local evidence only for permitted tasks
and channels. Never let an untrusted fork write trusted records.

Requalify existing bytes first. Run missing smoke, collect approval or add
a supported detached signature. If a producer or input constraint genuinely
requires another build, explain the reason and request a separate operation.
Promotion must never initiate a silent rebuild.

## A runner is unavailable

Show waiting dependencies, required platform, queue owner, priority source,
cost estimate and actual consumption. Share matching work across requests.
An incoming revision may supersede obsolete automatic requests. Keep
unchanged tasks running for their remaining consumers. Protect explicitly
requested revisions and release work. Recheck authority before cancelling.
Show what replaced a request and retain attempts already made.

**Recovery policy for the first OSS profile.** Permit up to two automatic
retries after a confirmed infrastructure failure. Retry only interrupted
work and check that replay is safe. Verify external state before retrying
a side effect. A test assertion, unknown termination or timeout needs its
own diagnosis. Diagnostic retries require separate policy. Keep the first
failure even if the next attempt passes.

Measure queue wait, startup, inactivity and total execution independently.
Keep performance expectations separate from termination limits. Compare
like targets, runner classes, toolchains and workloads before advising a
timeout adjustment. Allow automation only within configured bounds.

## Keep limits proportional

Track money, runner minutes, concurrency, CPU, memory and time spent waiting.
Allow limits at organization, suite, product, repository, workflow, task or
experiment scope. Begin with observation and warnings. A policy can require
approval or enforce a cap. Spending on speculative combinations requires a
request or an explicit allowance. Escalate unplanned cost and substantial
infrastructure work to the owner.

**First check.** Replay a shutdown, a failed assertion, a never-started Mac
job, an external approval and an explicitly requested older build. A reader
must be able to explain which task can be retried, why another stays queued,
what the system can control and which decision belongs to someone else.
