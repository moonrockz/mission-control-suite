---
type: Test Plan
title: Compare rule pack readers
description: Check sources, imports, metadata, policy settings and reuse against one set of examples.
owner: Suite maintainers
status: draft
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#test-plan
environment: Isolated workspaces with a pinned suite revision, a local reader and controlled file access. Use a second offline consumer for R2.
---

# Compare rule pack readers

**Planned verification.** Use the [proposed pack examples](../proposals/rule-pack-sources.md)
as inputs. Compare each host separately. Start with two list checks that
share a helper. Report an unsupported feature as a coverage gap.

The [engine extraction](../decisions/0004-extract-rego-and-port-it-to-scala.md)
has its own milestones. Record the contract revision, implementation,
target, fixture digest, commands, observed results and gaps for each
case. Use the [handoffs](../proposals/handoffs.md) to pick up work in a product.

## R1.1 · Edit checks and helpers in external files

**Knowledge maintainers.** Agree the file grammar, trust root and byte
accounting across storage adapters. Start with
the existing list checks and compare inline, direct, named and mixed
fixtures. Verify the same findings, severity, weights,
score and budget behavior through rules check, rules test and validation.
Rename the shared file and update its declaration. Verify both checks
still run. Reject unknown names and combinations of source keys.

Compare a scalar and a one-item list for both a literal path and a glob.
For example, these two proposed YAML fragments should load identical files.

```yaml
files: "lib/**/*.rego"
---
files: ["lib/**/*.rego"]
```

Verify identical selections, findings and byte charges. A path-like
string directly in `rego-libraries` must never initiate a file read.
Compare exact paths with equivalent globs across storage adapters. Check
direct and nested matches, exclusions, test files, overlaps, empty results
and interrupted scans. Add and remove a matching file without touching YAML.
Reject missing, replaced, oversized or escaping files.

## R1.2 · Compose a library across files and packages

**Knowledge maintainers, after R1.1.** Use the same source snapshots.
Move a nested package without editing imports. Test two packages ending
in `lists` with and without distinct aliases. Preserve flat packages and
reject an import that names only a rule within a declared package.
Split one library across files and reverse their order. Verify unchanged
results and byte charges. Edit one member and check invalidation through
an indirect import. Distinguish a removed declaration from a listed file
that went missing. The latter must fail the load.

Exercise the [shared dependency](../proposals/rule-pack-sources.md#follow-a-helper-through-its-imports) with reordered declarations and
aliases. Test a missing indirect import, a cycle in unused helpers, a
long chain and the linked byte limit exactly at and one byte over the cap.
Reject conflicting definitions. A second pack with the same package name
must remain independent.

## R1.3 · Discover named checks from Rego metadata

**Rule pack maintainers, after R1.1.** Use single-file fixtures to start.
Compare an explicit check with a metadata export on a matching guide and
an unrelated document. Verify identical findings, severity, score and
budget. Confirm a collection rule runs once, helpers stay private and
duplicate names fail. Show a permitted override and a refused attempt
to weaken inherited policy. Keep the standalone reader's tests passing.

## R1.4 · Configure typed parameters and shared values

**Configuration maintainers, after R1.3.** Use the [paragraph limit](../proposals/rule-pack-sources.md#tune-a-check-without-editing-rego)
and [approved domains](../proposals/rule-pack-sources.md#share-one-value-across-checks-and-packs).

| Change | Expected work |
| --- | --- |
| Edit a weight | Recompute the score using existing findings |
| Edit a threshold | Rerun affected checks and update dependent scores |
| Omit a required value | Explain the missing input and leave the check incomplete |

Test the 80 and 81 word cases, an unchanged default, an unknown parameter,
an invalid type and a policy refusal. Give two checks sharing a module
different limits and verify isolation. Compare the work repeated for a
threshold change with a weight-only edit.
Inspect the paragraph parameter without executing the rule. Compare the
declared range, default, resolved value and origin across readers. Cover
invalid defaults, inverted bounds, unknown enum values and a list with
one invalid element.

### Check the shared list

Omit a required list, supply a scalar, then supply a valid list. Verify
the first two cases never evaluate the check or penalize the guide.
Confirm the final run reports only actual link violations and updates
coverage without losing the earlier record.
Declare `approved_domains` in the project and the editorial pack. Verify
that only adding the explicit binding supplies the project value. Remove
it and check that the architecture binding remains effective. Test a
missing reference, incompatible item types and a refused binding.

## R1.5 · Preview the impact of a change

**Reporting maintainers, after R1.2 and R1.4.** Trace a check to its
entry rule, imported files, effective parameters and policy decisions.
Change the shared domain list and compare the preview of affected checks
with actual invalidation. Explain why an unrelated result is reusable.
Change only the helper. Both list checks must change together while an
unrelated rule retains its inputs. Preserve the earlier assessment.

## R2 · Install the same rule in another project

**Standards maintainers, after R1.5.** Compare a pinned standards bundle
containing the file tree with an export that embeds a self-contained pack.
Try offline installation, a local override, a version conflict, an upgrade
and a rollback in a second repository. Require a matching reader and record
the provenance of every module. Leave imports across packs, remote
resolution and classifier support for separate decisions.
