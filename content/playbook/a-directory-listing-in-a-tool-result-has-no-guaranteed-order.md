---
title: "A Directory Listing in a Tool Result Has No Guaranteed Order"
date: "2026-12-19"
summary: "Your list_files tool returns whatever order the filesystem felt like, and that quietly breaks your cache, your evals, and your agent's habit of trusting the first match."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

## The order nobody specified

Most `list_files` tools are a thin wrapper over `os.listdir` or `readdir`. Neither promises an order. On ext4 you get hash order, on APFS you tend to get sorted, and on a container overlay filesystem you get whatever the layers produce. The same directory can list differently on your laptop, in CI, and in production, and sometimes differently between two calls on the same machine after a file is touched.

For a human with `ls`, this is invisible because `ls` sorts. For an agent, the raw order is part of the prompt.

## Three ways it hurts

**Cache misses.** Tool results land in the conversation, and anything after them in the prefix is only cacheable if those bytes repeat. A reshuffled listing on a retry or a resumed session means a different prefix and a full-price re-read.

**Flaky evals.** You replay a task and it fails one run in five. The model didn't get worse. In the failing runs, `config.prod.json` appeared before `config.json`, and the agent opened the first thing that looked right. If your eval harness runs on a different filesystem than production, you're testing a different prompt.

**Position bias you didn't choose.** Models lean on early items in a list. If order is arbitrary, you've handed an arbitrary file a head start. The same goes for search hits, MCP resource lists, and anything else a tool enumerates.

## Fix it in the tool, not the prompt

Sort deterministically before returning, with an explicit key and a tiebreaker:

```python
def list_files(path: str, limit: int = 200):
    entries = sorted(
        os.scandir(path),
        key=lambda e: (not e.is_dir(), e.name.casefold(), e.name),
    )
    shown = entries[:limit]
    return {
        "entries": [e.name + ("/" if e.is_dir() else "") for e in shown],
        "total": len(entries),
        "truncated": len(entries) > limit,
    }
```

Directories first, then case-folded name, then raw name so two names that differ only by case don't swap between runs. Do the sort before truncation, otherwise the entries you drop change from run to run. Report `total` and `truncated` so the model knows the list is partial and doesn't treat the first 200 as everything.

Pick an order that helps the task. Alphabetical is the safe default. If recency matters, sort by modified time descending, but add the name as a tiebreaker. Two files written in the same second will otherwise tie, and ties come back in filesystem order, which is the problem you started with.

## Audit every enumerating tool

Grep your tools for anything that returns a collection: file listings, glob results, database queries without `ORDER BY`, set-to-list conversions, search APIs with unstable ties. A SQL query with no `ORDER BY` has the same issue as `readdir`, because Postgres is free to return rows in any order and will change it after a vacuum.

Then add a test that shuffles the underlying data and asserts the tool's output is byte-identical. It takes ten lines, and it catches the nondeterminism before it shows up as an eval you can't reproduce.
