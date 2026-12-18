---
type: User journey
title: Choose where to require verification
description: A product owner explores two ways to protect publishing before changing a requirement.
---

# Choose where to require verification

This Account example remains a regression case for the Scala planner.
For an introduction, start with [Jo's chat at Harbor Desk](harbor-desk.md).

**Proposed journey.** A product owner wants to prevent publishing without a verified external identity. They want to know whether people who only read or draft content would lose access. The workspace and publishing rules below are hypothetical.

```mermaid
flowchart TD
    Goal(["Product owner reviews publishing access"])
    Goal --> Base["Compare policies from the same revision"]
    Base --> All["Require verification for all accounts"]
    Base --> Publish["Require verification only to publish"]
    All --> Blocked["Unverified users cannot read private posts or save drafts"]
    Publish --> Kept["Unverified users can still read private posts and save drafts"]
    Blocked --> Gap["Editor check passed. Import result missing."]
    Kept --> Gap
    Gap --> Who["Find who investigates and who decides"]
    Who --> Discard(["Discard the comparison"])
    Who --> Save["Save the forecast"]
    Save --> Later(["Reopen and compare the failed import check with the earlier gap"])
```

## Trace the effects and revisit the forecast

1. Start from the publishing requirement in a local workspace. Follow its link to [Account](urn:mc:vocab#Account) and see that the current definition allows a user without a verified external identity.
2. Compare two [planning scenarios](../designs/scenarios.md) from that revision. Require verification for every account in one. Require it only at publication in the other.
3. Trace the predicted effects to the rules that let unverified readers open private posts and authors save drafts. Check why a bank account mentioned in another product is outside this change.
4. Inspect the reviews, test coverage and people affected. The editor check passed, but the import job has only a test plan. Identify the publishing team as responsible for investigating the gap, then return to both alternatives.
5. Explain which alternative preserves reading and drafting, what still needs checking and who can decide whether to proceed. Save the comparison to revisit it or discard it without applying either alternative.
6. Reopen the saved forecast after an import check fails. Compare the original gap with the observed failure and decide what to investigate next.

See the [proposed milestone](../milestones/requirement-impact.md) for the return check and the [product requirements](../requirements/requirement-impact.md) for the starting data.
