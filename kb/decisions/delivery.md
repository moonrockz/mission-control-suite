---
type: Decision
title: Delivery direction
description: Keep delivery decisions separate from the evidence that supports them.
owner: Suite maintainers
---

# Delivery direction

**Agreed policy for the target design.** See the [workflow inspection](../evidence/workflows-473db45b.md) for what the inspected revision actually defines.

Follow [one candidate through recovery](../designs/release-identity.md) or [inspect scheduling and authority](../designs/execution.md) for worked examples and open decisions.

## Push, review and land

- Work from trunk. A development branch is optional. Dev can serve branch builds. Run checks, tests and Chromium on PRs. Offer smoke tests on request. Run the other browser engines independently on main so a WebKit issue can be assessed separately.
- Reuse successful tasks when the complete input set and trust policy match. Include tools, options, generated inputs, versions, dependencies and environment. Distinguish backend compatibility checks, test stubs and optimized distributables.
- At landing, evaluate the actual integrated revision. Check affected interactions. Run the relevant full suite when the scope cannot be bounded. Missing PR evidence on a direct push requires verification. Recheck the target before attributing evidence to a newer revision.
- Scope trust to the producer, task and destination. A local result might qualify for Dev alone. Do not grant release privileges to fork code. Gather missing evidence against the same bytes when possible. Require a fresh build only when the inputs or producer requirements demand it.

## Build, verify and promote

Produce optimized Insiders builds from main only when a deliverable changes. Calculate versions in the factory with target-specific configuration. Apply versions and regenerate outputs in an isolated checkout. Tag the release commit without merging generated changes back into trunk.

Publish targets independently. Show untested, failed, waived and pending coverage. Promote eligible optimized bytes to Stable only on an explicit request. A different build has its own qualification history. Stable requires smoke checks by default. Record the reason, authority and scope of each waiver.

**Artifact identity, integrity and provenance cannot be waived.** Verify signatures and provenance against the artifact and trusted producer. A checksum alone does not establish the producer. Track the complete Stable target set even when publication finishes incrementally. Preserve successful targets on retries and keep earlier verified releases identifiable for rollback.

## Next release

Exclude [dev-2](https://github.com/moonrockz/mission-control/releases/tag/dev-2) from promotion. Include later work from main. Select the exact candidate separately. This decision authorizes no release.

## Open questions

Measure platform costs and the live prerelease path. Decide retention requirements, costs and acceptable compromises before commissioning storage work. The [reuse proposal](../proposals/reuse.md) is a separate experiment.
