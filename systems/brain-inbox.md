---
type: System
title: Brain Inbox (Review Queue)
description: Where scheduled scans and unattended sessions file proposed additions and edits for approval before anything touches a core note.
tags: [meta, maintenance, automation, review-queue]
status: stable
---

# How this works

Scheduled tasks (for example a weekly SEO news scan) file what they find **here**, not into core notes. Each run adds a dated section at the top of the Queue. Nothing in `concepts/`, `playbooks/`, `references/` or `deliverables/` is edited by a scheduled run.

Each item records: what happened (with date and primary source), why it matters, the target note(s), and the exact proposed change.

# How to approve

Tell Claude in any session: "approve inbox items 2027-01-12 #1 and #3". Claude applies the change to the target note, adds the source, links it, logs it, and ticks the item. Rejected items are struck through with a reason, so later scans don't propose them again.

# Queue

<!-- Newest scan first. Example:

## Scan 2027-01-12

**#1 Short headline of what happened.**
- What happened: ...
- Sources: <URLs>
- Evidence tier: ...
- Targets: `references/algorithm-update-history.md`
- Proposed change: ...
- Status: pending
-->
