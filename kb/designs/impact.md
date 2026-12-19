---
type: Design
title: Compare predicted and observed impact
description: Trace a change across products before and after it happens, even without the software factory.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Compare predicted and observed impact

**Agreed design.** Offer [impact analysis](https://moonrockz.github.io/mission-control#impact-analysis) as a first-class capability in Mission Control and across the suite. A product owner can start with a dictionary and linked requirements. The software factory can supply additional evidence about tasks, generated artifacts and runner costs. Its installation is optional.

## Before a change

Use [planning scenarios](scenarios.md) to compare alternatives against the same baseline. Each scenario describes a possible change and the assumptions to use in the assessment.

Compare a proposed change with a named baseline. Use the dependency graph and [assessment rules](reuse.md) to show what the change could affect, what remains valid and what is uncertain. Let the reader follow each conclusion back to the relationship and evidence that support it.

In [Harbor Desk](../examples/harbor-desk.md), accepting bot replies changes what the first reply report can tell Maya. The Premium promise still depends on a reply from a person. The report alone cannot establish that the shop met its promise.

In the separate [Account regression example](../journeys/requirement-impact.md), suppose a product owner proposes changing the definition of “Account” to require a verified external identity. A linked requirement permits an account without one. Show the conflict, the dependent test plan, the milestone it supports and the people responsible and accountable under [RACI](lifecycle.md). A second product explicitly uses a different dictionary concept for bank accounts. The shared label alone gives no reason to reopen its review.

Where evidence permits, identify affected workflows, releases, builds and generated files. Estimate effort and resource use with the assumptions behind each estimate. If build dependencies are unavailable, show that gap. The owner can still act on the requirements conflict.

## After a change

Compare the actual revision with the same baseline using the same graph and rules. Preserve the original forecast and identify changes to the proposal, dependencies or rules that could explain differences. Distinguish what the revised graph implies from what people or tools actually observed.

In the example, a reviewer might update the requirement and add an acceptance criterion. The revision confirms both edits. A test plan still describes intended coverage until a result shows what ran. If a build report later reveals a previously unknown dependency on the definition, show that newly discovered effect beside the original gap.

Keep the forecast, observed outcomes and remaining unknowns visible together. An analysis alone cannot authorize work or change a release decision.
