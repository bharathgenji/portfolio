---
title: "git diff Doesn't Show the Files Your Agent Just Created"
date: "2027-01-01"
summary: "Your reviewer agent approved the change without ever seeing the new file that held most of it."
tags: ["agents", "git", "code-review"]
status: draft
author: "Bharath"
---

A common coding-agent loop goes: make the change, run `git diff`, review the output, report done. Many review and judge steps are built on the same command. It has a large blind spot.

Plain `git diff` compares the working tree to the index. A file that has never been added isn't in the index, so it doesn't appear at all. No warning, no placeholder.

So an agent that adds `retry.py` and changes one line in `client.py` to import it produces a one-line diff. The reviewer sees a tidy import and approves it. The new module, where the bugs would be, was never in its context.

## The usual fixes are partial

`git diff HEAD` picks up staged and unstaged edits, but still skips untracked files.

`git status --porcelain` lists them, but only by name, and it may collapse a new directory into a single entry. A model can read `?? src/retry/` and move on without opening anything inside.

There's a second hole. If the agent commits partway through the run, both diff commands stop showing the committed work.

## Diff against where the run started

Record the base commit in your harness before the agent's first action. At review time, build the diff through a throwaway index:

```bash
# before the run
BASE=$(git rev-parse HEAD)

# at review time, from the repo root
tmp=$(mktemp -d)
cp -p "$(git rev-parse --git-path index)" "$tmp/index"
GIT_INDEX_FILE="$tmp/index" git add -A
GIT_INDEX_FILE="$tmp/index" git diff --cached "$BASE"
rm -rf "$tmp"
```

This shows commits, staged edits, unstaged edits, deletions and new files in one patch, and leaves the real index alone. That last part matters when the agent, or a person, has carefully staged something.

You may see `git add -N .` suggested instead. It does make new files show up in `git diff`, but it writes to the real index, and a review step shouldn't change the state it's reviewing.

## Ignored files are still invisible

`git add -A` respects `.gitignore`. Usually that's what you want. But if the agent writes a config into an ignored path, or its new `build/` source directory matches an old ignore rule, the patch won't include it. The tests pass locally and fail on a clean checkout.

Have the harness list ignored paths before and after the run with `git status --porcelain --ignored`, and show the reviewer what's new. The stronger check is to apply the patch to a fresh checkout of `BASE` and run the tests there. Whatever didn't make it into the patch can't help them pass.

## Put it in the harness

Don't ask the model to remember any of this. Give it a `review_changes` tool that runs these commands and returns the result, and feed your judge from the same function.

Then test it: give the agent a task that requires a new file, plant an obvious bug in that file, and check that your reviewer catches it. If it can't, it has only been reviewing half the work.
