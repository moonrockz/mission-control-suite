---
type: Implementation evidence
title: Check a shared decision with Mission Control
description: Three edits to the same ADR exposed independent checks for ownership, reasoning and filename layout.
owner: Suite maintainers
revision: b973fcc03713d07e92c95ab95256f012aec0c363
method: Run strict knowledge validation and read_scorecard in a temporary registered macOS workspace with the suite rules and weights.
evidence_ref: kb/decisions/0005-share-policy-contracts-in-the-suite.md
limits: The revision identifies the base checkout. The ADR was a local addition. This exercise covers the MoonBit host only.
---

# Check a shared decision with Mission Control

On 19 December 2026 the missing owner left [ADR 0005](../decisions/0005-share-policy-contracts-in-the-suite.md)
with an A. Strict validation still failed. A reviewer who saw only the
grade would miss the error.

## Change one thing at a time

| Edit to the original | Finding | Score | Strict validation |
| --- | --- | --- | --- |
| None | None | 100 A | Passed |
| Remove the owner field | `adr-owner` error | 90 A | Failed |
| Restore the field | None | 100 A | Passed |
| Remove the reason from the chosen option sentence | `adr-rationale` error | 80 B | Failed |
| Rename the original to `unprefixed.md` and update its incoming links | `adr-filename` warning | 95 A | Failed |

The readable rule names came from `kb validate kb --strict`. The
`read_scorecard` tool reported the grade, rule and points for the current
document path. The effective `suite-design` workflow showed an 85-point
floor. No approval or workflow transition was attempted.

## Reproduce the inputs

Use the suite configuration and rules from the base revision with the
original ADR. The rubric digest was `fnv1a64:2602f98f855071f9`.
The following SHA-256 values identify the local inputs.

```text
4d33f527866137274805b6d7baccd67482b738fb674e1a9edd91aca5fda14775  ADR 0005
3c026899cfb9a4d0537c9e4038d031db32ba1c71fd67a4ac868c94853b2a5811  Mission Control 0.19.0
1aff14c668d043a5296e48e82d085ccc8ceaa3cf66ba8de320bdb90744ebd4eb  Mission Control Tools 0.7.0
```

## What the factory checked

- **Installation.** A temporary custom profile with the Codex agent passed `factory check --bundle`. The trial left the suite checkout unchanged.
- **Vocabulary.** A separate consumer installed `moonrockz/mission-control-artifacts@0.2.0` from the local selection, passed `standards check` and resolved Architecture Decision Record after reinstalling from its lock.
- **Readability.** The [documentation pack](https://github.com/moonrockz/mission-control/blob/3ceeb765a976246a20126602b425445badae7319/rules/user-docs.yaml) flagged the original 3,583-word proposal. Splitting out a [test plan](../requirements/rule-pack-tests.md) brought it below the limit. All four pack fixtures passed.

The optional readability pack passed on the 11 changed knowledge pages.
A trial across all 70 pages reported 41 warnings elsewhere. The standard
suite configuration passed strict validation. The broader trial left the
project configuration unchanged.

The vocabulary installation did not distribute the rules. The [reader comparison](../designs/policy-contracts.md)
and proposed file-based packs still need implementation evidence.
