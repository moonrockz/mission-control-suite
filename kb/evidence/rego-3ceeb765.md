---
type: Implementation evidence
title: Pack-local Rego helpers at 3ceeb765
description: Four local documentation fixtures passed with inline helpers shared by checks in one rule pack.
owner: Suite maintainers
revision: 3ceeb765a976246a20126602b425445badae7319
method: Inspect the pack and run the native Mission Control CLI against its declared cases.
evidence_ref: https://github.com/moonrockz/mission-control/commit/3ceeb765a976246a20126602b425445badae7319
limits: One local YAML pack. No file-backed imports, cross-pack distribution or hosted rollout demonstrated.
---

# Pack-local Rego helpers at 3ceeb765

The [documentation pack](https://github.com/moonrockz/mission-control/blob/3ceeb765a976246a20126602b425445badae7319/rules/user-docs.yaml)
declares inline libraries. A check imports helpers by package. The
[loader](https://github.com/moonrockz/mission-control/blob/3ceeb765a976246a20126602b425445badae7319/pkgs/knowledge/packs/rego_libraries.mbt)
links them within that pack.

From the Mission Control checkout, run the matching CLI.

```sh
mission-control kb rules check rules/user-docs.yaml
mission-control kb rules test rules/user-docs.yaml
```

The native CLI reported one pack checked, zero problems and four passing
cases (`clean`, `wall-of-text`, `defects` and `doc-types`). The repeat at
`51ab24cb` included only knowledge record changes since `3ceeb765`.

[Loading separate files](https://github.com/moonrockz/mission-control/blob/51ab24cbfbfe01038b8068b93117b09dad08b8ff/kb/mission-control/plans/rule-pack-sources.md)
is a proposal. These results give a baseline for comparing that design.
