---
title: "A Sandbox's Latest Package Install Isn't the Same Build Twice"
date: "2026-12-07"
summary: "An agent's code-execution tool that resolves dependencies against the live package index replays a different program every time it reruns the same generated code."
tags: ["agents", "tool-design", "evals"]
status: draft
author: "Bharath"
---

## The eval that failed on code that hadn't changed

A coding agent had a code-execution tool: write a Python script, run it in a sandbox that does `pip install` against the live package index, then execute. A nightly regression eval had passed the same task for a month. One night it failed — on a script pulled verbatim from the eval fixture, byte for byte identical to the version that had passed every prior run. The model hadn't changed. The prompt hadn't changed. The exact code that used to pass was now erroring out.

What changed was `pandas`. The script called `DataFrame.append`, which pandas 2.1 still supported with a deprecation warning and pandas 2.2 removed outright. The sandbox had no version pin, so every install resolved "latest" fresh off the index at whatever moment it ran. The code was identical both nights; the library underneath it was not.

## Determinism at temperature zero doesn't cover this

[[temperature-zero-isnt-determinism]] is about the model emitting a different token sequence on reruns even at temperature zero. This looks like the same symptom — a rerun that doesn't match — but it's a different failure, one layer down. The model produced the exact same tokens both times. The non-determinism lives in the dependency resolver, and pinning the model's sampling settings does nothing to touch it.

This matters most for anything that claims replay as a property: regression evals, incident postmortems where you rerun "the exact script the agent executed," cached generated code you re-execute instead of regenerating. All of those assume the environment under the code is as fixed as the code itself. An install step pointed at a live index breaks that assumption silently — it doesn't error at install time, it just quietly builds something different than last time.

## Pin the sandbox, not just the script

Freeze the resolution, not just the requirements list:

```python
def run_generated_code(script: str, requirements: list[str]) -> subprocess.CompletedProcess:
    # resolve against a frozen snapshot, not the live index —
    # the same snapshot_date for every run of this eval fixture
    index_url = f"https://pypi-mirror.internal/snapshot/{SNAPSHOT_DATE}/simple"
    subprocess.run(["pip", "install", "--index-url", index_url, *requirements], check=True)
    return subprocess.run(["python", "-c", script], capture_output=True)
```

A dated snapshot mirror — or a lockfile with hashes, committed alongside the eval fixture — gives the sandbox the same guarantee [[freeze-tool-responses-in-evals]] gives tool outputs: the thing you're grading stays still between runs. [[your-eval-suite-has-a-shelf-life]] already tells you to refresh fixtures on a schedule because the world moves under them. Do the same for the sandbox's dependency snapshot on purpose, instead of discovering the drift as an unexplained eval failure at 2am.

## What to check

If your code-execution tool lets generated code install packages, ask whether that install is pinned to anything more specific than a package name. If it isn't, every "reproduce this failure" request is really "reproduce this failure, maybe, depending on what shipped to the package index between the first run and now." Pin the snapshot date next to the model version and the prompt version in your fixture metadata — it's the same category of fact about what produced a result, and it rots the same way if you don't write it down.
