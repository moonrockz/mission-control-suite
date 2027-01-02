---
type: Test Plan
title: Check recovery from a stuck instance
description: Exercise diagnosis and repair against older, newer, busy, silent and abandoned instances.
owner: Suite maintainers
status: draft
artifact_kind: https://moonrockz.github.io/standards/mission-control/artifacts#test-plan
environment: Two pinned builds of one Mission Control implementation, a disposable home folder with two instances and a way to keep one unit of work active.
---

# Check recovery from a stuck instance

**Planned verification.** Run these cases for each implementation against
the [product requirements](instance-recovery.md). Record both builds, the
instance names, the commands, the exit statuses and the structured results.
Take a checksum of every file in both instances before and after each case.

Skip cases 2 to 7 for an implementation with no service that outlives its
command, and record them as not applicable. Check a mismatch between a page
and its session separately when the two can come from different builds.

## Cases

1. **Diagnose a clean and an empty home.** Run the diagnosis with no instance, then with a healthy one. Expect no broken check and no changed or new file. Compare the text with the machine-readable result.
2. **Meet an older service.** Start the earlier build, then run an operation that it does not have and one whose reply the later build cannot read. Expect each failure to name the operation, both versions and a repair command. Run that command exactly as printed. Expect the service to stop and the original operation to work. Repeat with an earlier build that cannot report active work and expect the printed command to be the explicit stop, with its warning.
3. **Protect active work.** Repeat case 2 while work is active. Expect the repair to leave the service running and say why. Start work between the diagnosis and the stop and expect the same, including work that has been accepted but is still starting. Repeat with a long request that involves no agent. Leave a window open with nothing running and expect the repair to proceed.
4. **Meet a newer or unknown service.** Run the earlier build against the later service. Then use two builds with the same version and different source, a build with a higher number and a lower version, and a service that identifies itself as another implementation. Expect each to be described correctly and to keep running after a repair, including one with every available force option.
5. **Meet a silent service.** Hold the instance without answering. Expect a bounded wait, a broken check with manual guidance and no removed file.
6. **Remove only what was abandoned.** End a service abruptly and leave its runtime files. Damage a user data file. Expect the diagnosis to report both and change neither. Expect the repair to remove the runtime files only. Run it again and expect no further change. Make a start fail and expect its reason to be reported and kept.
7. **Leave the neighbor alone.** Keep a second instance running on another version throughout cases 2 to 6. Expect its process and files to be unchanged and its version to go unreported.
8. **Work offline.** Repeat cases 1, 2 and 6 with network access blocked. Expect the same results.

## Record the result

Keep separate observations for each interface. A repair that passes case 2
and fails case 3 is a failure, because it can lose work. Keep the
[coverage map](instance-recovery-map.md) separate from execution evidence.
