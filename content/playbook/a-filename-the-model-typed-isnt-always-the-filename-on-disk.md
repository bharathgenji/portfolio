---
title: "A Filename the Model Typed Isn't Always the Filename on Disk"
date: "2026-12-12"
summary: "Your agent read the file name out of a directory listing and wrote it back character for character, and the tool still said file not found. Unicode normalization is the cause."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

## The file that was right there

An agent that organized uploaded documents kept failing on a small slice of files. It would list a directory, pick `Résumé_final.pdf`, call `read_file` with that exact name, and get `ENOENT`. The next turn it would list the directory again, see the file, and retry with the same result. After four attempts it gave up and told the user the file was corrupted.

The file was fine. The name was not the same string.

## Two spellings of one glyph

Unicode has two ways to write `é`: a single precomposed code point (NFC, U+00E9) or an `e` followed by a combining accent (NFD, U+0065 U+0301). They render identically. They compare as unequal bytes. macOS has historically handed back decomposed names, and Linux filesystems store whatever bytes they were given. Files that were uploaded from a Mac and then written to an ext4 volume kept their NFD names.

The model reads the listing, but it doesn't copy bytes. It emits tokens. Tokenizers tend to produce the composed form, because that is what most training text contains. So the model "copies" an NFD name and writes back an NFC one. The call looks identical in your logs, and that is why this is hard to debug.

## Fix it at the tool boundary

Don't ask the model to be more careful. It can't see the difference. Resolve the name in the tool:

```python
import unicodedata, os

def resolve(dir_path: str, requested: str) -> str:
    want = unicodedata.normalize("NFC", requested)
    matches = [
        n for n in os.listdir(dir_path)
        if unicodedata.normalize("NFC", n) == want
    ]
    if len(matches) == 1:
        return os.path.join(dir_path, matches[0])
    if not matches:
        raise FileNotFoundError(f"No file named {requested!r} in listing")
    raise FileNotFoundError(f"Ambiguous: {matches}")
```

Compare under normalization, then act on the real on-disk name. Keep the ambiguity branch, because two files can legitimately differ only by normalization form.

## Two related habits

Normalize at ingest too. If you control the upload path, convert names to NFC once and store them that way. Then every later lookup agrees, and your listing tool returns the same form the model will write.

Make the error message useful. A bare `ENOENT` sends the model into a retry loop with the same string. Return the closest matches from the listing instead: `File not found. Similar names: [...]`. The model can select from those, and it needs no insight into byte encodings.

## Where else this bites

The same mismatch shows up anywhere a model-written string is matched against stored data by exact equality. That includes database keys, S3 object names, user names with diacritics, and dedup checks on titles. Smart quotes and non-breaking spaces cause the same failure through a different route, so normalizing whitespace and quotes belongs in the same helper.

A good test is to put a decomposed name into your eval fixtures. If your file tools have never been given one, they will first meet one in production, on a user's real file, with no clue about the cause.
