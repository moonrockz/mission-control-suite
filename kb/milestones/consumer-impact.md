---
type: Milestone
title: Find affected consumers across repositories
description: A maintainer can explain which consumers to investigate and what remains unknown.
id: consumer-impact
owner: Suite maintainers
workstream: /delivery.md
products:
  - /products/mission-control.md
status: draft
---

# Find affected consumers across repositories

**Proposed outcome.** Before changing a shared contract, a maintainer can
identify the consumers that deserve a compatibility check. Try a Moon-Lander
host update and repeat with a [Morphir reader](../mission-control-roadmap.md).

## Conditions

- From a review, find the requirement and the version of the dictionary entry it relied on. Publish a revised definition in a local copy. Show which consumers use each revision and keep the original review linked to the earlier meaning.
- Compare two proposed changes against the same named baseline, offline. Show a shared review and a check specific to one change.
- Follow each [predicted effect](../designs/impact.md) to its declared source, repository revision and responsible project. Distinguish the revision in use from an available upgrade.
- Give two unrelated contracts the same label. Their distinct identifiers keep their consumers separate. Removing a declaration removes its path and leaves compatibility unknown.
- Work with only the selected inputs. Preserve the original files and leave builds, issues and releases untouched.

## Evidence to collect

Record both revisions, the expected and observed paths and a source location
for each edge. Repeat with the edited declaration. Ask a maintainer to name
the next check and explain which consumer still lacks evidence.
