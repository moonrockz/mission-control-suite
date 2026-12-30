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
Use a copy of mc-factory and the MoonBit probe. Record revisions, tools,
profiles, target, policy and prior results. Use the [map](factory-map.md)
to find the requirement behind each case. Keep normal checks running
while comparing predicted coverage.

## Cases

1. **Trace the download.** Give two consumers the same bundle. Verify one producer and two data paths. Change an ordering constraint and check that it adds no consumed bytes. Introduce a cycle and then a missing output. Expect a path to each error and no execution.
2. **Miss a test.** Supply only the first MoonBit query, then add the helper query and a conflicting provider. Expect an explicit gap, both test paths once provided and separate reasons. Compare against both failing tests after the edit. Repeat with an unavailable provider. Never infer a pass.
3. **Challenge a hit.** Repeat unchanged work, touch a file, add a matched source and change the embedded version. Check the declared equivalence rules at each step. Swap Wasm backends, tamper with an output and change producer trust separately. Reject invalid reuse. Move main during planning and demand a fresh assessment.
4. **Replay the history.** Supply an external selection, a cancelled attempt and a successful retry with a cached output. Hide cache details on a second replay. Verify the actor, authority and uncertainty survive. Confirm that no fresh test pass is inferred from the build.
5. **Work offline.** Read equivalent task descriptions from two authoring formats. Check equal plans and no build invocation, network access or source edits. Include a secret sentinel and an unknown capability. Check persisted data for leaks and the plan for an explicit gap.

## Follow-up

Use [the comparison measures](../proposals/reuse.md) before changing any
gate. Record results against the exact inputs in a separate evidence page.
Try Blood separately once a version and fixture have been agreed.
