---
type: Implementation evidence
title: Mission Control workflow definitions at 473db45b
description: Source inspection of browser checks, smoke tests and experimental publication.
owner: Suite maintainers
revision: 473db45b6074f70e1414d948b253602f3dc74bd4
method: Source inspection
evidence_ref: https://github.com/moonrockz/mission-control/tree/473db45b6074f70e1414d948b253602f3dc74bd4/.github/workflows
limits: No workflow execution, release qualification or live download was observed in this check.
---

# Mission Control workflow definitions at 473db45b

**Source inspection only.** The following statements apply to the linked Git revision.

| Question | Finding |
| --- | --- |
| Can the browser engines report through independent jobs? | [CI](https://github.com/moonrockz/mission-control/blob/473db45b6074f70e1414d948b253602f3dc74bd4/.github/workflows/ci.yml#L237-L244) defines one selected browser job covering Chromium, WebKit and Firefox. |
| Is Linux smoke manual only? | [Linux smoke](https://github.com/moonrockz/mission-control/blob/473db45b6074f70e1414d948b253602f3dc74bd4/.github/workflows/ci.yml#L296-L302) runs when Linux scope selects it. |
| How is an Insiders revision selected? | The [plan job](https://github.com/moonrockz/mission-control/blob/473db45b6074f70e1414d948b253602f3dc74bd4/.github/workflows/fast-track.yml#L54-L63) checks administrator permission, requires main for Insiders and resolves the branch to a commit. |
| What does the publication code check? | The [target workflow](https://github.com/moonrockz/mission-control/blob/473db45b6074f70e1414d948b253602f3dc74bd4/.github/workflows/fast-track-target.yml#L128-L150) compares per-target SHA-256 lists and checks the desktop manifest against the files. |
| What does the page promise? | The [page template](https://github.com/moonrockz/mission-control/blob/473db45b6074f70e1414d948b253602f3dc74bd4/.github/workflows/fast-track.yml#L115-L123) calls the build experimental, lists gaps and says it cannot become Stable. |

This inspection cannot establish whether a runner finished, a user received a working download or a publisher signed the bytes. See the [delivery decision](../decisions/delivery.md) for intended changes.
