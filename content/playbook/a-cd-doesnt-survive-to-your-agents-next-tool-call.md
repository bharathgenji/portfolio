---
title: "A cd doesn't survive to your agent's next tool call"
date: "2026-12-26"
summary: "If every shell call starts a fresh process, your agent can believe it's in one directory while its next command runs in another."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

The simplest way to give an agent a shell is one `subprocess.run` per tool call. It's clean and easy to time out. It also means every call starts over: the `cd`, the `export`, the activated virtualenv all die with the process that made them.

The model doesn't see that. It sees a transcript that reads like one terminal session, and it reasons as if it were one.

## Where it bites

The agent runs `cd packages/api`. Success, no output. Next call: `rm -rf dist`. It meant the package's build folder. It got the one at the repo root.

The quieter version is `source .venv/bin/activate` followed by `pip install`. The install runs against whatever `pip` is on the default path, reports success, and the import still fails in the project's environment. Now the agent is debugging a dependency problem that doesn't exist.

## Pick a contract and enforce it

You have three reasonable options:

- **Stateless, and say so.** Take a required `cwd` argument, and state in the tool description that nothing carries over between calls.
- **Persist the directory only.** Record where each command ended and start the next one there.
- **A long-lived shell.** Everything persists, including the broken parts: a stray `set -e` or a hung prompt now affects later calls, and you need a reset path.

I'd default to the middle one. Directory changes are what models lean on most, and they're cheap to carry:

```python
def run(cmd: str, cwd: str):
    with tempfile.NamedTemporaryFile("r") as state:
        script = "trap 'pwd -P > \"$CWD_FILE\"' EXIT\n" + cmd
        p = subprocess.run(
            ["bash", "-c", script], cwd=cwd, timeout=120,
            capture_output=True, text=True,
            env={**os.environ, "CWD_FILE": state.name},
        )
        new_cwd = state.read().strip() or cwd
    out = f"{p.stdout}{p.stderr}\n[exit {p.returncode} | cwd: {new_cwd}]"
    return out, new_cwd
```

The trap records the directory even when the command calls `exit`. If the command replaces the trap or the shell gets killed, you keep the previous directory. Store `new_cwd` per agent run, never in a process-wide global, or parallel agents will move each other around.

## Put the state in the result

The last line of that function matters most. Printing the working directory on every result costs a few tokens and replaces the model's guess with a fact. It also survives context compaction better than a `cd` from thirty turns ago, because the latest result always carries it.

Environment variables are harder. Replaying a full `env` dump between calls drags secrets through your harness and preserves junk you didn't want. Tell the model to chain what belongs together (`source .venv/bin/activate && pip install -e .`), or skip activation and call `.venv/bin/pip` directly.

## Test it like a model would

Add two calls to your tool tests: `cd` into a subdirectory, then `pwd`. Then `export FOO=1`, then `echo $FOO`. Whatever comes back, make sure your tool description promises exactly that. For destructive commands, go further and require a path that doesn't depend on where the shell happens to be.
