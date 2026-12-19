---
type: Test Plan
title: Check the offline Account comparison
description: Test isolated alternatives, evidence gaps, reviewer decisions and a return to a saved forecast.
owner: Suite maintainers
status: draft
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#test-plan
environment: A local Mission Control workspace with external network access blocked, no AI, CI or factory configured, and a writable planning store separate from the source files.
---

# Check the offline Account comparison

**Planned verification.** Follow the [product owner's journey](../journeys/requirement-impact.md) from the publishing requirement. Use the [requirement map](requirement-impact-map.md) to locate the condition behind each case. The [Scala exercise](../evidence/scala-offline-f4c9c19.md) records partial verification and its limits.

## Setup

Prepare the [starting workspace](requirement-impact.md#starting-workspace) with two distinct Account identifiers. Keep the reader rule, drafting review, editor pass, import plan and text preservation result independently addressable. Record the product build, workspace snapshot, policy and dictionary revisions. Capture source digests and delivery activity before the exercise.

Conduct each mutation in a disposable copy or as a deliberate new revision. Keep the owner's source access read-only during analysis. Observe outbound attempts as well as successful calls. Run case 7 throughout.

## Cases

1. **Isolate inputs.** Start with a local edit to a rule. Compare verification for every account with verification only at publication. Reverse the order and edit only the first alternative. Check the local edit appears in both baselines and the second result stays unchanged. Change a source during capture. Expect one consistent snapshot or a retry.
2. **Follow a dependency.** Trace the account-wide conflict to reading and drafting. Check that publication alone preserves both, covers both publishing routes and leaves the bank account unrelated. Separately remove the reader rule, remove a disambiguating link and introduce a cycle. Expect a named gap for each missing input, finite traversal and intact unrelated conclusions.
3. **Challenge reuse.** Change the Account definition without changing its identifier. Expect reassessment of the drafting review and preservation of the text check for its original claim. Restore the definition and change only the publication rule. Expect reuse of the drafting review. Then withdraw trust in its producer. Expect an explanation of why the review no longer applies.
4. **Inspect the scorecards.** Follow each score to its findings. With only the editor result, expect one of two routes observed. Hide that result and expect zero. Restore it. Use the [shared deduction example](../designs/rubrics.md#choose-the-largest-weighted-penalty) as a separate calculation check. Expect 95 for confirmed duplicates and no score change when a possible duplicate is merely suggested.
5. **Follow a gap and return.** From the missing import result, find the publishing team, product owner, support team and authors in their respective RACI roles. Remove the responsible assignment and check that the vacancy remains visible. Return from the evidence and roles views. Check both alternatives and the selected gap, including when a new result arrives while away.
6. **Reopen and reassess.** Save both forecasts, discard a subsequent edit and reopen after restarting. Supply a failing import result for a later revision with unchanged editor inputs. The original shows a gap. Reassessment shows two of two observed and only one passing. Supply a passing retry. Expect two of two passing with the failure still inspectable. Make an old evidence reference unavailable and verify that its absence is visible.
7. **Check isolation.** Verify zero external requests, unchanged source digests and no resulting delivery events, notifications or approvals. Distinguish the tester's fixture updates from product writes. Inspect the saved planning records and check that unavailable cost data remains unknown.

## Return check

Ask the owner which alternative preserves reader and author access, what remains unverified in the starting comparison and who can investigate it. Record their explanation, each case's inputs and observed results, limitations and retries against the [milestone](../milestones/requirement-impact.md). Leave the owner decision separate from test results.
