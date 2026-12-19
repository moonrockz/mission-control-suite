---
type: Implementation evidence
title: Check an accepted decision with the MoonBit CLI
description: The missing-owner finding cleared after repair while a separate status warning remained.
owner: Suite maintainers
revision: 51ab24cbfbfe01038b8068b93117b09dad08b8ff
method: Run a standalone Rego policy from the pinned fixture with the local native Mission Control 0.19.0 CLI on macOS.
evidence_ref: https://github.com/moonrockz/mission-control/blob/51ab24cbfbfe01038b8068b93117b09dad08b8ff/pkgs/knowledge/packs/rego_policy_test.mbt
limits: The revision pins the policy example. The binary was identified by digest. No extracted engine or Scala comparison ran.
---

# Check an accepted decision with the MoonBit CLI

On 19 December 2026 the local CLI read the first standalone policy in
[the decision-owner test](https://github.com/moonrockz/mission-control/blob/51ab24cbfbfe01038b8068b93117b09dad08b8ff/pkgs/knowledge/packs/rego_policy_test.mbt#L4-L31).
The native executable had SHA-256
`3c026899cfb9a4d0537c9e4038d031db32ba1c71fd67a4ac868c94853b2a5811`.

In a temporary OKF 0.3 bundle with an index linking to `kb/choice.md`,
the document had `type: Decision` and `status: accepted`. The CLI accepted
the policy with `kb rules check`. Both runs used
`mission-control kb validate kb --use decisions.rego` without strict mode.

| Document | Rego finding | CLI exit |
| --- | --- | --- |
| Owner absent | `decision-needs-owner` on `kb/choice.md` with message “accepted decision has no owner” | 1 |
| Added `owner: Editorial team` | No finding from that rule | 0 |

Both runs also reported `status-unknown` because the example uses
`accepted` outside the standard document status vocabulary. The repaired
document produced an informational `frontmatter-unknown-key` for `owner`.
Keep those host diagnostics separate from the query's result when
[comparing engines](../decisions/0004-extract-rego-and-port-it-to-scala.md).
