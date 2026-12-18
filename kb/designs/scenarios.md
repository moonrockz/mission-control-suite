---
type: Design
title: Compare planning scenarios
description: Explore alternatives against a common baseline without changing the workspace.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Compare planning scenarios

**Agreed design.** A [planning scenario](https://moonrockz.github.io/mission-control#planning-scenario) captures what someone wants to try and the assumptions behind it. [Impact analysis](impact.md) explains what might follow. A scenario can span product and engineering work across the suite.

## Explore a customer support decision

In [Harbor Desk](../journeys/harbor-desk.md), everyone currently reaches a
person. Keep that starting point and the same Premium promise for each
option. Compare drafts for staff, a bot answering first and a choice for
customers. Ask when Jo reaches a person and what Sam can see at transfer.

The [working comparison](../examples/harbor-desk.md) traces two measures.
Comparing the three service options in the planner is future work.

## Try two alternatives in the Account regression example

Suppose a product owner wants to prevent an unverified user from publishing. The current definition of “Account” allows a user to have no verified external identity.

1. Choose the current workspace revision as the baseline. Keep the original behavior visible for comparison.
2. In one scenario, require a verified identity for every account. Trace the effects on account creation, existing users and requirements that depend on the shared definition.
3. In another, require verification only when publishing. Trace the affected publishing workflows and check whether every route to publication enforces the requirement.
4. Compare who would be affected, which reviews remain valid, which tests are missing and how much work each option may require. Show where the evidence is too limited to compare them.

The product owner can explore both alternatives without editing the dictionary, changing a policy, scheduling a build or asking anyone for approval. The same approach can compare delivery plans under different assumptions about runner availability. AI can suggest alternatives. People can create and compare scenarios without it.

## Keep a scenario when it helps explain a decision

Give each scenario its own identifier so a reader can refer to one alternative throughout a comparison. Let people discard exploratory work or save a scenario with its baseline, proposed changes, assumptions and forecast. A [decision](https://moonrockz.github.io/mission-control#decision) can cite the saved comparison and explain why the team chose one option.

Keep the forecast distinct from approval, implementation and observed results. After delivery, compare what happened with the forecast the team used. If the baseline has moved, show that difference when reassessing the plan.
