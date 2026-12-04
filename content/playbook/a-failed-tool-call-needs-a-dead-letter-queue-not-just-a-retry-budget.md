---
title: "A Failed Tool Call Needs a Dead Letter Queue, Not Just a Retry Budget"
date: "2026-12-04"
summary: "When retries exhaust, most agent pipelines surface a generic error and move on — the exact call that broke production disappears instead of becoming the eval case that would have caught it."
tags: ["agents", "reliability", "evals"]
status: draft
author: "Bharath"
---

## Retries end in a shrug

A tool call fails, your retry logic backs off three times, exhausts its budget, and surfaces a typed error to the agent: `ok: false, error_type: "upstream_failed"`. The agent apologizes to the user or tries a fallback path. From the system's perspective, the incident is over. It isn't — it just became invisible.

Nobody wrote down which tool, which arguments, which trace, or which upstream response caused the failure. If this is the third time this week an agent hit the same malformed field in the same customer's data, you have no way of knowing, because the only trace of the failure lived in a log line that scrolled past an hour later. You'll find out again the next time a user complains.

## Route exhausted failures to a queue, not just a response

The fix is a small addition to the retry wrapper you probably already have: when retries exhaust, write the full call to a durable store before returning the error to the agent.

```python
def with_retry(fn, call, max_attempts=3):
    delay = 1.0
    for attempt in range(max_attempts):
        result = fn(call)
        if result.get("ok"):
            return result
        if attempt < max_attempts - 1:
            time.sleep(delay)
            delay *= 2
    dead_letter_queue.put({
        "tool": call.tool_name,
        "args": call.args,
        "error": result["error_type"],
        "raw_response": result.get("raw"),
        "trace_id": call.trace_id,
    })
    return result
```

The agent gets the same typed error it always got — this doesn't change its behavior mid-run. What changes is that the failure now has a permanent address. A dashboard, a Slack alert on queue depth, a weekly review — doesn't matter which, as long as something reads it.

## The queue is an eval pipeline you didn't have to build

This is the part teams miss: a dead letter entry is a production input your system couldn't handle, with the exact arguments that broke it already captured. That's a better eval case than anything you'd write by hand, because you didn't have to imagine the failure — it happened. Pull a batch of DLQ entries weekly, replay the arguments against your tool in isolation, and you'll find the actual bug: a schema the upstream API changed, a field your validator never accounted for, an argument shape the model produces more often than you'd guessed.

Teams that skip the queue end up rediscovering the same failure mode from a support ticket, months after the first occurrence, with none of the original context. Teams with a queue turn every production failure into a regression test, which is the only way your eval suite tracks what your agent actually gets wrong instead of what you guessed it might get wrong when you wrote the suite.

## What not to put in it

Don't dead-letter semantic failures the agent can act on — `not_found`, `invalid_input` — those aren't incidents, they're normal tool results. Reserve the queue for failures that exhausted retries and still couldn't be reasoned about: the ones where the next useful step is a human reading the arguments, not the agent trying again.
