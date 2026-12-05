---
title: "A Date in Your System Prompt Is a Cache Miss You Scheduled"
date: "2026-12-05"
summary: "Prompt caching is keyed on exact prefix bytes, so the one line you added to give the model \"today's date\" quietly resets your entire cache every single day."
tags: ["agents", "caching", "cost"]
status: draft
author: "Bharath"
---

## The line that looked harmless

Someone adds `Current date: 2026-12-05` to the top of the system prompt so the model can reason about relative time — "what's the deadline three business days from now," "is this subscription still active." Reasonable request, one-line fix, ships same day.

Six weeks later someone's staring at a cost dashboard with a discontinuity every morning at midnight UTC: cache hit rate drops to near-zero, then climbs back over the day as traffic re-warms the cache, then drops again. Nobody connects it to the date line, because the date line hasn't changed — that's exactly the problem.

## Caching is a byte match, not a semantic one

Prompt caching keys off the exact prefix, byte for byte, up to the last breakpoint. It doesn't know the date is "just metadata" — it's part of the string. Change one character anywhere before a breakpoint and every cached token after that point becomes a fresh, full-price write.

```text
Day 1, 09:00 — "Current date: 2026-12-05" — cache MISS (first call), then HITs all day
Day 2, 00:00 — "Current date: 2026-12-06" — cache MISS, full prefix re-written
Day 2, 09:00–23:59 — HITs again, until the next rollover
```

That's a full cache write — priced higher than a normal input token — once per day, times however many distinct system-prompt variants you run (per tenant, per experiment arm, per locale). If you've also got an A/B test forking the prompt, or a per-tenant persona block, the date sits upstream of all of it in the prefix, so it invalidates everything downstream too.

It gets worse if anyone "improves" the field to include the time, not just the date. `Current date: 2026-12-05T09:14:03Z` turns a once-a-day miss into a miss on every single call, because no two requests share a prefix. The cache stops doing anything at all, silently, and the bill looks like the system just got slower for no reason anyone can find in the code.

## Move the dynamic part past the breakpoint

The fix isn't "don't tell the model the date" — it's "don't put the date before the cache breakpoint."

```python
messages = [
    {"role": "system", "content": [
        {"type": "text", "text": STATIC_INSTRUCTIONS, "cache_control": {"type": "ephemeral"}},
    ]},
    {"role": "user", "content": f"Current date: {today}\n\n{user_message}"},
]
```

Everything stable — persona, tool definitions, policy — stays in the cached block. The date rides in on the user turn, where it's expected to change every call anyway and costs nothing extra to not-cache. If the model needs the date for a tool call rather than for framing the conversation, an even cleaner option is a `get_current_date` tool call: the date never touches the prompt at all, it's a result the model fetches when the task actually needs it.

## Check for this before you optimize anything else

If your cache hit rate has a diurnal pattern that doesn't track your actual traffic shape, grep your system prompt for anything that changes on a clock: dates, "as of" timestamps, request IDs, session counters. Any of them sitting above your last breakpoint is doing the same thing — quietly discarding a cache you're still paying to maintain.
