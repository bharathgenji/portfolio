---
title: "An update tool that takes a list will erase the items your agent left out"
date: "2026-12-27"
summary: "Your agent meant to add one label, sent a list with one label, and the API did exactly what it was told: it deleted the rest."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

A ticket has the labels `billing`, `enterprise` and `escalated`. You ask the agent to mark it urgent. It calls `update_ticket(id, labels=["urgent"])`, gets a 200, and reports success. The ticket now has one label.

Nothing failed. Many update endpoints treat an array field as the new value, not as something to append. GitHub's issue update does this with `labels`, and JSON Merge Patch (RFC 7396) replaces arrays wholesale by definition. The same shape shows up in attendee lists, tags, permission groups and email recipients.

## Why the model gets it wrong

A parameter called `labels` on a tool called `update_ticket` reads two ways: "the labels to set" and "the labels to change". The user said "add urgent", and a one-item list looks like a faithful translation of that.

Telling the model to "include existing labels" in the description helps, but it leaves correctness resting on the model having read the ticket recently, copying every item, and nobody else editing it in between. A list it saw twenty turns ago, or one that came back truncated, will quietly drop entries.

## Expose the verbs, not the field

Don't hand the model a replace operation when it wants an add or a remove. Give it those:

```python
def edit_labels(ticket_id: str, add: list[str] = [], remove: list[str] = []):
    before = api.get_ticket(ticket_id).labels
    if add:
        api.add_labels(ticket_id, add)
    for name in set(remove) & set(before):
        api.remove_label(ticket_id, name)
    after = api.get_ticket(ticket_id).labels
    return {"before": before, "after": after}
```

Use the backend's native add and remove endpoints where they exist. If it only offers replace, do the read-merge-write inside the tool, so the existing list never passes through the model's context. That still races with other writers, so send a version or `If-Match` precondition if the API supports one, and retry on conflict.

If you truly need replace, make it a separate tool named `replace_all_labels`, and keep it out of the default toolset. The destructive behavior should be visible in the name.

## Return the diff

A bare `{"ok": true}` hides this bug from everyone. Returning `before` and `after` lets the model notice that two labels vanished, and gives you what you need to restore them from the trace.

You can also guard it in code: if a single call would remove more than it adds, or empty a non-empty list, reject it unless the removal was named explicitly.

## Test with a list that already has things in it

Most tool tests start from a fresh record, where replace and append produce identical results. Seed the fixture with three items, ask the agent to add a fourth, and assert on all four. Run it for every array field your tools can write. It's a cheap eval, and it checks the thing a success code never will: what happened to the data the agent didn't mention.
