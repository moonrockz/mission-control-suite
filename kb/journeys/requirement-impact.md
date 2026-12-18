---
type: User journey
title: Choose where to require verification
description: A product owner explores two ways to protect publishing before changing a requirement.
---

# Choose where to require verification

**Proposed journey.** A product owner wants to prevent publishing without a verified external identity. They want to know whether people who only read or draft content would lose access. The workspace and publishing rules below are hypothetical.

1. Start from the publishing requirement in a local workspace. Follow its link to [Account](urn:mc:vocab#Account) and see that the current definition allows a user without a verified external identity.
2. Compare two [planning scenarios](../designs/scenarios.md) from that revision. Require verification for every account in one. Require it only at publication in the other.
3. Trace the predicted effects to the rules that let unverified readers open private posts and authors save drafts. Check why a bank account mentioned in another product is outside this change.
4. Inspect the reviews, test coverage and people affected. A publishing route has no verification result. Find who can investigate it, then return to both alternatives without losing the comparison.
5. Explain which alternative preserves reading and drafting, what still needs checking and who can decide. Save the comparison to revisit it or discard it without applying either alternative.
6. Reopen the saved forecast after an import check fails. Compare the original gap with the observed failure and decide what to investigate next.

See the [proposed milestone](../milestones/requirement-impact.md) for the return check and the [product requirements](../requirements/requirement-impact.md) for the starting data.
