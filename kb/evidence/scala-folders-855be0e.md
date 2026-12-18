---
type: Implementation evidence
title: Combine Harbor Desk and suite folders
description: The staged Scala CLI traced suite requirements beside Harbor Desk with both checkouts protected from writes.
owner: Suite maintainers
revision: 855be0eff0a40358e2cfe7ee304c82fe328376b4
method: Local macOS run of the staged Scala CLI with network access and writes to both input trees denied.
evidence_ref: src/test/scala/moonrockz/missioncontrol/RequirementMapTest.scala
limits: Local directories and explicit requirement maps only. No remote retrieval or MoonBit parity claim.
---

# Combine Harbor Desk and suite folders

The Scala CLI loaded [Harbor Desk](../examples/harbor-desk.md) and the
suite's dictionary and knowledge base from separate checkouts. The suite
revision was `f1312f4383a7f9ef76d31dc3a051c50062418fa5`.

## Observed results

- The `impact-3` query reached `impact-eng-3`, `impact-eng-4` and planned
  cases 3 and 4. Each document path started with `sources/suite/kb/`.
- Comparing Jo's two measures with the folder options reversed gave the
  same baseline as the suite query. The two measures still led to the
  report and the promise respectively.
- Without the folder options, the original Harbor Desk comparison returned
  byte-for-byte identical JSON to the [earlier run](scala-support-4a3fc0d.md).

The full Scala run passed 54 tests, including a wrapper for six Cucumber
scenarios. The Laika site built locally.

## Limits

The two graphs coexist. Loading them establishes no link between a support
chat and a suite requirement. Each map resolves Markdown links inside its
own knowledge base. The CLI reads local files selected for that invocation.
It does not synchronize repositories or authenticate sources.
