---
type: Implementation evidence
title: Decision confidence checks at 3eb8ef1
description: Verify that explaining uncertainty earns equal credit at every confidence level.
owner: Suite maintainers
revision: 3eb8ef1b588e8c537bc13c7c29f263f150a3ae22
method: Mission Control 0.19.0 read_scorecard in an isolated macOS workspace
evidence_ref: rules/fixtures/decisions/index.md
limits: These checks measure structural coverage. They cannot establish confidence, test an assumption or monitor a trigger.
---

# Decision confidence checks at 3eb8ef1

Export the [suite revision](https://github.com/moonrockz/mission-control-suite/tree/3eb8ef1b588e8c537bc13c7c29f263f150a3ae22)
to a temporary workspace. Register it in an isolated Mission Control instance.
For [test case 6](../examples/test-plan.md), change only the confidence
label in the [RDF decision](../decisions/0002-treat-rdf-as-a-shared-moonrockz-foundation.md) and read its scorecard.
Then substitute each decision fixture, preserving the indexed title and
description. Restore the original when finished.

| Input | Score | Findings |
| --- | ---: | --- |
| Low, Medium or High with the same explanation | 100 | None |
| Bare rating or contradictory ratings | 95 | `adr-confidence` |
| Placeholder assumption | 95 | `adr-assumptions` |
| Missing condition or missing action | 95 | `adr-reconsideration` |
| All three absent or only present in a code example | 85 | All three warnings |
| Original decision restored | 100 | None |

The three suite ADRs scored 100. The one-option case still scored 75
and the missing rationale case scored 80. A reviewer still needs to judge
the evidence behind each rating and whether the trigger is actionable.
