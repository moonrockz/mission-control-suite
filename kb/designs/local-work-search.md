---
type: Design
title: Find a work item and the knowledge behind it
description: Follow a support issue across a board, a shared dictionary and a product requirement.
owner: Suite maintainers
artifact_kind: https://mission-control.local/ns/artifact-kind#design
---

# Find a work item and the knowledge behind it

**Product direction.** Track work in Mission Control. Let people find a
work item alongside the documents, concepts and evidence that explain it.
The journey and storage choices below are proposals for both implementations.

## Does someone already own this problem?

In [Harbor Desk](../journeys/harbor-desk.md), a bot replies immediately
but Jo waits seven minutes for a person. Maya searches for **first human reply**
before opening another issue.

1. **Find the work.** Show an existing item about the Premium report, its
   owner and current stage. Open it from search or the board using the same ID.
2. **Check the promise.** Follow the item's explicit link to the requirement
   in the product repository and the definition in the shared dictionary.
   Show the source and revision. Mark text matches separately from linked facts.
3. **Follow up.** A contributor attaches a failing check. Keep its run and
   outcome distinct from the item. A later pass supplies evidence. The
   workflow determines who may close the item.

**Agreed direction.** If Maya finds no existing item, she can start locally
with just a title. Give the item a stable identity and keep its history
when she later links an external issue or [adds a specification](lifecycle.md#choose-how-to-describe-the-work).
The [existing Plan board](plan-board.md) is one view over the work.
A matching title alone cannot establish shared identity.

**Proposed check.** Create the item offline, link the shared requirement,
then attach a framework change. Search by title and by the original ID.
Both searches should lead to the same item. If the framework checkout goes
offline, keep the item usable and mark the linked source unavailable.

**Proposed check for [overlays](foundations.md#how-can-a-team-add-context-to-a-read-only-source).**
Search for a report ID that Maya added to a tracked Bug. Show where
the match came from. Revoke access to the addition and repeat the search.
Its text, links and match count should disappear. Maya can still find
the Bug by title if she retains access to the original issue.

## What can we reuse?

| Reference | Observed behavior or design evidence |
| --- | --- |
| [OpenBoard storage](https://github.com/igorsyrbu/openboard/blob/7d1d3b1a04468000fb38454bdf042a5cc9361778/core/src/db.rs#L66-L70) and [search](https://github.com/igorsyrbu/openboard/blob/7d1d3b1a04468000fb38454bdf042a5cc9361778/core/src/search.rs#L44-L65) | SQLite uses write-ahead logging (WAL). Search refreshes an in-memory index after local or external writes. |
| [MoonBit work items](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/.mission-control/dictionary/delivery-model.ttl#L130-L133) and [tracked issues](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/docs/guides/track-github-issues.md) | The delivery vocabulary distinguishes a work item from a run. A contributor can track a GitHub issue locally. |
| [MoonBit workflow reports](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/pkgs/server/workflow_ledger_index_native.mbt#L1-L32) and [search providers](https://github.com/moonrockz/mission-control/blob/a015fac2f6c16783c28228e313d78d1080a57e0c/pkgs/knowledge/README.md#L168-L171) | Native reports use a rebuildable SQLite index. Knowledge search has a separate in-memory BM25 provider. |
| [Scala live workspace design](https://github.com/moonrockz/mission-control-scala/blob/ed19eeb54b708c161271207425a11f81bfd3a1a7/docs/live-workspaces.md) | Proposes observing named sources, checking content after changes and showing stale results explicitly. |

## Try the smallest useful search

Start with one shared dictionary, a product checkout and a tracked item.
Use the same queries on both implementations. Find an exact item ID, a
term with two meanings and a phrase in a requirement. Follow links by
identity. Check the user's access before showing text, counts or links.

**Storage option.** Keep documents, RDF and authorized event histories
as the sources of record. Compare the in-memory search with a disposable
local [SQLite FTS5](https://sqlite.org/fts5.html) index for text and
ordinary tables for identifiers, metadata and typed links.
[WAL](https://sqlite.org/wal.html) allows readers during refresh with
one writer at a time. Keep the database on the host outside checkouts.
The WAL is internal to SQLite. Domain history must survive deleting the index.

Publish refreshed rows and their source revisions together. Recheck files
after a watcher gap. Test an interrupted refresh, a changed term in a second
worktree, a removed source and revoked access. Never expose a stale result
after permission is lost.

Compare time to first result, repeated query latency, time from edit to
visible update, memory and disk usage. Require correct visibility and
source links before choosing a backend. Keep auto-mate optional for search.
