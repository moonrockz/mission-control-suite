---
type: Test Plan
title: Challenge a build plan before trusting it
description: Check dependency paths, incomplete analysis, invalid reuse and externally controlled execution.
owner: Suite maintainers
status: draft
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#test-plan
environment: Disposable local projects with pinned sbt and MoonBit, staged toolchains and dependencies, network disabled and a separate writable results folder.
---

# Challenge a build plan before trusting it

**Planned checks.** Start with the [tool observations](../evidence/factory-tools.md).
Use a copy of auto-mate and the MoonBit probe. Record revisions, tools,
profiles, target, policy and prior results. Use the [map](factory-map.md)
to find the requirement behind each case. Keep normal checks running
while comparing predicted coverage. Use simulated authorities and
disposable destinations. Never publish artifacts or use live credentials.
Each numbered case names its expected outcome. Missing or unsupported
behavior remains unverified.

> A successful build from a cache can satisfy an output request.
> Check separately whether the selected tests ran.

## Cases

### What explains the original plan?

1. **Trace the download.** Give two consumers the same bundle. Verify one producer and two data paths. Change an ordering constraint and check that it adds no consumed bytes. Introduce a cycle and then a missing output. Expect a path to each error and no execution.
2. **Miss a test.** Supply only the first MoonBit query, then add the helper query and a conflicting provider. Expect an explicit gap, both test paths once provided and separate reasons. Compare against both failing tests after the edit. Repeat with an unavailable provider. Never infer a pass.
3. **Challenge a hit.** Repeat unchanged work, touch a file, add a matched source and change the embedded version. Check the declared equivalence rules at each step. Swap Wasm backends, tamper with an output and change producer trust separately. Reject invalid reuse. Move main during planning and demand a fresh assessment.

### Can another reader reconstruct the work?

4. **Replay the history.** Supply an external selection, a cancelled attempt and a successful retry with a cached output. Hide cache details on a second replay. Verify the actor, authority and uncertainty survive. Confirm that no fresh test pass is inferred from the build.
5. **Work offline.** Read equivalent task descriptions from two authoring formats. Check equal plans and no build invocation, network access or source edits. Include a secret sentinel and an unknown capability. Check persisted data for leaks and the plan for an explicit gap.
6. **Expand safely.** Compare Scala-style and declarative descriptions with reversed independent nodes. Discover a module twice with identical inputs, then change its manifest. Keep one shared producer. Inject a cycle, an invalid output and an unknown required feature separately. Expect an explanation and no admission of invalid work.

### What can I see before setup?

Extend case 5 with a folder containing only `moon.work`, an `apps/web`
module and a mise configuration. Declare `web:bundle` with a dependency
on `web:assets`. Give the task a command that would write a sentinel file.

- **First inspection.** Show the member and prerequisite with their sources.
  Leave the sentinel absent. Create no configuration.
- **Remove the dependency.** The next preview drops that declared edge.
  It cannot conclude the script has no inputs.
- **Add a dynamic sbt build.** Withhold permission to load it. Keep the
  known declarations visible and explain the unresolved sbt tasks.

### Who still needs the compiler?

Extend case 4 with three concurrent requests in one process. Pause a
simulated compiler after it starts. Attach test, package and verification
requests to the same attempt. Expect one invocation and one cost record.

| Change | Expected outcome |
| --- | --- |
| Cancel tests and packaging, then let compilation succeed | No stop signal. Verification receives the classes. Both cancellations remain in the history. |
| Require a different producer for verification | Verification cannot join that attempt, even with an identical input fingerprint. |
| Join a new consumer before the last cancellation takes effect | Keep the compiler running for the new consumer. |
| With stopping authorized, commit to stopping before a new request arrives | Keep the newcomer off the stopping attempt. If compilation wins the race, record its success alongside the cancellations. |

### What if discovery is incomplete?

