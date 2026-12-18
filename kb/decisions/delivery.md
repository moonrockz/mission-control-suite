---
type: Decision
title: Delivery direction
description: Keep delivery decisions separate from the evidence that supports them.
owner: Suite maintainers
---

# Delivery direction

## Agreed direction

These are design decisions for the [download journey](../milestones/download.md). Implementation and live qualification remain separate work.

- Work from trunk. A development branch is optional. Run checks, tests and Chromium on PRs. Make PR smoke tests manual.
- On main, reuse trusted results for matching inputs. Check affected interactions against the landed revision. Track other browser engines independently.
- Produce optimized Insiders artifacts only for changed deliverables. Calculate the version in the factory and prepare generated files in an isolated checkout. Tag the release commit without merging generated changes back into trunk.
- Publish targets independently. Promote the verified optimized bytes to Stable by explicit request. Require smoke checks by default. Record any waiver and its authority. Artifact identity, integrity and provenance cannot be waived.
- Track the complete Stable target set even when publication finishes incrementally. Show pending targets and coverage gaps. Separate the confidence assessment from the decision to proceed.

## Open

Decide retention periods and cost limits before committing infrastructure. Verify actual platform costs and the live prerelease path before drawing conclusions about capacity.
