# Mission Control Suite

[Browse the suite knowledge base](https://moonrockz.github.io/mission-control-suite/)

Follow a product need from a decision to a checkable outcome. This repository holds the shared dictionary, knowledge base and roadmap for [Mission Control](kb/products/mission-control.md) and its planned [software factory](kb/products/software-factory.md).

- **New here?** Start with [Jo's missing lamp](kb/journeys/harbor-desk.md). Harbor Desk is our fictional reference product. [Try the Scala comparison](kb/examples/harbor-desk.md) to see how a bot can change a report while a customer still waits for help.
- **Maintaining several projects?** Follow the [Mission Control product roadmap](kb/mission-control-roadmap.md) across Moonrockz, Morphir and Eleven19, or start with the [Blood CLI roadmap](kb/blood-roadmap.md).
- **Planning a change?** Follow [one project owner's journey](kb/journeys/adopt.md) through the [roadmap](kb/roadmap.md), or [illustrate your own journey](#illustrate-a-user-journey).
- **Setting a document policy?** Try one example below. Choose the checks that fit your project. The ADR filename rule is a separate pack.
- **Adding a Mission Control feature?** Register its [shared command contract](kb/requirements/command-contracts.md) and [check the CLI and UI together](kb/requirements/command-contracts-tests.md).
- **Working across repositories?** Read the [suite charter](kb/suite.md) and [delivery decisions](kb/decisions/delivery.md).
- **Picking up work?** [Choose a handoff](kb/proposals/handoffs.md) for the owning repository, dependencies and acceptance checks.

## What works today?

Start with [implementation evidence](kb/index.md#implementation-evidence) and check the revision and limits before relying on a result. The [factory roadmap](kb/factory-roadmap.md) describes proposed outcomes. A design can be agreed while its implementation remains unverified.

## Moonrockz identifiers

Use `https://moonrockz.github.io/` as the prefix for Moonrockz schemas, knowledge resources and RDF IRIs. Keep external vocabulary identifiers and intrinsic Mission Control terms as their publishers define them. An IRI identifies a resource even when no web page is served there.

The suite dictionary uses `https://moonrockz.github.io/mission-control#`. The [catalog decision](kb/decisions/0001-share-artifact-kinds-by-identifier.md) explains how to move an existing workspace to the new identifiers.

## Artifact catalog

Each row links to a working example. The [RDF vocabulary](standards/artifacts/terms.ttl) gives every kind an identifier under `https://moonrockz.github.io/standards/mission-control/artifacts#`. Append the key in the first column.

| Key | Example | The suite checks for | Severity | Weight |
| --- | --- | --- | --- | ---: |
| `adr` | [Architecture Decision Record](kb/decisions/0001-share-artifact-kinds-by-identifier.md) | Filename, owner, status, context, options, decision, rationale and consequences | Errors and warnings | [ADR weights](#explain-an-architecture-decision) |
| `prd` | [Product Requirements Document](kb/examples/prd.md) | A user outcome and at least one requirement | Error | 15 for the outcome, 25 for requirements |
| `erd` | [Engineering Requirements Document](kb/examples/erd.md) | A verification method and at least one requirement | Error | 10 for verification, 25 for requirements |
| `test-plan` | [Test Plan](kb/examples/test-plan.md) | A test environment | Warning | 5 |

## Illustrate a user journey

Name the person and their goal, then show the path to the outcome before
the written steps. Keep the text useful for anyone who cannot see the
diagram. The [Harbor Desk story](kb/journeys/harbor-desk.md) follows Jo
through a chat. Keep the explanation of how to use Mission Control in a
[separate walkthrough](kb/examples/harbor-desk.md).

For `type: User journey`, the [journey rule](rules/journeys.yaml) expects
at least one diagram in a closed Markdown code block. Use a Mermaid
flowchart like the examples, a PlantUML activity diagram or a BPMN process.
The rule looks for source beyond a heading or empty wrapper. A diagram
inside a quoted or fenced example, a static image or a link alone earns
no credit under this rule.

A missing diagram raises one `journey-diagram` warning per journey and
costs [five points by default](.config/mission-control/config.toml).
Strict validation fails on the warning. A second diagram earns no bonus.

### Review the rendered diagram with the text

Can you follow the same
person through each choice and reach the same outcome? In Jo's chat,
check who replied after eight seconds, who answered after seven minutes
and why Jo had to repeat the order number. Rendering and agreement with the text
remain manual checks.

## Explain an architecture decision

Write for someone who may need to reverse the decision. Can they explain
what mattered then, what the team gave up and which changed assumption
would lead them to reconsider?

Copy the [suite MADR template](templates/adr.md) to
`kb/decisions/NNNN-title-with-dashes.md`. Follow the
[MADR filename convention](https://adr.github.io/madr/) and take the next
four-digit number in the suite, starting at `0001`. Check for a collision
before sharing a new record. Keep the number when a decision is superseded
and refer to it as `ADR-0001` in other records. Leave the title unnumbered.
Add the title and description to the [index](kb/index.md). Compare the
[two choices for Kyo data types](kb/decisions/0003-reuse-kyo-data-types-in-portable-rdf.md) with the
[three choices for RDF](kb/decisions/0002-treat-rdf-as-a-shared-moonrockz-foundation.md). Keep open questions in a
proposal until a decision is made. A draft template will flag gaps until
you replace the prompts.

**Compare at least two real choices, including the one selected.** Prefer
three when the team genuinely weighed three. Two can earn full credit.
Include keeping the current approach only if someone actually considered
it. If only one path was available, explain the constraint and leave the
comparison finding visible. Never invent a rejected option to clear it.

### Use MADR with Mission Control

The suite follows [MADR](https://github.com/adr/madr/blob/main/template/adr-template.md)
with one metadata adjustment. Mission Control reserves `status` for document
maturity (`draft`, `stable`, `deprecated`). Use `decision-status` for the MADR
lifecycle, such as `proposed`, `accepted` or `superseded by ADR-0123`. Set
`date` to the last decision update. Record the decision makers and, when
known, who was consulted and informed. Keep `type: ADR` so the rules apply.
Acceptance alone says nothing about implementation.

| Field or section | What a reader should learn | Deduction |
| --- | --- | ---: |
| Filename | Does the ADR have a unique four-digit number and a lowercase, hyphenated name? | 5 |
| `owner` | Who can explain or revisit the decision? | 10 |
| `status` and `decision-status` | Where do the document and the decision stand? | 5 |
| Context and Problem Statement | What problem and constraints drove the decision? | 10 |
| Considered Options and Pros and Cons of the Options | What did each option offer and cost? Why was each alternative rejected? | 25 |
| Decision Outcome | What exactly did the team choose? | 20 |
| Reason in Decision Outcome | Which constraint tipped the balance? | 20 |
| Consequences | What gets better and what burden remains? | 10 |
| Decision Confidence | What supports the current assessment and where does the evidence stop? | 5 |
| Assumptions | What must remain true for this choice to work? | 5 |
| Reconsideration Triggers | What observable change should prompt whom to revisit the decision? | 5 |

The [filename rule](rules/adr-filenames.yaml) checks records with `type: ADR`
in the same knowledge bundle, across folders. Use `0001` through `9999`,
a dash, then one or more lowercase words or numbers separated by single
dashes and the extension `.md`. An invalid name or a reused number costs
each affected ADR five points once. If two branches take the same number,
renumber the new record and update its links. Gaps carry no penalty.

Write a context paragraph and list the competing priorities under Decision
Drivers. Use a bullet for each considered option. Repeat its name in a
level-three heading under Pros and Cons of the Options. Use one paragraph
per choice in Decision Outcome, following the template's quoted names
and `because` clauses. State one choice and explain every rejection.
For each option and for the overall Consequences, include both a
`Good, because` bullet and a `Bad, because` bullet.

Use Confirmation to explain how to check the outcome. Confirmation and
Decision Drivers guide the reviewer without adding deductions.
The [decision rules](rules/decisions.yaml) charge once for an incomplete
comparison. The [owner rule](rules/artifacts.yaml) and
[weights](.config/mission-control/config.toml) remain configurable.

### Explain uncertainty under More Information

Use three level-three headings. Each missing or incomplete check raises
its own five-point warning. Strict validation treats warnings as failures.
The score starts at 100 and stops at zero. A well-explained low-confidence
decision can earn 100.

- **Decision Confidence** starts with `Low, because`, `Medium, because` or
  `High, because`. Use one paragraph. Cite what you know and name the most
  important gap. Use Low when a key claim is untested, Medium for partial
  evidence and High for direct evidence within a stated scope.
- **Assumptions** lists at least one condition that could prove false.
  Separate assumptions from observations. For example, reviewers may
  assume every offline checkout includes the approved snapshot.
- **Reconsideration Triggers** lists at least one `If …, then …` bullet.
  For example, if an offline checkout cannot resolve a pinned term, then
  suite maintainers should revisit how snapshots are distributed.

These are current assessments. Keep prior assessments in revision history
and update the date when the judgment changes. A trigger calls for review.
It cannot automatically reverse a decision or authorize delivery.

**Reviewer check.** Look for two names describing the same choice, a
strawman alternative, a mismatch between the outcome and the drivers,
or a rationale that repeats the choice. Ask for a source when a claim
depends on a measurement or external constraint. The automated checks
can verify structure and catch common placeholders. They cannot establish
what the team actually discussed or whether the trade-off was sound.

The [MADR template](https://github.com/adr/madr/blob/main/template/adr-template.md)
shows how to compare options and justify their outcomes. Its option count
can vary. The two-choice minimum and weights are suite policy.
[Michael Nygard's ADR guidance](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
emphasizes the forces behind a decision and its positive and negative effects.
[Microsoft's ADR guidance](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record)
also recommends recording rejected options, trade-offs and confidence.

## Write requirements

Choose one format per PRD or ERD. Both formats support functional behavior and non-functional constraints. Keep the same ID when editing a statement or moving it to a file. Use a slug and sequence number such as `catalog-1`, unique within the document. Reference the document and ID together across projects.

### Grouped requirements

The [PRD](kb/examples/prd.md) uses a level-three heading per requirement. State the behavior in a paragraph. EARS wording helps separate a trigger from the expected response.

```markdown
## Requirements

### Functional requirement: catalog-1 Find an unowned decision

WHEN a reviewer checks an unowned decision, the checker SHALL identify its file.

#### Acceptance criteria

- The report names the file and the missing owner field.
```

Use `Non-functional requirement:` for a constraint. Existing named groups without an ID still count for presence. Give them an ID before mapping changes to them.

### Requirements table

The [ERD](kb/examples/erd.md) uses this table directly under `## Requirements`. Keep each row on one line and use the columns and outer pipes shown here.

```markdown
## Requirements

| ID | Type | Requirement |
| --- | --- | --- |
| catalog-2 | Non-functional | [Offline operation](catalog-2.md) |
| catalog-3 | Functional | The CLI shall preserve the local PRD label. |
```

Inline statements and links can share the table. A [dedicated document](kb/examples/catalog-2.md) uses `type: Requirement`, a matching `id` and `category`, and an Acceptance criteria section. Use a local Markdown link for the entire cell. Move long descriptions or text containing literal pipes into that file.

### Map OpenSpec changes to a PRD

Add an `## OpenSpec changes` table to the PRD. Use one row per change and requirement pair. Repeat either column to map several changes to one requirement or one change to several requirements.

```markdown
## OpenSpec changes

| Change | Requirement ID |
| --- | --- |
| [add-export](https://github.com/acme/app/blob/main/openspec/changes/add-export/proposal.md) | catalog-1 |
```

Use a revision permalink when available. The [worked example](kb/examples/prd.md) links an archived change. The rule checks the path format and local ID. Review the source to confirm scope. This mapping neither fetches the remote file nor synchronizes its text.

Inspect IDs, change URLs and references with Mission Control. Each mapping row carries `openspec-change` and `requirement-ref` on the same text range. Each declaration has a `requirement-id` on its group or row.

```sh
mission-control tool call read_resource_view --json-arg '{"path":"kb/examples/prd.md"}' --format jsonl
```

### Trace a requirement across documents

Start from the [owner check example](kb/examples/relationships.md). In a document with `type: Requirement map`, put a table under `## Relationships`. Use local Markdown links for both ends and the exact ID as a requirement link's label.

| Source | Relation | Target |
| --- | --- | --- |
| [catalog-4](kb/examples/erd.md) | refines | [catalog-1](kb/examples/prd.md) |
| [catalog-4](kb/examples/erd.md) | depends-on | [catalog-5](kb/examples/erd.md) |
| [Owner rule at 38c552d](kb/evidence/catalog-38c552d.md) | satisfies | [catalog-4](kb/examples/erd.md) |
| [Owner check](kb/examples/test-plan.md) | verifies | [catalog-1](kb/examples/prd.md) |

Read each row from left to right. An engineering requirement can refine a product requirement or depend on a prerequisite. A test plan describes coverage. A satisfaction claim points to the revision and scope of an observed result. A reviewer still needs to check that the result supports the claim.

The [relationship rules](rules/relationships.yaml) expose source, relation and target on the same text range. Inspect the [dictionary](.mission-control/dictionary/relationships.ttl) for the meaning of each relation.

### Scoring and traceability

- Missing all requirement statements costs 25 points and raises an error.
- Mixing grouped requirements and a requirements table in one document costs five points once. Follow the warning by moving all entries to either format. Strict validation treats warnings as failures.
- Each local link that Mission Control reports as broken costs 10 points. Two occurrences cost 20, even if they point to the same file. A missing file incurs no second identity penalty. The check runs offline and does not test external URLs.
- A link to the wrong requirement ID or category, an invalid relationship or an invalid OpenSpec mapping costs 10 points per finding. Duplicate IDs and malformed requirement rows raise errors independently of the numeric score.
- Link scoring applies across the knowledge base. A document previously marked unscored can now earn 100 from link checks alone. Read the rubric to see what the score covers.
- Record acceptance criteria and link to the implementation, [test plan](kb/examples/test-plan.md) and [verification results](kb/evidence/catalog-38c552d.md). A mapped change or a high document score supplies no proof of fulfillment.

See the [rules](rules/requirements.yaml) and [weights](.config/mission-control/config.toml).

## Change a shared policy

Use the [software factory](SOFTWARE_FACTORY.md) to check a document, rule or vocabulary change before sharing it. See [what both readers should agree on](kb/designs/policy-contracts.md) and the [rule pack proposal](kb/proposals/rule-pack-sources.md) for the proposed authoring experience.

## Try a rule

Start in the repository root. The examples were checked with [Mission Control](https://github.com/moonrockz/mission-control) 0.19.0 and [Mission Control Tools](https://github.com/moonrockz/mission-control/tree/main/apps/tools) 0.7.0 built from source. Check that your tools CLI includes `standards`.

```sh
mission-control-tools standards check
mission-control dictionary show "Engineering Requirements Document"
mission-control kb validate kb --strict
mission-control kb rules test rules/*.yaml
```

Expect the definition, a clean knowledge check and eight passing fixture sets. They cover journey diagrams, ADR filenames, decision comparisons, missing fields, evidence, empty sections, both requirement formats, mixed documents and traceability errors.

In a scratch copy, remove `owner` from [the ADR](kb/decisions/0001-share-artifact-kinds-by-identifier.md) and run the knowledge check again. Expect `adr-owner` on that file alone. Restore the owner and repeat the check.

## Choose your own policy

1. **Name the kind.** Use the full IRI in a workflow. In Mission Control, the short label PRD already refers to BMAD. Look up the suite term by its expanded label or IRI.
2. **Select the documents.** Adapt one entry from the [rule pack](rules/artifacts.yaml). It checks the local frontmatter `type`. The example field `artifact_kind` records the corresponding IRI for readers. It does not automatically create workflow evidence.
3. **Grade the finding.** Set severity in the rule and points in the [project configuration](.config/mission-control/config.toml). A missing ADR owner costs ten points on the document and raises an error. The score alone grants no approval.

To check the distinction between plans and results, run `mission-control kb rules test rules/evidence.yaml`. The fixture expects four incomplete evidence records to fail. A proposal and a design need none of those fields. The [rule](rules/evidence.yaml) checks for the required fields. A reviewer still has to check that the cited evidence supports the claim.

To inspect the [example workflow](.mission-control/workflows/suite-design.yaml), register this checkout once and run the checks below.

```sh
mission-control project add . --title "Mission Control Suite"
mission-control product list
mission-control planning list
mission-control workflow validate
mission-control workflow effective
```

Look for two milestones and the `suite-design` workflow. Its tests keep a test plan, an observed result and an owner's decision separate. Use this workflow for a design review. A small fix can use its own check.

## Share the vocabulary

In a project beside this checkout with no existing standards lock, inspect the bundle and compare its digest with the [reviewed selection](standards/selection.json). Verify the publisher independently before installing.

```sh
mission-control-tools standards inspect ../mission-control-suite/standards/artifacts
mission-control-tools standards install --selection ../mission-control-suite/standards
mission-control-tools standards check
mission-control dictionary show "Product Requirements Document"
```

Commit the lock, managed attributes and digest folder. Leave local writer and staging files out of Git. A fresh checkout can run `mission-control-tools standards install` offline. It uses the committed lock. The selection installs only vocabulary. Rules, weights and workflows remain local choices.

If you already have a lock, preserve existing roots in a combined selection and review the [update and rollback procedure](https://github.com/moonrockz/mission-control/tree/main/apps/tools#share-standards-between-projects) before updating.

## Next steps

Browse the [knowledge base](kb/index.md) or check the [first milestone](kb/milestones/adopt.md) against the [test plan](kb/examples/test-plan.md).

## Show interface changes in pull requests

The check covers web UI files, page layouts and site assets. Edits to knowledge pages or Markdown templates alone do not trigger it. Apply the `ui-change` label for a visible change outside the [configured paths](.github/workflows/ui-screenshots.yaml).

Embed a current screenshot under `## Screenshots` in the PR description. Use sample data, descriptive alt text and a short explanation. Show before and after when a comparison helps. The [Moonbase rule](https://github.com/moonrockz/moonbase/blob/53d1c1c04eca37fd7ab0b8fbc9d7a7d351ea9fb9/kb/standards/ui-screenshots.md) checks for an embedded image. Reviewers verify that it loads and shows the change.
