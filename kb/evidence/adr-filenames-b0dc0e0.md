---
type: Implementation evidence
title: ADR filename checks at b0dc0e0
description: Measure the penalty for malformed filenames and duplicate ADR numbers.
owner: Suite maintainers
revision: b0dc0e04d35dde00e74ea272770619f9612209db
method: Mission Control 0.19.0 read_scorecard in an isolated macOS workspace
evidence_ref: rules/fixtures/adr-filenames/index.md
limits: The rule checks naming and uniqueness within one knowledge bundle. It cannot verify creation order or reserve a number across branches.
---

# ADR filename checks at b0dc0e0

For [test case 7](../examples/test-plan.md), I exported the
[suite revision](https://github.com/moonrockz/mission-control-suite/tree/b0dc0e04d35dde00e74ea272770619f9612209db)
with `git archive` and registered the copy in a separate Mission Control
instance. Strict validation passed for all 45 documents. All seven rule
fixtures passed, including a duplicate number in another folder.

I copied the [catalog decision](../decisions/0001-share-artifact-kinds-by-identifier.md)
with distinct indexed titles and read the document scorecards. Each score
of 95 had exactly one warning, `adr-filename`.

| Case | Score |
| --- | ---: |
| Each original ADR | 100 |
| Original ADR with a separate policy named `0001-policy.md` | 100 |
| New ADR named `0004-new-decision.md` | 100 |
| `plain.md`, `001-short.md` or `0000-zero.md` | 95 each |
| `0004-bad--slug.md` or `0005-Bad_Name.md` | 95 each |
| Three ADRs numbered `0001` | 95 each |
| Original after removing the two duplicate ADRs and keeping the policy | 100 |
