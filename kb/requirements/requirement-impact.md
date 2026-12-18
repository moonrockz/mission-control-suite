---
type: PRD
title: Preview the impact of a requirement change
description: Compare two verification policies and show affected users, evidence gaps and responsibilities.
owner: Suite maintainers
status: draft
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#prd
outcome: A product owner can explain which policy preserves reading and drafting and what remains unknown about publishing before changing the workspace.
---

# Preview the impact of a requirement change

**Proposed product requirements.** This [journey](../journeys/requirement-impact.md) tests whether a product owner can protect publishing while preserving access for people who draft content. The owner may choose to defer a decision. The [milestone](../milestones/requirement-impact.md) describes how to verify the outcome.

## Starting workspace

Use this hypothetical case for the first offline comparison.

- An existing reader uses a Mission Control [Account](urn:mc:vocab#Account) without a verified external identity to read private posts. A separate rule allows an unverified author to save drafts. A prior review accepted that drafting behavior. Another product uses “Account” for a bank account with a distinct dictionary identifier and no dependency on publishing.
- Users can publish through an editor or an import job. A passing check shows that the editor rejects an unverified publisher. The import job has a test plan but no observed result. A separate check shows that reopening a saved draft preserves its text.
- The publishing team investigates gaps. The product owner decides whether to proceed. The support team advises on access changes. Authors receive the outcome.

## Requirements

### Functional requirement: impact-1 Compare two alternatives

WHEN a product owner explores a change from the publishing requirement, Mission Control SHALL compare two [planning scenarios](https://moonrockz.github.io/mission-control#planning-scenario) with the same identified baseline.

#### Acceptance criteria

- The owner can inspect the baseline, the assumptions and the proposed change for each alternative. One requires every account to have a verified external identity. The other requires one only when publishing through either route.
- Editing one alternative leaves the other and the baseline intact. The comparison distinguishes predicted effects from observations.

### Functional requirement: impact-2 Explain who is affected

WHEN the owner inspects a predicted effect, Mission Control SHALL show the dependency path from the proposed change to the affected requirement and user.

#### Acceptance criteria

- Requiring verification for all accounts conflicts with the existing reader's access and the author's ability to save drafts. The publishing-only change preserves both. The owner can follow each claim to its source.
- Removing the reader access rule leaves the effect on readers unknown. The assessment still explains the effect on authors.
- A matching label alone leaves the bank account outside the affected set. Removing the link that disambiguates an account produces an explicit uncertainty and identifies the missing context.

### Functional requirement: impact-3 Explain reassessment and coverage

WHEN the owner compares effects, Mission Control SHALL explain which [evidence and decisions](../designs/reuse.md) still apply, which need reassessment and which are missing.

#### Acceptance criteria

- Changing the shared definition reopens the drafting review. Restricting publication alone preserves that review when its inputs and policy still match. The unchanged text preservation check remains available for its original claim.
- The owner can trace a [combined assessment](../designs/rubrics.md) to its domain clarity and verification scorecards, individual findings and coverage. A clear definition cannot fill a gap in verification.
- Only one of the two publishing routes has observed verification evidence. The import test plan leaves the other route unverified. If the editor result becomes unavailable, neither route has observed coverage.

### Functional requirement: impact-4 Find who can act

WHEN the owner follows a gap to its [responsibilities](../designs/lifecycle.md), Mission Control SHALL identify the relevant RACI assignments and preserve the comparison on return.

#### Acceptance criteria

- The publishing team is responsible, the product owner accountable, support consulted and authors informed. If the responsible team is missing, the owner sees the vacancy.
- Returning from the evidence or responsibility view restores both alternatives and the selected gap. Inspecting a role sends no notification and grants no approval.

### Functional requirement: impact-5 Revisit a forecast

WHEN the owner returns to a saved comparison after the baseline changes, Mission Control SHALL retain the original forecast and identify what needs a fresh assessment.

#### Acceptance criteria

- The owner can refer to each saved alternative by its own identifier. After an import result arrives for a later revision, the original comparison still shows its evidence gap.
- If the import job allows an unverified publisher, reassessment shows results for both routes and identifies the failed import check. Only the editor meets the condition. A subsequent passing import check shows both routes meeting it and preserves the failure history.
- Discarding an unsaved alternative leaves the saved comparison intact.

### Non-functional requirement: impact-6 Work offline without side effects

WHILE external services are unavailable, Mission Control SHALL support the entire comparison using local information without applying either change.

#### Acceptance criteria

- With network access disabled and no AI, CI connection or software factory configured, the owner completes impact-1 through impact-5. Unknown build costs remain visible as unknown.
- The original dictionary, requirements, policies and delivery state remain unchanged. Saving a comparison retains only the planning record and its supporting context. No build, approval or release starts.

## Scope and delivery

Follow the [requirement map](requirement-impact-map.md) to the proposed [engineering requirements](requirement-impact-erd.md) and [test plan](requirement-impact-tests.md).

This milestone ends with an informed choice or a documented gap. Enacting the policy, contacting participants and running the missing tests are separate activities. Link future implementation changes to these requirement IDs when they exist. No implementation or acceptance result is claimed here.
