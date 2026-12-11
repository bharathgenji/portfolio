---
title: "Head-Only Truncation Cuts Off the Line That Says It Failed"
date: "2026-12-11"
summary: "Most tool output puts the verdict at the end, and most truncation keeps only the beginning — so your agent reads 8,000 characters of progress and never sees the exit code."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

## The green build that wasn't

A coding agent ran `npm test` through a shell tool and reported the suite passing. It wasn't. Forty files of test output had streamed by, the tool wrapper kept the first 8,000 characters, and the 11 failures, the summary line, and the non-zero exit code all lived past character 30,000. What the model saw was a long, healthy-looking run of `PASS` lines ending in a truncation marker. It did what any reasonable reader does with a transcript that shows no failures: it concluded there were none.

The truncation marker was there. It didn't help, because "output was cut" doesn't tell the model that the part you cut is the part that matters.

## Where the signal lives

Output from commands, builds, test runners, migrations, and log queries is front-loaded with noise and back-loaded with meaning. Progress lines, per-file results, and warnings come first. The summary, the stack trace's root cause, and the exit status come last. A head-only cap, which is what `result[:N]` gives you, keeps the lowest-value bytes and discards the highest-value ones. The bigger the output, the worse the trade, so it fails on exactly the runs where something went wrong.

## Keep both ends, and promote the status

Truncate from the middle, and don't leave the verdict inside the text you might cut. Pull structured facts out before you touch the string:

```python
def shape_result(proc, head=3_000, tail=5_000):
    out = proc.stdout + proc.stderr
    cut = max(0, len(out) - head - tail)
    body = out if not cut else (
        out[:head] + f"\n[... {cut:,} chars omitted from the middle ...]\n" + out[-tail:]
    )
    return {
        "exit_code": proc.returncode,
        "truncated": bool(cut),
        "output": body,
    }
```

Three choices are doing the work here:

- **`exit_code` is a field, not a line of text.** It can never be truncated away, and the model reads it as a fact instead of hunting for it.
- **The tail gets more budget than the head.** Roughly 40/60 works for most CLI tools. For test runners, I'd go further and run the framework's machine-readable reporter, then return failures only.
- **The marker says what was omitted and where.** "Middle omitted" tells the model the start and end are intact. A bare "truncated" invites it to assume the worst or the best, and it picks the best.

## Tell the model what a clean run looks like

Add one line to the tool description: *"`exit_code` 0 means success. If `truncated` is true, do not infer success from the absence of errors in `output`."* Models lean toward the optimistic reading of silence, and a rule written down beats a disposition you hope for.

## Test it with a planted failure

Add an eval case where a command prints 50,000 characters and fails on the last line. Run it against your current wrapper. If the agent reports success, you have the bug, and it's probably live in production on every long run that goes wrong.

The general rule: before you decide what to drop, ask where in the output the decision-relevant bytes live. For logs that's the end. For file listings it's often the beginning. A single `[:N]` applied to every tool encodes a guess about all of them.
