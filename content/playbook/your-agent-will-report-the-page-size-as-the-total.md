---
title: "Your agent will report the page size as the total"
date: "2026-12-28"
summary: "Ask how many open bugs there are, hand back a bare array of 30, and your agent will tell you there are 30."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

Someone asks, "How many open bugs do we have?" The agent calls `list_issues(state="open", label="bug")`, gets 30 items back, counts them and answers "30". The real number is 212. GitHub's REST API returns 30 items per page by default and signals that there are more in a `Link` response header. If your tool wrapper returns only the parsed body, that signal is gone before the model sees anything.

Nothing errors. The answer is a plausible number, and it flows into whatever comes next: a status report, a triage plan, a decision that the backlog is under control.

## A bare array claims to be everything

To a model, a JSON array with no surrounding metadata reads as the result of the query. Nothing in it says "first page". The same trap catches "none of these are assigned to Priya", "the oldest one is from March" and "I've updated all of them". Each is a statement about the whole set, made from a slice of it.

A prompt line such as "remember that results may be paginated" asks the model to suspect something it has no evidence for. Put the evidence in the result.

## Say how complete the result is

Make every list tool return an envelope:

```python
def list_issues(query: str, limit: int = 30):
    page = api.search(query, limit=limit)
    return {
        "items": page.items,
        "returned": len(page.items),
        "total": page.total,  # None if the backend can't say
        "complete": not page.has_more,
    }
```

Keep `complete` as an explicit boolean. A missing cursor is easy to overlook, while `"complete": false` sitting next to the data is hard to misread.

Don't invent a total. If the backend only tells you there's another page, return `"total": null` and let the agent say "at least 30". Check what the backend's total means, too. Some search engines cap it or estimate it: Elasticsearch stops counting exactly at 10,000 by default and reports the relation as `gte`. Pass that qualifier through.

## Give counting its own path

Returning the total fixes "how many". It doesn't fix "how many per assignee", and paging 212 issues into context so the model can tally them is slow, expensive and error-prone.

Offer a `count_issues(query, group_by=None)` tool that aggregates in code. For bulk work, let the agent pass the query to the tool and have the tool iterate over every page itself. The model decides what should happen to the set; code makes sure the set is the whole one.

## Test with more than one page

Fixtures with five records never paginate, so this bug passes every eval built on them. Seed more than two pages, then ask three things: how many there are, a question whose answer is only on the last page, and a request to act on all of them. Grade the first two against the database and the third by checking which records changed.

If your agent says "there are 30" and 30 is also your default page size, treat that as a bug until you've proved otherwise.
