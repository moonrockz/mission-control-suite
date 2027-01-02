---
type: Milestone
title: Compare selected folders in Blood
description: A local comparison can follow declared links from a library to a consumer in another checkout.
id: blood-folders
owner: Mission Control Blood maintainers
workstream: /blood.md
products:
  - /products/mission-control.md
status: draft
---

# Compare selected folders in Blood

**Proposed outcome.** A maintainer runs the [host upgrade experiment](../blood-roadmap.md#first-experiment)
against two read-only folders without copying either into the other.

## Conditions

- Load only explicitly selected roots. Resolve each file's prefixes locally and join declared dependencies by full IRI. Preserve unfamiliar predicates without treating them as dependencies.
- From the upgrade review, follow a check to its dictionary entry. Show the definition, full IRI and source location. If only a label is available, report the missing definition.
- Show the shared upgrade review and the distinct diagnostic and JSON checks. Report each edge's input root, relative file and line even when filenames repeat.
- Add one edge and verify the new paths. A duplicate label requires an IRI. A missing requested root produces a diagnostic, a failing exit status and no partial report.
- Keep both single-workspace Harbor Desk comparisons working without network access or a service.

## Evidence to collect

Apply the [shared command checks](../requirements/command-contracts-tests.md)
to comparison and explanation separately. Record the registry entry, CLI
command and UI action for each, identifying any missing interfaces.

Save the input revisions, exact edits, text and JSON output and both exit
paths. Compare the original folders before and after. Repeat with a
Morphir example for [consumer impact](consumer-impact.md).
