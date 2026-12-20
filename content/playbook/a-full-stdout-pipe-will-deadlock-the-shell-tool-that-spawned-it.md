---
title: "A full stdout pipe will deadlock the shell tool that spawned it"
date: "2026-12-20"
summary: "Your bash tool waits for the process to exit while the process waits for you to read its output, and neither of you will ever move."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

Every coding agent ends up with a `run_command` tool. The first version is four lines: spawn the process, wait for it to exit, then read stdout and stderr. It passes every test you write, because every test command prints a few lines. Then the agent runs a test suite or a verbose build, and the call hangs until your timeout kills it.

## What happened

A pipe is a fixed-size kernel buffer, typically 64 KB on Linux. The child writes into it. If nobody reads, the buffer fills and the child's next `write()` blocks. Your tool, meanwhile, is sitting in `wait()` for the child to exit. The child can't exit until it finishes writing. You can't read until it exits. That's a deadlock, and it triggers at exactly the moment the output gets interesting.

```python
# Looks fine, hangs on large output
proc = subprocess.Popen(cmd, stdout=PIPE, stderr=PIPE)
proc.wait()                      # child is blocked on a full pipe
out = proc.stdout.read()
```

Two things make this hard to spot:

- **It's size-dependent.** The same command works with `--quiet` and hangs without it. The model sees "timed out," concludes the command is slow, and retries it. It hangs again.
- **stderr counts too.** If you drain stdout but not stderr, a noisy warning stream fills the second pipe and you get the same stall.

## Fix: drain while it runs, and cap what you keep

Read both streams concurrently from the start, and decide what to retain as the bytes arrive. Don't buffer everything and truncate afterwards, because a build that emits 2 GB of logs will take your worker down before you ever get to the truncation step.

```python
async def run(cmd, limit=50_000, timeout=120):
    proc = await asyncio.create_subprocess_shell(
        cmd, stdout=PIPE, stderr=STDOUT)   # merge streams, keep ordering
    kept, dropped = bytearray(), 0

    async def drain():
        nonlocal dropped
        while chunk := await proc.stdout.read(4096):
            room = limit - len(kept)
            kept.extend(chunk[:max(room, 0)])
            dropped += max(len(chunk) - max(room, 0), 0)

    try:
        await asyncio.wait_for(asyncio.gather(drain(), proc.wait()), timeout)
    except asyncio.TimeoutError:
        proc.kill()
    return bytes(kept).decode(errors="replace"), dropped
```

Keep reading after you hit the limit and throw the bytes away. If you stop reading, you're back to the deadlock.

## Details that matter

- **Merge stderr into stdout** for the model's view. Interleaved order is how a human reads a log, and it's how the model should too. Keep them separate only if you need the distinction.
- **Tell the model what you dropped.** Append `[truncated: 1.8 MB omitted]`. Silent truncation reads as a complete result, which is the failure covered in [cap your tool results](/playbook/cap-your-tool-results).
- **Keep the tail, not just the head.** Test failures and stack traces are at the end. A rolling window of the last few KB alongside the first few is worth the extra ten lines.
- **Kill the process group,** not just the shell. `proc.kill()` on a shell leaves its children holding the pipe open, and your drain loop never sees EOF.

## The rule

Any time you spawn a process, reading its output is part of running it, not a step after. Wait and read are one operation. If your tool has them as two sequential lines, it has a latent hang that only needs a chatty enough command to fire.
