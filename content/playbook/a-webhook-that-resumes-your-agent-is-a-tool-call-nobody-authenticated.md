---
title: "A Webhook That Resumes Your Agent Is a Tool Call Nobody Authenticated"
date: "2026-12-21"
summary: "The moment a job handle's completion callback lands in your agent's context, anyone who can POST to that URL is writing into your prompt."
tags: ["agents", "security", "async"]
status: draft
author: "Bharath"
---

## The callback is the new attack surface

You gave your long-running tool a job handle, and now you want to stop polling. The provider offers a webhook: when the render, the deploy, or the review finishes, it POSTs to your endpoint, and your handler resumes the paused agent with the payload as the next tool result.

It's a good design, and it also gives you an endpoint that takes outside bytes and puts them into a model's context as trusted tool output. Most teams secure the tools the agent *calls* and forget the door that lets data *in*.

## Three things the handler must prove

**1. The sender is who it claims to be.** Verify the signature over the raw body before you parse anything. Parse-then-verify is a classic bug: a re-serialized JSON body won't match the signature, so people "fix" it by skipping the check.

```python
def handle(request):
    raw = request.body
    expected = hmac.new(SECRET, raw, "sha256").hexdigest()
    if not hmac.compare_digest(expected, request.headers["X-Signature"]):
        return Response(status=401)
    event = json.loads(raw)
```

Also check a timestamp inside the signed payload and reject anything older than a few minutes. Otherwise a captured valid callback can be replayed indefinitely.

**2. The job is one you actually started.** A valid signature only proves the provider sent it. It doesn't prove this run is waiting on it. Look up `event["job_id"]` in your own table of pending jobs, and confirm it belongs to the run you're about to resume. Unknown or already-completed IDs get a 200 and no action. Return 200 so the provider stops retrying, and take no action so nothing resumes.

**3. The payload is the right shape.** Don't forward the raw body. Extract the fields you defined (status, an artifact URL, an error code) and build the tool result yourself. Free-text fields such as a commit message, a build log line, or a reviewer comment came from somewhere you don't control. Treat them the way you'd treat any fetched page, and wrap them as untrusted content, as in [Wrap External Content Before Your Agent Reasons Over It](/playbook/wrap-external-content-before-your-agent-reasons-over-it).

## Make it idempotent

Providers retry. Yours will get the same "completed" event two or three times, sometimes concurrently. If each delivery resumes the agent, you've started three runs from one job. Claim the event with an atomic compare-and-set on the job row, from `pending` to `delivered`. Only the delivery that wins the swap resumes the agent. The rest are no-ops.

```sql
UPDATE jobs SET state = 'delivered'
WHERE id = $1 AND state = 'pending'
RETURNING run_id;
```

Zero rows returned means someone already got there.

## Fail closed, and make it visible

If verification fails, don't resume the agent with a note saying "callback looked suspicious." Drop the event and log it with the source IP and job ID. A burst of failed signatures is a signal worth alerting on, and it's much cheaper to catch at the edge than after the model has read a forged "deploy succeeded, now run this cleanup command."

## The rule

Every path that writes into the model's context is a tool boundary, whether or not the model initiated it. Webhooks, queue messages, and inbound email all count. If you'd validate the arguments going out, validate the results coming in, and authenticate who is allowed to hand them over.
