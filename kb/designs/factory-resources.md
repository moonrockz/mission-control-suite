---
type: Design
title: Use the same output in different workspaces
description: Follow a promised output to verified bytes while keeping mutable compiler caches separate.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Use the same output in different workspaces

**Agreed direction.** A release task needs a directory of compiled files.
The developer may have it locally, another worker may hold it, or the
producer may still need to run. The consumer should ask for the same
logical output in each case.

## What a reference promises

| Concept | Example |
| --- | --- |
| Resource and logical identity | The server module's compiled classes for a selected variant |
| [Resource reference](https://moonrockz.github.io/mission-control#resource-reference) | The named output of that producer before any bytes exist |
| Location | A workspace path, cache entry or authorized remote object |
| Content identity | A digest of verified bytes or a manifest of directory entries |
| [Resource provider](https://moonrockz.github.io/mission-control#resource-provider) | A filesystem, Git reader, in-memory store, repository or remote worker |

The reference is immutable. A live path can change underneath it. Bind
reads to a [snapshot](snapshot-reuse.md) and record the resolved content
identity before using an observation as evidence. A reference grants no
access by itself.

## Materialize only when needed

```mermaid
flowchart LR
    R[Output reference] --> Q{Eligible verified copy?}
    Q -->|Yes| V[Use provider]
    Q -->|No| P[Plan producer or report gap]
    P -->|Successful output| V
    V -->|Path required| M[Materialize locally]
    V -->|Same worker| D[Consume in place]
```

A file set describes selection. A directory snapshot records what
matched, including relative paths and meaningful file properties.
Changing a glob, adding a matching file or moving a path can matter.
Compare a directory through stable, ordered Merkle entries. Avoid
absolute checkout paths in the fingerprint only for relocatable tasks.

A directory transformation such as adding a license to an archive can
produce a new description backed by existing content. A provider may
copy, overlay or defer the operation. [Mill](https://mill-build.org/) inspired
content-sensitive path references and [Dagger](https://docs.dagger.io/reference/api/container/)
inspired deferring materialization. Portability costs provider contract tests.

## Give existing compilers room to work

| Role | Write policy | Reuse boundary |
| --- | --- | --- |
| Input | Identified reads | Compare relevant content and metadata |
| Output | Producer writes to staging | Capture successful results and verify before consumption |
| Scratch | Private to an attempt | Discardable |
| Persistent tool cache | Tool-owned mutable writes | Separate namespace, ownership, sharing, concurrency and budget rules |

Let sbt, Moon and Zig manage their incremental internals. Record native
hits only when reported. Keep an action lookup by task fingerprint separate
from storage by content address. Do not admit mutable cache paths as
release artifacts. Prevent untrusted writers from seeding trusted caches.

Availability changes independently of identity. A declared output can
be unresolved. An identified object can be remote, locally materialized,
evicted or unavailable. Evicting one copy does not invalidate its history.

## First boundary

Start as an independently consumable mc-factory module. Demonstrate local
files, in-memory descriptions and an existing tool cache before extracting
a shared library. Additional providers might resolve toolchains, packages,
container images, RDF datasets, evidence or database snapshots. Define
equivalence separately for each. Remote storage remains optional.

Next, [decide who owns a copy](resource-bindings.md) and try
[case 10](../requirements/factory-tests.md).
