---
type: Reference product
title: Which wait did the report measure?
description: Trace the two meanings of reply time in Harbor Desk with the Scala CLI.
owner: Suite maintainers
---

# Which wait did the report measure?

Start with [Jo's chat](../journeys/harbor-desk.md). Maya sees a fast
reply in the report and a missed promise in the same conversation.
Use Mission Control to see which definition each team relies on.

## Read the two clocks

Both start when the customer sends the opening message. A transfer leaves
the start time alone. An AI draft only the staff can see stops neither clock.

| Measure | What stops the clock? | Jo's example | Who uses it? |
| --- | --- | --- | --- |
| First reply time | A bot or person sends a reply | 8 seconds | Whoever prepares the first reply report |
| First human reply time | A person sends a reply, even if AI helped write it | 7 minutes | Whoever checks the Premium promise |

If nobody replies, the corresponding wait stays open. Once five minutes
pass without a human reply, the team has already missed the promise.

## Follow the links yourself

In a checkout of Mission Control Scala containing `examples/harbor-desk`,
run these commands from the repository root with JDK 25 and sbt 2.
The first build needs network access.

```sh
sbt stage
java -jar target/mission-control/mission-control.jar compare examples/harbor-desk 'First reply time' 'First human reply time'
java -jar target/mission-control/mission-control.jar compare examples/harbor-desk 'Bot' 'Human agent'
```

1. Find **Review the bot pilot** in both lists from the first command.
   Follow one path through the report and the other through the promise.
2. In the second comparison, look for the promise. Only **Human agent**
   reaches it. Changing what counts as a bot reply could change the report
   while leaving the promise untouched.

The sample dictionary gives Harbor Desk its own terms under
`https://moonrockz.github.io/examples/harbor-desk#`. The CLI follows
explicit dependencies in the sample. See the [local results](../evidence/scala-support-4a3fc0d.md)
for the exact revision and limits.

## Keep shared knowledge in its own repository

Check out Mission Control Suite beside Mission Control Scala. From the
Scala repository, keep Harbor Desk as the workspace and add the suite
folders for this query.

```sh
java -jar target/mission-control/mission-control.jar impact examples/harbor-desk impact-3 \
  --dictionary suite=../mission-control-suite/.mission-control/dictionary \
  --kb suite=../mission-control-suite/kb --json
```

Look for `sources/suite/kb/` in the result. The suite dictionary supplies
the relationships used by the requirement map. You can choose each folder
independently. Keep the name `suite` when moving the checkout so document
identifiers stay stable. [Check the results and limits](../evidence/scala-folders-855be0e.md).

## What would Maya need next?

Ask a customer to switch from the bot to a person. Can Sam see the missing
item and order number before replying? Compare the wait for a person
across all three options, including evenings. Ask customers whether their
problem was resolved.

These are questions for a future trial. The two CLI comparisons cannot
predict satisfaction or tell Maya whether customers will stay.
The [Account example](../journeys/requirement-impact.md) remains a separate
regression case for publishing rules and saved forecasts.
