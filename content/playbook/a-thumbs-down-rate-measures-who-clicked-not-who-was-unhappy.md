---
title: "A Thumbs-Down Rate Measures Who Clicked, Not Who Was Unhappy"
date: "2026-12-01"
summary: "You shipped a prompt change, thumbs-down dropped 40%, and the agent got worse — the button measures who bothered to react, not who got a good answer."
tags: ["agents", "evals", "reliability"]
status: draft
author: "Bharath"
---

## The metric that improved while the product didn't

A team rolled out a system prompt change aimed at making their support agent more decisive. Thumbs-down rate dropped nearly 40% in the first week — a clean win by the only production quality signal they had. Two weeks later, resolution time on the same ticket category was up, and a manual read of fifty transcripts showed the agent hedging constantly, punting to "a specialist will follow up" instead of just answering. The agent had gotten less useful and the feedback button said otherwise.

What happened: the new prompt made the agent apologize more and commit to less. Users who get a wishy-washy non-answer rarely feel strongly enough to click anything — no clear wrong answer to react to, just vague dissatisfaction they shrug off. Users who get a confident wrong answer click thumbs-down immediately, because confidence plus wrongness is exactly what triggers a reaction. The button didn't get better. It got quieter, because the failure mode changed shape from "obviously wrong" to "obviously unhelpful," and only one of those generates a click.

## Explicit feedback is a convenience sample

Thumbs-up/down isn't a random sample of your traffic — it's whichever users were moved enough to act, which correlates with the intensity of their reaction, not the quality of the response. Satisfied-but-unremarkable interactions almost never get a click either way. That means your feedback rate is really measuring *variance in how strongly people feel*, and treating it as a stand-in for average quality will reward anything that flattens reactions, including both genuine improvements and generic hedging that gives nobody a reason to complain.

It's the same failure shape as [[an-llm-judge-picks-the-first-option-more-than-the-better-one]]: a number that moves in response to something real, just not the thing you think you're measuring.

## Sample the silent majority, not just the clickers

Pull a fixed-size random sample from *all* conversations, independent of whether feedback was given, and run it through the same review process you'd apply to clicked ones:

```python
def build_eval_sample(conversations, n=50):
    # stratify, don't filter — clicked feedback is a triage
    # signal, not the population you're scoring
    clicked = [c for c in conversations if c.feedback is not None]
    unclicked = [c for c in conversations if c.feedback is None]

    sample = random.sample(clicked, min(n // 2, len(clicked)))
    sample += random.sample(unclicked, min(n // 2, len(unclicked)))
    return sample
```

Score that sample against a rubric ([[start-with-twenty-evals]]), with a judge that didn't produce the output ([[dont-let-the-model-grade-its-own-homework]]). Track the two numbers separately — thumbs-down rate as a triage tool for finding specific bad transcripts fast, rubric score on the random sample as the actual quality metric you report and gate releases on.

## What to watch

If a release changes thumbs-down rate without moving the random-sample rubric score, don't trust the button — go read transcripts from the quiet middle, the ones nobody clicked on either way. That's where a prompt change that trades obvious failures for quiet ones will always hide first.
