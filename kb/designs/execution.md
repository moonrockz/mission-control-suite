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

## What stays live between edits?

**Agreed direction.** Start with one developer working on a local machine.
An [automation session](https://moonrockz.github.io/mission-control#automation-session)
can coordinate several [requests](https://moonrockz.github.io/mission-control#task-request).
A one-shot command can own a short session. A foreground process can keep
one open across edits. Neither requires a background daemon.

A session can track file observations, in-memory results, live services,
resource allocations and progress. Each request still has its own inputs,
permissions and cancellation. A session ID helps trace events. It cannot
establish that inputs match or authorize reuse. Ending a session releases
its own resources. Existing artifacts and evidence keep their identities.

### Did the browser check exercise my edit?

**Proposed first local milestone.** A Mission Control contributor changes
a button label while a browser check is running. They want to know which
version the browser saw and what to do next.

In the MoonBit implementation at `a015fac2`, the
[web bundle task](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.config/mise/config.toml)
embeds the UI in the server package. The
[browser harness](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/scripts/browser.mbtx#L315-L325)
builds the native CLI. A running server alone cannot tell us which UI it serves.

1. **Preview.** Trace the edit through the bundle, CLI and browser check.
   Mark missing observations as unknown. Leave files and processes untouched.
2. **Observe.** Follow an explicitly requested local check. Tie each result
   to the inputs it actually exercised. A pass for the previous button
   label stays in history while the new label awaits verification.
3. **Explain.** Show the same reason in the terminal and Mission Control.
   Suggest the smallest next step supported by the evidence. Leave
   isolated browser fixtures under the existing harness's control.

Measure time from save to an accurate explanation and time to a verified
result. Compare repeated work with the existing local commands. Exercise
[case 18](../requirements/factory-tests.md#did-the-result-cover-the-latest-edit)
before enabling automatic execution. Cross-process attachment and persistent
workspace services remain open questions.

## Can the web build start while the server scan runs?

**Agreed default for local runs.** Use
[demand-driven scheduling](https://moonrockz.github.io/mission-control#demand-driven-scheduling)
to decide which work belongs to a request. Use
[progressive scheduling](https://moonrockz.github.io/mission-control#progressive-scheduling)
to decide when it can start. A [preview](task-model.md#how-much-work-does-a-preview-require)
still grants no authority to execute.

Suppose a developer requests a package containing a web bundle and a
server. The web build may start while the server scan runs if the scan
cannot change the web build's inputs or prerequisites. If the scan could
discover a shared code generator, hold the web build and explain why.
An unrelated desktop target stays idle in both cases.

Before starting a task, check the current plan, identified inputs,
satisfied prerequisites, permissions and available resources together.
If the plan changes while a task waits for a runner, recheck the affected
decisions before dispatch. Preserve the reason for each wait.

A project or enterprise can require
[complete planning](https://moonrockz.github.io/mission-control#complete-planning).
Then both builds wait for the whole request to be resolved and validated.
Authorized discovery can still run. If completing the plan requires a
build result that is unavailable, report the blocked dependency instead
of silently switching strategies.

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

## Why is compilation still running after I cancelled?

**Agreed direction.** Start with [shared execution](https://moonrockz.github.io/mission-control#shared-execution)
inside one factory process. Sharing across processes or machines remains
optional. A local build needs no daemon.

Suppose test, package and verification requests all need the same classes.
The factory can run the compiler once if the inputs, toolchain and target
match and each request permits that producer, environment and shared result.
Keep the [request and attempt identities](task-model.md#follow-the-identities)
separate. Count the compiler's resource use once.

| Event | What the developer sees |
| --- | --- |
| Cancel tests | Tests cancelled. Compilation continues for packaging and verification. |
| Cancel packaging | Packaging cancelled. Verification still needs the classes. |
| Compiler succeeds | Verification can use the classes. The cancelled requests stay cancelled. |

If verification also cancels before compilation finishes, the attempt
becomes eligible to stop. Check remaining consumers, authority and replay
safety before sending a stop request. Record the actual outcome even if
the compiler finishes before the stop takes effect.

**Proposed race handling.** Coordinate joining an attempt and deciding to
stop it as one atomic choice. A new consumer that joins first keeps the
attempt alive. Once stopping is committed, keep new requests separate
and reassess any completed output before reuse.

## Can two requests share a test that must run fresh?

**Agreed direction.** An [execution policy](https://moonrockz.github.io/mission-control#execution-policy)
answers four questions independently. Two requests may accept the same
live observation of a changing service. A later request may still need
a fresh test.

| Decision | What the factory needs to establish |
| --- | --- |
| Share | Can one attempt satisfy both requests, including their timing and isolation requirements? |
| Cache | Can a later request rely on a stored result for these inputs? |
| Retry | Is this failure eligible, and is repeating the operation safe? |
| Interrupt | Can this attempt stop safely, and who has authority to stop it? |

Trusted tool integrations can supply defaults per operation. Apply
inherited limits before project, module or task preferences. Show the
source of each effective choice. For an unfamiliar command, assume no
sharing, result reuse, automatic retry or automatic interruption until
the relevant behavior is established. Mandatory host limits still apply.

## When can browser tests use a development server?

**Agreed direction.** Model a server or file watcher as a
[long-running task](https://moonrockz.github.io/mission-control#long-running-task).
It can become ready while its process is still running. A recorded start
or a previous successful run cannot establish present availability.

Declare a typed [service dependency](https://moonrockz.github.io/mission-control#service-dependency)
when a task needs a live provider. For example, a browser suite can
request a server endpoint before the server has picked a port. Bind the
endpoint after readiness and keep the service available while the suite
uses it. An externally supplied server can fulfill the same contract.

**Proposed first example.** Two browser suites need the same local server.
Wait for a readiness check before handing either suite its address. If
one suite cancels, keep serving the other. If the server exits early,
report which checks lost their prerequisite. Preserve completed results
and leave unfinished checks unverified.

When the last suite finishes, a server started for that run can shut
down gracefully. A server the developer supplied stays under their
control. Record who owns shutdown and whether it actually happened.

**Open integration question.** Explore adapting Moon-Lander Scala's
[hosting lifecycle](https://github.com/moonrockz/moon-lander-scala/blob/b4089739c574408be6dc58ab43c511ee15dba989/modules/hosting/src/main/scala/moonrockz/lander/hosting/ServicePlan.scala)
for startup, supervision and cleanup. Its `Service[S]` uses `S` for host
state. The factory needs a reference to the value a consumer receives,
such as an endpoint. Keep that contract independent of the hosting API.
The factory owns scheduling, sharing and policy decisions.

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
