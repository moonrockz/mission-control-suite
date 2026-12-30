# Mission Control Suite software factory

Use Mission Control to review the suite's own documents and resources.
The [auto-mate product plan](kb/products/software-factory.md) includes
the shared software factory. The current tool is still called
`mc-factory`. The commands below use Mission Control
0.19.0 and Mission Control Tools 0.7.0. You can run the first checks from
the repository root without registering a project or installing agent skills.

## Put the record where readers will look

| If you are changing… | Start here | Check before sharing |
| --- | --- | --- |
| A decision | [MADR template](templates/adr.md) in `kb/decisions/NNNN-title.md` | Unique number, real options, trade-offs, rationale, confidence and conditions for review |
| A proposal or shared design | [Proposals](kb/proposals/) or [designs](kb/designs/) | Identify what is proposed, what was agreed and who owns it |
| A requirement or test plan | [Requirements](kb/requirements/) | Stable requirement IDs, acceptance checks, links and a test environment |
| A verified result | [Evidence](kb/evidence/) | Pin inputs, record the method, observed result and limits |
| A term, rule or workflow | [Dictionary](.mission-control/dictionary/), [rules](rules/) or [workflows](.mission-control/workflows/) | Look up the term first. Exercise a passing and a failing example. |

Link new knowledge pages from the [index](kb/index.md). Follow the
[policy contract](kb/designs/policy-contracts.md) for behavior shared
by several products. Keep language-specific plans and tests with each reader.

## Check the content and layout

```sh
mission-control-tools standards check
mission-control dictionary format --check
mission-control kb rules check rules/*.yaml
mission-control kb rules test rules/*.yaml
mission-control kb validate kb --strict
```

Build the site with `mkdocs build --strict` using `mkdocs-material==9.7.1`.
Check links, headings, tables and diagrams in the output. Review the
reasoning and examples yourself. A required section can still give poor advice.

For a changed rule, inspect its source with `mission-control kb rules show adr-owner kb`,
substituting its name. Check the [project weights](.config/mission-control/config.toml)
and run its fixtures. For a vocabulary release, follow the
[consumer installation exercise](README.md#share-the-vocabulary) in a clean project.

## Exercise the review workflow

Use a disposable copy for deliberate errors. Point `MISSION_CONTROL_HOME`
at an empty temporary directory before registering that copy. Run the
following commands from its root.

```sh
mission-control project add . --title "Mission Control Suite"
mission-control workflow validate
mission-control workflow effective
mission-control tool call read_scorecard --json-arg '{"target":{"Document":{"path":"kb/decisions/0005-share-policy-contracts-in-the-suite.md"}}}'
```

Try the [ADR checks](kb/evidence/policy-authoring.md) one at a time.
Run strict validation and read the scorecard after each edit. Restore the
original before trying the next case. Report errors even if the grade stays A.
Review the [suite workflow](.mission-control/workflows/suite-design.yaml)
for the evidence and owner decision required at each stage.

## Check the factory and try additional rules

In a fresh disposable copy, try the customer installation path. With the
`custom` profile, this repository defines the commands to run. Choose the agent you use.

```sh
mission-control-tools factory install --agents codex --profile custom
mission-control-tools factory check --bundle
```

This checks the installed factory files. Run the knowledge checks separately.
The suite has no committed factory lock. Keep the trial installation local.

To review readability, copy `rules/user-docs.yaml` and its `rules/fixtures/user-docs/`
from Mission Control revision `3ceeb765` into the corresponding paths in the
scratch copy. Add `"./rules/user-docs.yaml"` to `[kb].use` in the copy's
configuration. Run the fixtures and validate the changed pages by path.

```sh
mission-control kb rules test rules/user-docs.yaml
mission-control kb validate kb/designs/policy-contracts.md kb/requirements/rule-pack-tests.md --strict
```

Record the affected pages and any findings outside the change separately.
The trial pack remains optional. Passing it on changed pages does not
certify the whole site. Check the [observed results](kb/evidence/policy-authoring.md)
before proposing broader adoption.
