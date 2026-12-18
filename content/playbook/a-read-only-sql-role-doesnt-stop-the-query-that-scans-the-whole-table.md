---
title: "A read-only SQL role doesn't stop the query that scans the whole table"
date: "2026-12-18"
summary: "You locked the agent's database user to SELECT and felt safe, then it cross-joined two big tables and took your analytics replica down for everyone."
tags: ["agents", "tools", "databases"]
status: draft
author: "Bharath"
---

The standard advice for a text-to-SQL tool is correct as far as it goes: give the agent a read-only role, point it at a replica, and never let it near `DROP`. Do all of that. But read-only answers the question "can it change data?" The question that pages you at 2 a.m. is "can it hurt the database?" Those are different questions.

## What read-only doesn't cover

A `SELECT` can still:

- **Cross join by accident.** The model forgets an `ON` clause, or joins on a column that isn't selective. Ten million rows times ten million rows is not a result set, it's an outage.
- **Scan instead of seek.** It filters on `LOWER(email)` or a `LIKE '%foo%'`, which skips your index. Fine on the 5,000-row dev table it saw in the schema sample. Not fine in production.
- **Return the whole table.** No `LIMIT`, so the tool serializes four million rows into a string and your worker runs out of memory before the model sees a byte.
- **Sort a huge set.** `ORDER BY` on an unindexed column spills to disk and holds a connection for minutes.

The model has no cost model for any of this. It sees column names, not row counts or index definitions.

## Enforce limits where the database can see them

Put the guardrails in the session, not the prompt:

```sql
-- Run on every connection the agent tool opens
SET statement_timeout = '5s';
SET idle_in_transaction_session_timeout = '10s';
SET default_transaction_read_only = on;
SET work_mem = '16MB';
```

Then wrap the tool, not the query:

1. **Fetch with a cursor and stop at N rows.** Read 200 and close. Don't append `LIMIT` by string-munging; you will get it wrong with CTEs and unions.
2. **Run `EXPLAIN` (no `ANALYZE`) first** and reject plans whose estimated cost or row count exceeds a threshold. Estimates are rough, but a plan estimating 10^12 rows is never right.
3. **Give the agent its own connection pool** with a small max size. One runaway query should starve the agent, not the dashboards.

## Make the rejection useful

A timeout is a result, not a crash. Return something the model can act on:

```json
{
  "error": "query_too_expensive",
  "detail": "Estimated 2.1e9 rows. Add a filter on created_at or join on order_id.",
  "hint": "orders is indexed on (customer_id, created_at)."
}
```

That hint is worth more than any amount of schema documentation in the system prompt, because it arrives at the moment the model needs it. Include indexed columns in the schema you expose, and the first-draft queries get better too.

## The trade-off

Tight limits will occasionally block a legitimate query, and some analyst-style questions really do need a full scan. Don't loosen the global limit for that. Give those a separate, explicit tool (a job that runs async against a warehouse) so that the cheap path stays cheap and the expensive path is a deliberate choice.

## The rule

Permissions bound what an agent can *change*. Resource limits bound what it can *consume*. A text-to-SQL tool needs both, and only the second one is usually missing. If the only thing between your agent and a bad query is the model's good judgment, you don't have a guardrail, you have a hope.
