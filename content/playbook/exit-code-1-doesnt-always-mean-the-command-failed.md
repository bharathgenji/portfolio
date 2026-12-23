---
title: "Exit code 1 doesn't always mean the command failed"
date: "2026-12-23"
summary: "Your shell tool flags an empty grep as an error and a crashed test run as a success, and your agent believes both."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

Most shell tools have a line like `is_error = proc.returncode != 0`. It looks obviously correct. It's wrong in both directions, and the model acts on whatever you tell it.

## False failures

`grep` exits 0 when it finds a match, 1 when it finds nothing, and 2 or higher when something broke. `rg` follows the same convention. `diff` exits 1 when the files differ, which is usually why you ran it.

Now your agent searches for callers of a function before deleting it. There are none, which is the answer it wanted. Your tool returns an error with empty output. The model reasonably concludes the search didn't work, so it retries with different quoting, then another path, then `find` piped into `grep`. You pay for every one of those turns, and the transcript teaches the model that your shell is flaky.

## False successes

A pipeline's exit status is the status of its **last** command. Agents love to trim noisy output:

```bash
pytest | tail -n 20
```

If `pytest` fails and `tail` succeeds, the exit code is 0. The failure text may still be visible, but your structured field says success, and so does any harness check that reads it. `npm run build | tee build.log` has the same problem.

## Fix both in the tool

Run commands under `bash` with `pipefail`, then interpret status 1 for the few programs where you know what it means:

```python
NO_RESULT = {
    "grep": "no matches",
    "rg": "no matches",
    "diff": "files differ",
}

def run_shell(cmd):
    proc = subprocess.run(
        ["bash", "-o", "pipefail", "-c", cmd],
        capture_output=True, text=True, timeout=120,
    )
    simple = not any(c in cmd for c in "|;&\n`$()<>")
    words = cmd.split()
    note = None
    if simple and words and proc.returncode == 1:
        note = NO_RESULT.get(words[0])
    return {
        "exit_code": proc.returncode,
        "is_error": proc.returncode != 0 and note is None,
        "note": note,
        "output": proc.stdout + proc.stderr,
    }
```

The `simple` check is deliberately dumb. In a compound command you can't tell from one number which part produced it, so don't guess. Leave it flagged and let the model read the output.

Keep the raw `exit_code` in the result. The `note` adds meaning without hiding the fact, and "no matches" is far more useful to a model than a bare 1 next to an empty string.

## The catch with pipefail

`pipefail` introduces its own false alarm. In `yes | head -n 1`, `head` exits early, the writer gets `SIGPIPE`, and the pipeline reports 141. When you see 141 on a pipeline ending in `head`, annotate it as "output cut short by head" rather than calling it a failure. It can still mask whether the upstream command would have passed, so for tests and builds, tell the model in the tool description to run them unpiped and let your wrapper do the truncating.

## Test it

Add two cases to your tool's tests: a `grep` that matches nothing, and a failing command piped into `tail`. The first should come back clean and the second should come back red. A naive wrapper gets both backwards.
