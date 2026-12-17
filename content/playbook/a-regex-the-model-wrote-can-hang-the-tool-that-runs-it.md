---
title: "A regex the model wrote can hang the tool that runs it"
date: "2026-12-17"
summary: "Your grep tool takes a pattern from a model that has never heard of catastrophic backtracking, and one nested quantifier can pin a core for minutes."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

Most agents ship with a search tool: `grep_files(pattern, path)`. The pattern is a regex, because regex is what the model knows best. The tool runs it with the language's built-in engine. It works for months. Then one day a run stalls at 100% CPU and your timeout is the only thing that saves you.

## What happened

The model wrote something like `(\w+\s*)+$` to find lines ending in a word sequence. In a backtracking engine (Python `re`, JavaScript, Java, PCRE), a nested quantifier on input that almost matches takes exponential time. A 40-character line is enough. The model wasn't being malicious. It was being fluent, and fluent regex is full of `(a+)+`, `(.*)*` and `(x|x?)+`.

The usual defenses don't help here:

- **A tool timeout** fires, but only after the stall. In Python the regex holds the GIL, so your timeout thread may not get to run until the match finishes.
- **Validating the schema** passes, because the pattern is a perfectly valid string.
- **Asking the model to write safe regex** works until it doesn't. A prompt is a preference, not a guarantee.

## Fix the engine, not the model

Use a linear-time engine for anything a model can influence. RE2 and Rust's `regex` crate don't support backreferences or lookaround, and in exchange they can't backtrack. ripgrep uses the Rust engine by default, which is one more reason to wrap `rg` instead of writing your own grep.

```python
import re2  # google-re2 bindings

def grep_files(pattern: str, text: str) -> list[str]:
    try:
        rx = re2.compile(pattern, max_mem=8 << 20)
    except re2.error as e:
        # Say what is unsupported so the model can rewrite it.
        return [f"error: pattern rejected ({e}). Lookaround and backreferences are not supported."]
    return [line for line in text.splitlines() if rx.search(line)]
```

The error message matters. Models will happily try lookahead if you don't tell them it's off the table. Give them one sentence and they'll rewrite the pattern on the next turn. That is the [return-errors-to-the-agent](/playbook/return-errors-to-your-agent-dont-throw-them) pattern applied to a new failure.

## If you can't swap engines

Run the match in a subprocess with a hard wall-clock kill, not a thread. Threads can't be interrupted out of a C-level regex loop. A process can be killed. Also cap input line length before matching (4,000 characters is plenty for source code), because backtracking cost grows with input size.

Treat a timeout as a result, not a crash. Return "pattern took too long, try a simpler or more anchored one" and let the model adjust.

## The general rule

Anything the model writes that gets *interpreted* is a small program: SQL, regex, glob, jq filters, cron expressions. Each one has a worst-case cost the model can't see. Before you expose one as a tool argument, ask what the worst input does, and pick an engine where the answer is "slow, but bounded."

I found this one the hard way, from an on-call alert that said "worker unresponsive" and a trace that showed one tool call, 11 minutes long, for a search that should have taken 20 milliseconds.
