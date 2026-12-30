---
title: "Offset Pagination Skips Rows When Your Agent Edits the List"
date: "2026-12-30"
summary: "Ask an agent to close every stale ticket and it can handle 60 of 100, see an empty page, and truthfully believe it finished."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

Give an agent `list_tickets(status="open", offset, limit)` and `close_ticket(id)`, then ask it to close every open ticket. There are 100, and it pages 20 at a time.

It reads offset 0 and closes all 20. Those rows no longer match the filter, so everything behind them shifts up. Offset 20 now starts at what was originally ticket 41. Tickets 21 through 40 slid into a page the agent has already passed.

It carries on. By offset 60 only 40 tickets remain open, so the page comes back empty. The agent reports that all open tickets are closed. It closed 60.

No call failed. Every page was correct at the moment it was served, which is why this gets past traces that only look for errors.

## It isn't only closing

Any write that changes membership or order in the list does this. Retagging items out of a filter skips rows. Sorting by `updated_at` while editing records reshuffles them, so some show up twice and others move behind your position. New items arriving at the top of a newest-first list push old ones into the next page, and the agent processes them again.

## Freeze the work list first

For bulk jobs, don't let discovery and mutation interleave. Have the harness collect every matching ID before the first write, then hand the agent that fixed list in batches.

```python
def snapshot_open_ids(db):
    rows = db.execute(
        "SELECT id FROM tickets WHERE status = 'open' ORDER BY id"
    )
    return [r[0] for r in rows]
```

Now "done" has a definition: every ID in the snapshot has an outcome, whether closed, skipped with a reason, or failed. Your code can check that without asking the model.

A snapshot can go stale, so make each write conditional. `close_ticket` should refuse a ticket that's no longer open and say why.

## If you must page live

Use keyset pagination on a key that never changes:

```sql
SELECT id, title FROM tickets
WHERE status = 'open' AND id > :after_id
ORDER BY id
LIMIT 20;
```

Closing earlier rows can't move later ones across the `id > :after_id` boundary. Keep `after_id` in the harness, behind something like a `next_batch()` tool, so the model never has to copy it correctly.

"Just keep requesting offset 0" works only if every item leaves the filter. The first ticket the agent decides to keep sits there forever, and twenty of them fill the page and stall the run.

## Verify against the source

Finish every bulk run with a fresh count from the system of record. A leftover isn't automatically a bug, since new tickets may have arrived, but each one should be explainable: created after the snapshot, deliberately skipped, or failed.

Then test it. Seed more items than fit on one page, run the agent, and assert on database state. A fixture with five tickets and a page size of 20 will pass forever.
