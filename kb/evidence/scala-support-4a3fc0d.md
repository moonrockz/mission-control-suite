---
type: Implementation evidence
title: Trace Harbor Desk reply times
description: Two offline comparisons traced the report and Premium promise to different definitions of a reply.
owner: Suite maintainers
revision: 4a3fc0d9a94527d45d1cb6611de0f09a24812943
method: Local Scala tests and staged JVM CLI on macOS with network and example writes denied during the queries.
evidence_ref: src/test/resources/features/impact.feature
limits: Fictional dependencies only. No chat data, elapsed time calculations, bot execution or product trial.
---

# Trace Harbor Desk reply times

At Mission Control Scala revision `4a3fc0d`, the staged CLI completed
[both comparisons](../examples/harbor-desk.md#follow-the-links-yourself)
with network access and writes to the example blocked. Both used the
same local Harbor Desk workspace.

## Observed results

| Starting point | What could be affected |
| --- | --- |
| First reply time | First reply report and pilot review |
| First human reply time | Premium promise and pilot review |
| Bot | First reply time, first reply report and pilot review |
| Human agent | Both measures, the report, the promise and the pilot review |

The full Scala test run passed 49 tests. One of them ran six Cucumber
scenarios, two for Harbor Desk and four for Account. The local Laika
build included the dictionary and chat dependencies.

## Limits

The checks cover the declared paths. [Jo's wait](../journeys/harbor-desk.md)
is an illustration. These results say nothing about whether an actual
transfer preserves conversation history or a bot reduces waiting time.
