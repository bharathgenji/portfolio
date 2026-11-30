---
title: "An MCP Resource List Is a Snapshot, Not a Subscription"
date: "2026-11-30"
summary: "Call resources/list once at session start and your agent will keep working off a catalog that stopped being true an hour ago."
tags: ["agents", "mcp", "tool-design"]
status: draft
author: "Bharath"
---

A support agent wired to an MCP server for a ticketing system calls `resources/list` when the session opens, builds its working set of available resources from the response, and never calls it again. Two hours later a teammate files a new report template on that server. The agent never sees it — not as an error, just as an option that quietly doesn't exist for the rest of the conversation. Nobody notices until someone asks the agent to use a resource that's been live for an hour and it has no idea what they're talking about.

## Two different staleness problems

MCP resources decay in two separate ways, and clients tend to handle neither:

**The list itself changes.** Resources get added or removed — a new file lands in a watched directory, a database schema gains a table, a report template gets filed. A server that supports this advertises `listChanged: true` in its `resources` capability and sends a `notifications/resources/list_changed` message when membership changes. If your client fetched the list once and cached it, that notification goes nowhere unless something is listening for it.

**A resource's content changes underneath an existing read.** This is the `subscribe` capability — your client calls `resources/subscribe` for a specific URI, and the server pushes `notifications/resources/updated` when that resource's content changes. This is distinct from list membership; a resource can stay in the list while its content silently drifts.

## Check the capability before you assume either behavior

```python
caps = session.server_capabilities.get("resources", {})

if caps.get("listChanged"):
    session.on_notification(
        "notifications/resources/list_changed",
        lambda _: refresh_resource_list(session),
    )

if caps.get("subscribe"):
    for uri in resources_the_agent_is_actively_using:
        session.subscribe(uri)
```

Most client SDKs expose both capability flags, but nothing forces you to read them. Skip this check and you get a client that silently behaves as if neither capability exists — no error, no warning, just a resource catalog and a set of resource reads that are both correct only at the instant the session started.

## What to do when a server doesn't support either

Plenty of MCP servers never set `listChanged` or `subscribe` — they're static by design, or the author didn't implement it. In that case, don't trust a session-start snapshot for anything long-lived. Re-list on a cadence that matches how fast the underlying data actually moves, or re-list reactively: if a `resources/read` call 404s on a URI you got from a list call, that's not just a bad call to retry — it's a signal the list itself is stale, and the right response is to re-fetch the list before retrying the read, not after.

The failure mode here doesn't look like a bug. It looks like the agent being wrong about something that was true five minutes ago. That's a harder thing to debug than a stack trace, because nothing in your logs says "stale" — it just says the agent didn't know.
