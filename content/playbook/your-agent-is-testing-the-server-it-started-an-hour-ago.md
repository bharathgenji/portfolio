---
title: "Your Agent Is Testing the Server It Started an Hour Ago"
date: "2027-01-02"
summary: "The fix is correct, the curl still shows the bug, and your agent is about to rewrite working code because an old process never let go of the port."
tags: ["agents", "tools", "debugging"]
status: draft
author: "Bharath"
---

A coding agent starts a server in the background, curls it, finds a bug, edits the code, starts the server again, and curls again. Same bug. So it tries a different fix, then a third.

The first fix may have been fine. The old process still holds the port, the new one died on `EADDRINUSE` into a log nobody read, and every request since has gone to the old code.

## Why agents walk into this

A person sees the crash in the terminal tab in front of them. An agent that runs `npm start > server.log 2>&1 &` gets exit code 0 from the shell, which only says the job was launched. A `sleep 3` and a successful curl then look like proof.

Some dev servers fail differently. Vite, by default, moves to the next free port when its usual one is taken. The new code is running, and the agent is still curling the old address.

## "Something answered" isn't a health check

The readiness check has to prove that the process answering is the one you just started. Give each launch an ID and have the server echo it:

```python
import os, subprocess, time, uuid, requests

def start_server(cmd, url, log, timeout=30):
    boot_id = uuid.uuid4().hex
    proc = subprocess.Popen(
        cmd, stdout=log, stderr=subprocess.STDOUT,
        env={**os.environ, "BOOT_ID": boot_id},
        start_new_session=True,  # own process group
    )
    deadline = time.monotonic() + timeout
    while time.monotonic() < deadline and proc.poll() is None:
        try:
            r = requests.get(f"{url}/health", timeout=1)
            if r.text == boot_id:
                return proc
        except requests.RequestException:
            pass
        time.sleep(0.2)
    stop_server(proc)
    raise RuntimeError("server not ready or port owned by another process")
```

The `/health` route returns `BOOT_ID` from its environment. A stale server returns the wrong value, so it can't pass. If you can't add a route, check which PID is listening on the port and confirm it belongs to your process group.

## Kill the group, not the parent

`npm start` is a wrapper. The process holding the port is usually its child, and killing only the PID you launched can leave that child running.

```python
import signal

def stop_server(proc):
    try:
        os.killpg(proc.pid, signal.SIGTERM)
    except ProcessLookupError:
        pass  # group already gone
```

Follow this with a bounded wait, confirm the port is free, and escalate to `SIGKILL` if it isn't.

## Make it a tool

Don't leave this to the prompt. "Remember to stop the old server" is a rule the model will drop forty turns in. Expose `start_server` and `stop_server` as tools, track the handles in your harness, stop any previous instance before starting a new one, and clean up when the run ends, including when it ends badly.

Return the tail of the log on failure. `address already in use` is something a model can act on. An unchanged HTTP response only tells it that its fix didn't work, which may be false.

And when behavior doesn't change at all after an edit, check what's running before editing again. A wrong fix usually changes something. Byte-identical output is a reason to suspect the code never loaded.
