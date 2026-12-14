---
title: "An example value in a parameter description becomes the default"
date: "2026-12-14"
summary: "You wrote 'e.g. us-east-1' to be helpful, and now 80% of your tool calls target us-east-1."
tags: ["agents", "tool-calling", "prompting"]
status: draft
author: "Bharath"
---

Parameter descriptions are where we get generous with examples. `"region": "AWS region, e.g. us-east-1"`. It reads as documentation. To the model, it's a strong prior.

## What actually happens

Models treat the example in a description as the most likely value, because in the training distribution, text that follows "e.g." is usually the canonical case. When the user's request leaves the parameter ambiguous, the model doesn't reason about what's right. It copies what you showed it.

I noticed this on a deployment-status tool. The description said `"environment": "Target environment, e.g. staging"`. Over a week of traces, `staging` showed up in roughly four of five calls, including several where the user had said "check prod" in an earlier turn and the model carried on anyway. Nobody had told it to default to staging. We had just shown it one word.

The failure is quiet. The call is valid, the schema passes, the tool returns a clean result. It's just the wrong result, for the wrong target.

## How to find it

Pull your tool-call logs and count the values for each string parameter. If one value appears far more than your real traffic would predict, grep your descriptions for it. The match is usually an `e.g.` or a sample in the schema's `examples` field.

Do the same for numeric limits. `"limit": "Max results, e.g. 10"` will give you 10 forever, regardless of what the task needs.

## Fixes, in order of preference

**1. Remove the example and constrain the type.** If the valid set is small, use an `enum`. The model then picks from the real options based on context instead of echoing a sample.

**2. If you need an example, make it obviously fake.** Use a placeholder that can't be mistaken for a real value:

```json
"environment": {
  "type": "string",
  "enum": ["staging", "production", "dev"],
  "description": "Environment named by the user. If the user hasn't said which, ask instead of guessing."
}
```

**3. Describe the format, not an instance.** "Lowercase AWS region identifier" carries the shape without handing over a value. For dates, "ISO 8601 date" beats `2026-05-31`, because a literal date in a description will get copied straight into calls.

**4. Make ambiguity an explicit path.** The best fix is telling the model what to do when it doesn't know. A parameter with no safe default should be required, with a description that says to ask the user. Otherwise the example fills the vacuum.

## Rotate, don't remove, when you can't remove

Sometimes an example genuinely helps, such as a query syntax the model has never seen. Then show two or three that differ along every axis that matters: different values, different lengths, different structure. A single example is a template. Three varied examples read as a pattern. Check that the real distribution isn't collapsing onto any one of them.

## Add it to your evals

Write test cases where the correct value is explicitly *not* the example. If your description says `e.g. staging`, one case should say "check production" and assert that the call carries `production`. It takes a minute to write, and it catches the bug the next time someone adds a friendly `e.g.` to a description.

Treat every concrete value in a tool definition as an instruction. The model does.
