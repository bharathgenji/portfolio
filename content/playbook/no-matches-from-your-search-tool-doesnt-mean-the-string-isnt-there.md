---
title: "No matches from your search tool doesn't mean the string isn't there"
date: "2026-12-25"
summary: "Your agent's grep skips ignored and hidden files by default, then lets the model conclude that nothing uses the function it's about to delete."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

Most coding agents search with ripgrep, or a tool wrapped around it. It's fast, and its defaults are tuned for a human looking through source code: it skips anything matched by `.gitignore` and other ignore files, skips hidden files and directories, and doesn't search binary files.

A human knows that. A model reading `No matches found` usually takes it as a fact about the repository.

## Where it bites

- **"Is this env var still used?"** The only reference is in `.github/workflows/deploy.yml`. Hidden directory, never searched. The agent removes the variable.
- **"Where is this type defined?"** In a generated client that's gitignored. The agent concludes it doesn't exist and writes a second one by hand.
- **"Does anything call this?"** A file was force-added to git despite matching an ignore pattern. It's tracked and it ships, but ripgrep reads the ignore rules, not the git index, so it's skipped.

None of these raise an error. The result is well-formed, empty, and indistinguishable from a true negative.

## Don't fix it by searching everything

Running every search with `-uu` (no ignore rules, include hidden files) floods the results with `node_modules`, build output and `.git` internals. The defaults are right for the first pass. They're wrong as the final word on absence.

So widen only when the narrow search comes back empty, and report what you find as a separate thing:

```python
def rg(*args):
    return subprocess.run(["rg", *args], capture_output=True, text=True, timeout=30)

def search(pattern, path="."):
    first = rg("-n", "-e", pattern, path)
    if first.returncode != 1:          # 0 = matches, 2 = error
        return first.stdout or first.stderr

    wider = rg("-l", "-uu", "-g", "!.git", "-e", pattern, path)
    if wider.stdout:
        files = wider.stdout.splitlines()[:20]
        return ("No matches in searched files. Matches exist in ignored or "
                "hidden files:\n" + "\n".join(files))
    return "No matches, including ignored and hidden files. Binaries not searched."
```

Return paths only on the second pass. The model needs to know the matches exist and where, then it can decide whether a vendored copy matters or a CI workflow does. It also keeps a minified bundle from dumping a 200 KB line into context, and keeps the contents of an ignored `.env` out of the transcript.

The second pass costs a slower search, only on misses. Keep the timeout, and if it fires, say the wider search didn't finish. Never let that collapse into "no matches."

## Say what you didn't look at

The same rule applies to every lookup tool you give an agent. A log query has a retention window. A code search service indexes one branch. A file search may not follow symlinks. An empty result from any of them means "not found within these limits," so put the limits in the result itself. A sentence in the tool description is easy to lose forty turns later. A line attached to the empty result arrives exactly when the model is about to act on it.

Before an agent deletes, renames or recreates something because a search found nothing, make sure the search could have found it.
