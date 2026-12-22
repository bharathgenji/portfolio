---
title: "A Truncated Emoji Can Brick the Whole Conversation"
date: "2026-12-22"
summary: "Cut a tool result at exactly the wrong index and every later request in that session can fail, long after the tool call that caused it."
tags: ["agents", "reliability", "tool-use"]
status: draft
author: "Bharath"
---

## The error that shows up on every retry

You cap tool results, as you should. In JavaScript or TypeScript, the cap is usually one line: `output.slice(0, 20000)`. It works until character 20,000 lands in the middle of an emoji.

JavaScript strings are UTF-16. Characters outside the Basic Multilingual Plane, including most emoji and some CJK ideographs, take two code units called a surrogate pair. `slice` counts code units, so it can keep the first half and drop the second. The result is a lone surrogate, which is not valid Unicode. `JSON.stringify` will still serialize it as an escape like `\ud83d`, and a strict JSON parser on the other end can reject the whole request with a 400.

The nasty part is persistence. The broken string is now in your message history. Your retry sends it again. So does the user's next message. A transient-looking bug has become a permanently dead session.

## Cut on a character boundary

If the last unit you're keeping is a high surrogate, back up one. If you keep the tail as well (and you should, since errors live there), check the first unit of the tail too.

```ts
const isHigh = (c: number) => c >= 0xd800 && c <= 0xdbff;
const isLow = (c: number) => c >= 0xdc00 && c <= 0xdfff;

function truncate(s: string, head: number, tail: number): string {
  if (s.length <= head + tail) return s;
  let end = head;
  let start = s.length - tail;
  if (isHigh(s.charCodeAt(end - 1))) end--;
  if (isLow(s.charCodeAt(start))) start++;
  return `${s.slice(0, end)}\n[...truncated...]\n${s.slice(start)}`;
}
```

Python slices strings by code point, so `s[:n]` won't split a surrogate pair. You can still get into trouble by cutting raw bytes and decoding with `errors="surrogateescape"`, which deliberately produces lone surrogates. For model-bound text, use `errors="replace"`.

## Sanitize at the boundary too

Fixing your truncator isn't enough. Text also gets chopped by log shippers, database column limits, streaming buffers, and third-party tools you didn't write. Run one check where content enters the history, not where each tool produces it:

```ts
const safe = result.toWellFormed(); // Node 20+
```

It replaces lone surrogates with U+FFFD. You lose one character that was already broken and keep the session.

Do this before you persist the message, so the stored transcript and the sent request match. If you sanitize only at send time, every other consumer of that transcript inherits the bug.

## Test it on purpose

Your fixtures are probably ASCII, so this never fires in CI. Add one test that puts an emoji straddling the truncation limit and asserts `isWellFormed()` on the output. Check the head cut and the tail cut separately.

And if you already have stuck sessions in production, don't ask users to start over. Run `toWellFormed()` across the stored history and resume.

The general rule: anything that can poison history deserves a check at the door. A failed tool call costs you one turn. A malformed one you saved costs you every turn after it.
