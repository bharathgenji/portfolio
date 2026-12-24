---
title: "Your Edit Tool Can Rewrite Every Line Ending in the File"
date: "2026-12-24"
summary: "Your agent changed one line, the diff says it changed all 600, and the model never did anything wrong."
tags: ["agents", "tools", "coding-agents"]
status: draft
author: "Bharath"
---

A search-and-replace edit tool looks like ten lines of code: read the file, check that `old_string` appears once, replace it, write it back. Point it at a repository with Windows line endings and those ten lines can turn a one-line fix into a whole-file diff.

## The silent conversion

In Python, text mode applies universal newlines by default. Reading turns every `\r\n` into `\n`. Writing on Linux or macOS leaves `\n` as it is. So `read_text()` followed by `write_text()` converts a CRLF file to LF, including every line the agent never touched.

The edit succeeds and tests will often pass. The damage shows up in review, where the real change is buried among hundreds of identical-looking lines, or in `git blame`, which now credits the agent with the entire file.

## The opposite failure

Preserve the bytes and you get a different bug. The file contains `\r\n`, but the model's multi-line `old_string` will usually arrive with plain `\n`. The exact match fails. The model rereads the file, sees text that looks identical to what it sent, and tries again. A few rounds later it gives up on your edit tool and rewrites the file through the shell, which is worse.

Single-line edits work fine, so this looks like random flakiness.

## Fix it at the boundary

Disable newline translation, detect the file's convention, and convert the model's strings to match it:

```python
def edit_file(path, old, new):
    with open(path, encoding="utf-8", newline="") as f:
        text = f.read()

    crlf = text.count("\r\n")
    if crlf and crlf == text.count("\n"):  # uniformly CRLF
        to_crlf = lambda s: s.replace("\r\n", "\n").replace("\n", "\r\n")
        old, new = to_crlf(old), to_crlf(new)

    matches = text.count(old)
    if matches != 1:
        return f"Error: expected 1 match, found {matches}."

    with open(path, "w", encoding="utf-8", newline="") as f:
        f.write(text.replace(old, new))
    return "OK"
```

Adapt the model's input to the file, never the file to the model. Normalizing the whole file to LF and converting it back is tempting, but it flattens files with mixed endings. The version above leaves every byte outside the match alone. In a mixed file, a multi-line match may fail, so have the error say the endings are mixed instead of letting the model guess.

## The same trap, one byte earlier

Some files start with a UTF-8 byte order mark. Read with `utf-8-sig` and write with `utf-8`, and you've deleted it. Plain `utf-8` on both sides carries it through as an ordinary character.

## Test with ugly fixtures

Your tool tests were probably written as string literals on a Unix machine, so every fixture is clean LF. Add a CRLF file, a mixed file, and one with a BOM. Write them in binary mode, run a multi-line edit, and assert on the exact output bytes. A string comparison after a text-mode read will normalize away the very bug you're testing for.
