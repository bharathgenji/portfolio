---
title: "\"Tomorrow\" in a Tool Argument Is Whose Tomorrow?"
date: "2026-12-15"
summary: "Giving the model today's date isn't enough: without the user's timezone, every \"tomorrow at 9\" it turns into a timestamp is wrong for someone."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

## The bug that only shows up after 5 p.m.

A scheduling agent has a `create_reminder(when)` tool. The user says "remind me tomorrow at 9." The model emits `2026-12-16T09:00:00Z`. The reminder fires at 9:00 UTC, which is 1:00 a.m. for a user in San Francisco and 2:30 p.m. for a user in Mumbai.

Your tests passed because they ran on a laptop in UTC. Production fails quietly, because the argument is valid ISO 8601 and nothing throws. The user just misses the reminder.

## Why handing over the date doesn't fix it

The usual fix is to tell the model today's date. That's necessary, but it's only half the information. "Tomorrow" depends on three things:

- the current instant
- the user's timezone
- the user's local day boundary

At 11 p.m. in Los Angeles it's already the next day in UTC. If you give the model the UTC date, "tomorrow" is off by a full day for every user west of Greenwich in the evening. These are the same users who set reminders before bed.

Models also don't reliably do offset math in their heads, especially across DST transitions. Don't ask them to.

## Make the model say the local time, and let code do the conversion

Split the responsibility. The model's job is understanding intent. Your job is the arithmetic.

```python
create_reminder = {
    "name": "create_reminder",
    "description": (
        "Schedule a reminder. Pass LOCAL wall-clock time in the user's "
        "timezone, with no offset. Example: '2026-12-16T09:00:00'."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "local_time": {"type": "string", "pattern": r"^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}$"},
        },
        "required": ["local_time"],
        "additionalProperties": False,
    },
}

def handle(args, user):
    local = datetime.fromisoformat(args["local_time"]).replace(tzinfo=ZoneInfo(user.tz))
    return schedule(local.astimezone(UTC))
```

The pattern rejects any string with an offset or a `Z`. That closes the loophole where the model decides to be helpful and converts anyway. The IANA zone name (`America/Los_Angeles`, not `PST`) lives in your user record, so `zoneinfo` handles DST for you.

## Tell the model the context it needs, in the user turn

Put the local date, weekday and zone in the final user message, not the cached system prompt:

```text
User's local time: Tuesday 2026-12-15 22:40 (America/Los_Angeles)
```

The weekday matters. "Next Friday" is a common failure, and a model asked to work out the day of the week from a bare date will sometimes be wrong. Giving it the weekday removes the guess. Keeping this line out of the system prompt avoids the cache problem it would otherwise cause.

## Reject, don't repair, ambiguous results

Two local times are ambiguous or impossible: 2:30 a.m. on a spring-forward night doesn't exist, and 1:30 a.m. on a fall-back night happens twice. Have your handler return an error naming the problem and asking the model to confirm with the user. Don't pick one silently.

## Test it from the wrong side of the date line

Add eval cases with a user at UTC-8 at 10 p.m., one at UTC+5:30 just after midnight, and one on a DST changeover. If your suite only has UTC users, you're testing the one timezone where this bug can't happen.
