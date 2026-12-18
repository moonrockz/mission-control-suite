---
type: Proposal
title: Combine scorecards for one document
description: Help an author see which checks ran and which words still need a precise meaning.
owner: Suite maintainers
status: draft
artifact_kind: https://mission-control.local/ns/artifact-kind#proposal
---

# Combine scorecards for one document

**Draft for discussion.** This example applies the [agreed design for composing rubrics](../designs/rubrics.md). The [suite roadmap scored 100 for link validity alone](../evidence/links-1ea96ec.md). A reviewer needs to know what that score covers before using it to make a decision.

## Start with one PRD

Let the rubric for a product requirements document (PRD) select reusable scorecards. Each answers a question about the same document revision.

| Scorecard | Question |
| --- | --- |
| Requirements | Does the author state at least one functional or non-functional requirement and explain how to accept it? |
| Domain clarity | Can the reader tell which dictionary concept a term refers to here? |
| Traceability | Do relationships identify the right requirements, changes and evidence? |
| Link integrity | Can the reader follow each checked reference to its target? |

An engineering requirements document could reuse the same domain clarity scorecard with different weights. Offer a starter rubric so a small team can begin without configuring weights.

## Try two meanings in one requirement

> When a user connects a GitHub account, Mission Control shall associate the verified external identity with that user's Mission Control account.

In this example the first account belongs to an external provider. The second is a record of a user in a Mission Control instance. Linking both to the local Account definition would give the reader the wrong instruction even if both links opened.

- Let the author link a qualified phrase once or declare a relationship between that phrase and a dictionary identifier for a document, section or requirement. Show the definition where the reader encounters the term.
- A narrower declaration can refine the scope. If two meanings occur together, use distinct phrases or explicit links. Ask the author about conflicting declarations. Never select the first dictionary search result by default.
- Assess each relevant meaning once in its scope. Repetition earns no extra credit. Start with terms identified by the project or author. Treat guesses from prose as suggestions until confirmed.
- Give credit for a reference that resolves consistently with its declared context. A reader may still need to verify the author's choice. If the target is missing, charge link integrity once for that occurrence and explain the impact on clarity without charging again.

## Read the result

Keep each scorecard, its findings and its contribution visible. Use a weighted mean for complete, applicable scores, adjusting for [shared findings](../designs/rubrics.md#choose-the-largest-weighted-penalty) so only the largest weighted deduction counts by default. Record the document revision, dictionary version and rubric used. A policy can require a minimum on an individual scorecard independently of the average.

Show the count of evaluated checks over applicable checks for each scorecard. Include the counts even at 100% coverage. Exclude justified inapplicable checks and show why. If a required check cannot run or applicability is unknown, mark the result incomplete and keep available scores visible. Leave a document with no applicable checks unscored.

For example, a reviewer can check both account references and find only one linked to the intended concept. Coverage is two of two and clarity is one of two. If the dictionary is unavailable, the reviewer cannot reach that conclusion. Show the gap instead.

## First decision to test

Compare an explicit link on each use with one scoped declaration per meaning. Ask readers to identify both accounts from the requirement in isolation. Check whether a scoped declaration stays visible when a requirement appears outside its parent document. Keep weights and enforcement open until the examples have been reviewed.
