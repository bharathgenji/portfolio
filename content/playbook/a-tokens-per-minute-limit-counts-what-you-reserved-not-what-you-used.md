---
title: "A Tokens-Per-Minute Limit Counts What You Reserved, Not What You Used"
date: "2026-12-10"
summary: "Bumping max_tokens for safety margin doesn't cost you anything when the call finishes early — except it does, because the rate limiter charged you for the ceiling before generation ever started."
tags: ["agents", "cost", "infrastructure"]
status: draft
author: "Bharath"
---

## The throttling that didn't match the traffic

A team ran a tool-calling agent well under its provider's tokens-per-minute cap by every measurement they had — actual completions averaged 200-300 tokens, call volume was modest, and their dashboard showed headroom. They still got throttled, intermittently, at a fraction of the traffic that should have fit. The fix they'd shipped two weeks earlier was the cause: someone raised `max_tokens` from 1024 to 4096 on every call after a single agent run got cut off mid-tool-call, treating it as a free safety margin since the model usually stops well before the ceiling anyway.

It isn't free. A tokens-per-minute limiter can't know how long a completion will run before it runs — so it doesn't bill you after the fact for what you used, it reserves capacity up front for what you *could* use, then releases the difference once the real count comes back. Input tokens plus `max_tokens` is the number that hits the limiter at request time. A model that stops at 300 tokens refunds the other 3,796 — but only after the response finishes, and in the meantime that reservation sat against your quota for the full duration of the call. Quadrupling `max_tokens` quadrupled what every in-flight request reserved, with zero change to what any of them actually generated.

## Reservation, not accounting

```python
# what actually happened to the limit each call:
reserved_at_dispatch = input_tokens + max_tokens   # charged immediately
actual_usage         = input_tokens + output_tokens  # settled on completion
# the gap between them sits against your TPM cap for the call's full duration
```

This compounds exactly where agents are weakest: parallel tool-calling. Ten concurrent calls at `max_tokens=4096` reserve 40,960 tokens of ceiling the instant they're dispatched, even if nine of them finish at 300 tokens each. If your calls run long — extended thinking, large tool outputs — that reservation sits outstanding for seconds, not milliseconds, which is exactly the shape [[a-concurrency-limit-is-a-clock-not-a-counter]] describes for request caps. The token version of that problem is worse, because nothing on a typical dashboard separates "tokens reserved" from "tokens used" — you only see the aggregate, and the aggregate looks fine until it doesn't.

## Size the ceiling per call type, not per incident

Treat `max_tokens` as a cost parameter, not a buffer against bugs. Measure the real output distribution per call type — a classification call and a long-form drafting call have nothing in common — and set the ceiling at p99 of that distribution with modest headroom, not a single generous constant copied onto every call after one truncation scare. If you need a true safety margin for the rare long tail, catch `stop_reason: "max_tokens"` and retry with a higher cap instead of paying the reservation tax on every call, every time, for a case that fires once in a thousand runs.

Log reserved-vs-actual per call type for a week before you touch the number. The gap is capacity you're already paying for and not using — closing it buys you more real throughput than asking the provider for a bigger tier.