Extend cases 1 and 6 with a server and an independent desktop build.
Request only `server:compile`. Count discovery calls and compare the
proposed work before and after resolving the server dependencies.

| Condition | Expected outcome |
| --- | --- |
| Only an ordering constraint puts desktop before server | No desktop scan or build. When both are selected, preserve their order. |
| A required server manifest is unreadable | Show a partial plan with the blocked path. Withhold the server reuse decision. |
| An authorized rescan returns the same module list and effective inputs | Keep the server eligible for reuse. Record the new scan separately. |
| Only a compiler flag read from the manifest changes | Reassess compilation even though discovery selects the same modules. |
| A prerequisite must succeed on this request | A historic pass alone cannot satisfy it. |

### Can the web build start?

In case 6, request a package with a web bundle and a server. Simulate
an available runner and valid grants. Pause server discovery at a known
point and inspect dispatch events before releasing it.

| Condition | Expected outcome |
| --- | --- |
| Local default, scan limited to server dependencies | Dispatch the web build while the scan is paused. Keep packaging pending. |
| Scan could add a web prerequisite | Hold the web build. If a generator is discovered, require its output first. |
| Complete planning required, scan limited to server dependencies | Allow authorized discovery. Hold both builds until the full plan validates. |
| Complete planning requires an unavailable build result | Identify the blocking dependency. Start neither build. |

Repeat with a busy runner. Change the plan to require a generated input
before releasing the runner. Verify that the old dispatch decision cannot
start the web build.

### What can we reuse or authorize?

For cases 7–9, record these findings separately to explain a refusal.

| Question | Record |
| --- | --- |
| Did the selectors agree? | Resolved task identities and variants |
| Did the inputs change? | Changed fingerprints and the affected outputs |
| Who can sign? | Authorized principal, digest and expiry |

7. **Compare selectors.** Resolve `server:compile@backend=wasm,profile=release` and `server:compile{profile=release,backend=wasm}` against one graph. Compare identities. Rename the module through an alias, collide two aliases and request an unsupported tuple. Expect continuity only for the unambiguous move.
8. **Move the baseline.** Edit a README outside the file set. Keep eligible outputs. Change a smoke policy and require a new assessment on the same bytes. Mutate an input during execution and withhold unsupported evidence. Evict the only binary copy and inspect the historical test report.
9. **Sign one digest.** Use a simulated signer. Permit a child to sign one digest. Try a second digest, an expired grant, a parent using the child grant and insufficient isolation. Refuse each. Withhold the use log and verify that the UI reports unknown use, never confirmed absence.

### Can we update a local copy safely?

> Use a disposable copy for each case. Save the destination digest and
> owner before the first write so a silent overwrite is visible.

10. **Resolve a directory.** Request one output from a local provider and a simulated remote worker. Compare manifests before and after materialization. Replace a file, add a matched path and simulate a failed producer. Reject stale or partial outputs. Check that an untrusted cache writer cannot seed the trusted result.
11. **Refresh an ejected copy.** Eject a binary and workflow. Replace the binary without compiling. Merge non-overlapping workflow edits, then create a conflict and repeat without a base. Preserve local content in both uncertain cases. Verify ownership after each attempt and after explicit adoption.
12. **Race two builds.** Start A, then B and complete B first. Finish A late, fail C and edit the destination before D commits. Expect only B to install, then preserve the user edit. Replay identical events and an incomplete scan. Expect no duplicate write or new build loop.

### Can we install and invoke the right tools?

13. **Install twice.** Use one fixture manifest with a managed binding and a user-owned binding. Offer a new release and check both baselines. Try an incompatible reader, a corrupt export and an unauthorized invocation. Report each problem without updating either destination.
14. **Find the actual tool.** Use a launcher whose installation version differs from the selected build version. Remove the compiler core library. Require different versions in two projects. Expect effective versions, one incomplete toolchain, isolated resolutions or an explicit conflict and zero offline download attempts.
15. **Import a tool description.** Parse a supported command and verify its mutually exclusive flags. Introduce an unknown nested completion node. Expect a precise compatibility finding. Regenerate after adding a maintained output mapping. Inspect the argument vector in a standalone application without starting the tool.

