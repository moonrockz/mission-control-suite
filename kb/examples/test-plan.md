---
type: Test Plan
title: Test the catalog journey
description: Check offline reuse, rule selection and workflow evidence.
owner: Suite maintainers
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#test-plan
environment: Clean local checkouts with Mission Control and its tools CLI.
---

# Test the catalog journey

## Cases

1. For catalog-2 and catalog-3 in the [ERD](erd.md), run the [disconnected check](catalog-2.md) and record any limits. In each checkout, verify the installed standards. Look up each full IRI in the installed vocabulary described by the [catalog decision](../decisions/0001-share-artifact-kinds-by-identifier.md) and compare the digest and preferred labels. Check that PRD still resolves to the BMAD term in Mission Control.
2. For catalog-1 in the [PRD](prd.md) and catalog-4 and catalog-5 in the [ERD](erd.md), run the incomplete fixture. Expect one finding per missing field. In a temporary copy of the suite, remove the owner from the catalog decision. Expect `adr-owner` only on that document. Restore the owner and expect no finding.
3. Validate the suite workflow. A Test Plan alone must leave the check result missing. A check result alone must leave owner approval missing.
4. Run the decision fixtures. Read the scorecard for the [catalog decision](../decisions/0001-share-artifact-kinds-by-identifier.md) in an isolated copy. Keep two complete choices including the chosen one across the list, outcome and pros and cons. Expect full credit. Remove the rejected choice from all three places and expect one 25-point deduction. Restore the comparison and remove only the reason from the chosen sentence in Decision Outcome. Expect one 20-point deduction. Restore the original and check that the findings clear.
5. Ask a reviewer to explain why offline review outweighed automatic updates, what cost the team accepted and what would make it reconsider. Record any gap in the explanation separately from the structural score.
6. In a scratch copy, change only the confidence level of a complete ADR. Low, Medium and High should earn the same score. Remove the explanation, assumptions and reconsideration triggers one at a time, restoring the document between checks. Expect a distinct five-point warning for each omission and a total deduction of 15 when all three are absent. Ask a reviewer which observation would invalidate the assumption and who would act on it.
7. In an isolated copy, add a complete, indexed ADR with a distinct title. Expect 100 for a unique, correctly numbered filename. Try a missing prefix, a malformed name and a number shared by three ADRs. Expect one five-point `adr-filename` warning per affected record. Resolve the collision and verify that the score returns to 100. Check that a policy document using the same number has no effect.
8. Read the scorecards for [adopting a rule](../journeys/adopt.md) and [comparing policies](../journeys/requirement-impact.md) in an isolated copy. Expect 100 for each. Remove the first diagram and expect one five-point `journey-diagram` warning on that journey alone. Try several empty blocks together, then restore a diagram alongside them. Expect 95 and then 100. Compare each rendered path with the written choices and outcomes separately.

## Recording

Record the commands, versions, revisions, digest, observed findings and any retry against the [milestone](../milestones/adopt.md). This plan describes intended checks. It contains no pass claim.
