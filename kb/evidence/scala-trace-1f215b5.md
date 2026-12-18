---
type: Implementation evidence
title: Trace mapped requirements in Mission Control Scala
description: A packaged JVM query reproduced all 19 relationships in the two suite maps.
owner: Suite maintainers
revision: 1f215b54a09ae8f46122dc68de0887220fd9fa07
method: Local JVM build and read-only queries on macOS with network access blocked for the staged CLI.
evidence_ref: src/test/scala/moonrockz/missioncontrol/RequirementMapTest.scala
limits: Local Scala branch only. No scenario edits, test execution inferred from plans, owner acceptance or cross-runtime parser parity.
---

# Trace mapped requirements in Mission Control Scala

At the recorded Mission Control Scala revision, the staged CLI read the
[impact map](../requirements/requirement-impact-map.md) and the
[catalog map](../examples/relationships.md) directly from suite revision
`ccdcb0da100712b239710f0e462b3b39830f0fa8`. The build used
[RDF Scala b05a77b](https://github.com/moonrockz/rdf-scala/tree/b05a77bb90b78b30bc07c0e6b0bd6d7056b6a33e)
for datasets, queries and RDF4J conversion. The [earlier traversal](scala-sites-dac73ff.md)
used a hand-prepared fixture.

## What the query found

| Starting requirement | Reached through declared relationships | Evidence available |
| --- | --- | --- |
| impact-3 | impact-eng-3 and impact-eng-4 | Case 3 and Case 4 are planned. Neither has an observed outcome in the map. |
| catalog-1 | catalog-4 and the owner check | A claim points to the [local validation run](catalog-38c552d.md) at 38c552d. Its limits remain visible. |
| catalog-2 | Disconnected check | A plan without a claim that disconnected operation succeeded. |

The input digest was
`sha256:af911cbbba493a93d13c33dd95be17a258cf788bdf1f6f6e5918034d6a2c8be4`.
Nine queries shared it. Their paths reproduced all 19 map rows by source
identifier, predicate, target identifier and map file. The Account example
returned byte-identical comparison JSON to the previous Scala build.

## Repeat the local check

Use side-by-side checkouts at the recorded revisions. From Mission Control
Scala, run the build with Git, JDK 25 and sbt 2.1.2. The build needs access
to the source dependencies on first use.

```sh
sbt "testFull;stage;laikaSite"
```

Block network access and writes to the suite for the staged command.
Query each product requirement and the three catalog roots.

```sh
for id in impact-1 impact-2 impact-3 impact-4 impact-5 impact-6 catalog-1 catalog-2 catalog-5
do
  java -jar target/mission-control/mission-control.jar impact ../mission-control-suite "$id" --json
done
```

Compare the distinct steps in `reports[].dependents[].path` with both
tables. The original run used the macOS sandbox and compared file digests
under `kb/` and `.mission-control/` before and after. All digests matched.
The sandbox blocked network access. This check did not count attempted
requests.

The clean build passed 18 tests including a wrapper for two Account
scenarios. Those checks exercise the reader. The [seven product cases](../requirements/requirement-impact-tests.md)
and [owner decision](../milestones/requirement-impact.md) remain separate.