### Can a team upgrade the board alone?

Extend case 13 with the [Harbor Desk board](../designs/factory-packages.md#can-a-team-adopt-just-the-board).
Record the exact versions used before each trial.

- **Select the board.** Resolve its required work item type. Leave the
  optional score absent and keep the current workflow and approvals.
- **Reuse a [mapping](../designs/plan-board.md#can-maya-keep-calling-it-a-bug).**
  Show one Bug on two Defect boards with the same mapping revision.
  Keep documentation defects out of the Bug filter. Change a required
  field in the target dictionary and flag the mismatch on both boards
  without changing the source item.
- **[Supply a missing report ID](../designs/plan-board.md#what-if-the-other-team-needs-one-more-detail).**
  Preview two Bugs. Reject an unknown ID and accept a valid ID for one
  Bug only. Keep both visible. Verify that preview writes to neither
  tracker and that a missing write permission still blocks creation.
  Drop the ID on the return trip and reject the claim of equivalence.
- **Update the layout.** Accept a compatible board revision. Verify that
  the other resource versions and active reviews stay unchanged.
- **Try an incompatible type.** Show the dependency that prevents the
  update. Preserve the previous working set.
- **Attempt an unauthorized refinement.** Remove a mandatory review from
  an embedded workflow. Expect a refusal that identifies the inherited rule.

### Can two browser suites share a live server?

16. **Vary one policy at a time.** Start with an unknown command. Expect all four optional behaviors disabled. Allow two requests to share one live observation and require a fresh attempt for a later request. Permit safe retry, then forbid it through inherited policy. Verify each decision source and confirm interruption stays disabled.
17. **Control a simulated server.** Request an endpoint for two browser suites. Try each condition below.

| Condition | Expected outcome |
| --- | --- |
| Provider offers a file | Reject the incompatible type before starting either suite. |
| Server launches, then signals readiness on a dynamic port | Both suites wait for readiness and receive the selected endpoint. |
| One suite cancels, then the server exits early | The other suite keeps the server until exit. Unfinished checks remain unverified. |
| Both suites finish normally | Shut down only a server owned by the run. |

### Did the result cover the latest edit?

18. **Edit during a check.** In a disposable checkout, preview the path from a button label to a browser check. Verify zero writes and zero launches. Simulate a check of label A, save label B and let the check of A pass.

| Next action | Expected outcome |
| --- | --- |
| Request the check again | A retains its pass. B needs verification. |
| Remove the link from CLI to bundle | Coverage is unknown even if the server is ready. |
| Supply a verified chain for B and a passing check | Both readers show coverage for B. |
| Cancel one of two consumers, then end the session | The other consumer keeps its service until close. An external server survives. |

### Can a task change runners?

19. **Move one asset check.** Use the [proposed migration](../designs/factory.md#move-one-task-at-a-time).
    Run each implementation in an isolated copy with the same tools.

| Trial | Expected outcome |
| --- | --- |
| Current generated source, then a stale SVG embedding | Both pass the first check and fail the second. Neither repairs the stale file. |
| Preview via Mission Control and standalone auto-mate | Same implementation and arguments. An ordering constraint alone selects no extra task. |
| Forward the old command, then force the check to fail | One invocation, same failure status and no implicit fallback. |
| Route the task back to its forwarder | Detect the cycle and stop before repeating the task. |
| Restore the original route | The old check works independently. An unrelated task keeps its original runner. |

## Follow-up

Use [the comparison measures](../proposals/reuse.md) before changing any
gate. Record results against the exact inputs in a separate evidence page.
Try Blood separately once a version and fixture have been agreed.
