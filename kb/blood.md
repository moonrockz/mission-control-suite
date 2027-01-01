---
type: Workstream
title: Mission Control Blood
description: Deliver local Mission Control workflows through an independent native Blood CLI.
id: mission-control-blood
owner: Mission Control Blood maintainers
products:
  - /products/mission-control.md
---

# Mission Control Blood

The [Blood implementation](https://github.com/moonrockz/mission-control-blood)
contributes to [Mission Control](products/mission-control.md). Follow the
[Blood roadmap](blood-roadmap.md) for delivery order. The
[product roadmap](mission-control-roadmap.md) explains the decisions a
maintainer should be able to make.

Keep the built CLI usable offline with explicit local inputs. Use
[Moon-Lander Blood](https://github.com/moonrockz/moon-lander-blood) for
command hosting and diagnostics. Leave file access and output under the
application's control. Exercise the same cases with a local fixture and
with saved results from [auto-mate](products/software-factory.md) when available.
Running another Mission Control implementation or a service is optional.

Record the Blood revision, compiler and dependency pins, fixture revisions,
command, observed output and exit status with each result. Link a result to
the relevant product condition when it helps answer that question. The
Blood maintainers assess their implementation milestones. Suite maintainers
record the shared outcomes separately.
