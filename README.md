# Mission Control Suite

Follow a product need from a decision to a checkable outcome. This repository holds the shared dictionary, knowledge base and roadmap for [Mission Control](kb/products/mission-control.md) and its planned [software factory](kb/products/software-factory.md).

- **Planning a change?** Follow [one project owner's journey](kb/journeys/adopt.md) through the [roadmap](kb/roadmap.md).
- **Setting a document policy?** Try one example below. You can keep your current filenames and review process.
- **Working across repositories?** Read the [suite charter](kb/suite.md) and [delivery decisions](kb/decisions/delivery.md).

## What works today?

Start with [implementation evidence](kb/index.md#implementation-evidence) and check the revision and limits before relying on a result. The [factory roadmap](kb/factory-roadmap.md) describes proposed outcomes. A design can be agreed while its implementation remains unverified.

## Artifact catalog

Each row links to a working example. The [RDF vocabulary](standards/artifacts/terms.ttl) gives every kind an identifier under `https://moonrockz.org/standards/mission-control/artifacts#`. Append the key in the first column.

| Key | Example | The suite checks for | Severity | Weight |
| --- | --- | --- | --- | ---: |
| `adr` | [Architecture Decision Record](kb/decisions/catalog.md) | An owner | Error | 10 |
| `prd` | [Product Requirements Document](kb/examples/prd.md) | A user outcome and at least one requirement | Error | 15 for the outcome, 25 for requirements |
| `erd` | [Engineering Requirements Document](kb/examples/erd.md) | A verification method and at least one requirement | Error | 10 for verification, 25 for requirements |
| `test-plan` | [Test Plan](kb/examples/test-plan.md) | A test environment | Warning | 5 |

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

### Scoring and traceability

- Missing all requirement statements costs 25 points and raises an error.
- Mixing grouped requirements and a requirements table in one document costs five points once. Follow the warning by moving all entries to either format. Strict validation treats warnings as failures.
- Duplicate IDs, invalid rows, invalid mappings and inconsistent links raise errors. Check these separately from the numeric score.
- Record acceptance criteria and link to the implementation, [test plan](kb/examples/test-plan.md) and [verification results](kb/evidence/catalog-38c552d.md). A mapped change or a high document score supplies no proof of fulfillment.

See the [rules](rules/requirements.yaml) and [weights](.config/mission-control/config.toml).

## Try a rule

Start in the repository root. The examples were checked with [Mission Control](https://github.com/moonrockz/mission-control) 0.19.0 and [Mission Control Tools](https://github.com/moonrockz/mission-control/tree/main/apps/tools) 0.7.0 built from source. Check that your tools CLI includes `standards`.

```sh
mission-control-tools standards check
mission-control dictionary show "Engineering Requirements Document"
mission-control kb validate kb --strict
mission-control kb rules test rules/artifacts.yaml rules/requirements.yaml
```

Expect the definition, a clean knowledge check and three passing fixtures. They cover missing fields, empty sections, both formats, mixed documents and traceability errors.

In a scratch copy, remove `owner` from [the ADR](kb/decisions/catalog.md) and run the knowledge check again. Expect `adr-owner` on that file alone. Restore the owner and repeat the check.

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
