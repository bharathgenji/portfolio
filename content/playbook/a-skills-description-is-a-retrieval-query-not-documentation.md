---
title: "A Skill's Description Is a Retrieval Query, Not Documentation"
date: "2026-12-09"
summary: "The orchestrator never reads your skill's instructions until it already decided to invoke it — and that decision runs on a one-line description written like a feature list instead of a matching rule."
tags: ["agents", "tool-design", "orchestration"]
status: draft
author: "Bharath"
---

## The skill that never fired

A team building an internal agent added a skill for formatting commit messages to their house style — conventional-commits prefix, imperative mood, a body wrapped at 72 characters. The instructions were solid: examples, edge cases, a checklist. The description read: `"Formats commit messages according to house style."` Users kept typing things like "clean up this commit message" and "can you make this follow our convention" and the agent just... wrote a commit message. No crash, no wrong tool call, no error to grep for. It never invoked the skill at all — it had the general knowledge to produce something plausible without it, so nothing looked broken. The skill existed, worked when tested directly, and sat unused in production for weeks.

## Two different things read two different parts of a skill

A skill has two layers, and they're consumed at two different times by two different mechanisms. The body — instructions, examples, checklists — only enters context *after* the skill has been selected. Before that point, the orchestrator sees exactly one thing: the name and the one-line description, sitting in a list alongside every other skill's name and description. Deciding whether to invoke a skill is itself an LLM inference, run over that short list, matching the user's actual phrasing against your description. If the match fails, nothing downstream ever gets a chance to matter — the carefully written body is unreachable, and the failure mode is silence, not error.

This is a different decision point than a tool call. By the time a model is choosing among tools, it has already committed to acting within a turn. Skill selection happens earlier — it's the decision of whether to enter a specialized flow *at all*, made from a description that has to do double duty as both a summary and a matching rule.

## Write it as trigger phrasing, not a feature summary

"Formats commit messages according to house style" describes what the skill *does*. It doesn't help the matcher connect "clean up this commit message" to it, because none of those words overlap. Write the description the way you'd write a retrieval query — anchored to how users actually phrase the request, not to the feature's internal name for itself:

```
description: >
  Use when the user asks to write, clean up, or reformat a commit
  message, or asks what the commit message convention is. Triggers
  include "clean up this commit", "fix my commit message",
  "what's our commit format". Covers conventional-commits style,
  imperative mood, 72-char body wrap.
```

Notice this reads like the TRIGGER blocks you'll find on well-built production skills — explicit trigger phrases, explicit scope, sometimes an explicit skip condition for when a similarly-worded request belongs to a different tool entirely. That's not decoration. It's the only part of the skill that a retrieval decision ever actually sees.

## Test the match, not just the logic

Running `/your-skill` by hand and confirming the output is correct tells you the body works. It tells you nothing about whether the match fires on the phrasing real users produce. Test skill triggering the same way you'd test tool routing on two overlapping tools: collect the actual phrasings users send, run them through the agent without invoking the skill explicitly, and check which ones never reach it. A skill that's perfect once selected and never gets selected has the same production impact as a skill that doesn't exist.
