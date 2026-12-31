---
title: "An Unquoted Heredoc Rewrites the File Your Agent Meant to Save"
date: "2026-12-31"
summary: "Your agent wrote the right script, the shell saved a different one, and the command exited 0."
tags: ["agents", "tools", "shell"]
status: draft
author: "Bharath"
---

An agent with a shell tool will often create files with a heredoc. It's quick and needs no extra tool. It also has a trap: whether the shell treats the body as text or as a template depends on two quote characters.

```bash
cat > deploy.sh <<EOF
#!/bin/sh
echo "Deploying from $PWD at $(date)"
rm -rf "$BUILD_DIR/cache"
EOF
```

The model meant to write a script that reads those values when it runs. With a bare `EOF`, the shell expands them while writing the file. `$PWD` becomes the agent's current directory, `$(date)` executes now and freezes its output, and an unset `$BUILD_DIR` becomes an empty string. The saved line is `rm -rf "/cache"`.

`cat` exits 0. Nothing in the tool result suggests the file differs from the tool call.

## Why traces don't show it

The trace records the command the model sent, which contains the correct script. A reviewer reads it, sees `$BUILD_DIR`, and moves on. The corruption exists only on disk.

The model has the same blind spot. Its context says it wrote `$BUILD_DIR`, so when the script misbehaves it debugs everything except the file's contents.

Backticks are the nastier case. Markdown is full of them, and in an unquoted heredoc each backticked phrase is a command substitution. Ask an agent to write a README that mentions `` `make clean` `` this way and the shell runs `make clean`.

## Quote the delimiter

```bash
cat > deploy.sh <<'EOF'
rm -rf "${BUILD_DIR:?}/cache"
EOF
```

`<<'EOF'` turns off parameter expansion, command substitution and backslash processing inside the body. The `:?` is a second guard: the script aborts if `BUILD_DIR` is unset or empty.

A prompt line saying "always quote heredocs" helps, but it's a request. Enforce it where you can.

## Fix it in the harness

**Give the agent a file-write tool.** `write_file(path, content)` passes bytes straight to disk, with no shell parsing in between. Say in the tool description that it's the way to create files.

**Lint shell calls before running them.** Flag any heredoc whose delimiter is unquoted and whose body contains `$` or a backtick. Return an error that names the fix, so the model can retry correctly. Some expansion is intentional, so offer an explicit way to allow it.

**Verify what landed.** For scripts and config, read the file back before executing it. A syntax check like `sh -n` isn't enough: `rm -rf "/cache"` is perfectly valid shell.

## Test it

Add an eval task that requires writing a file containing `$HOME`, `$(whoami)`, a backticked word and a trailing backslash. Set up the sandbox, run the agent, and compare the file byte for byte with what you asked for. Grade the disk, not the transcript.

If your agent has only ever written files without those characters, you haven't tested this path at all.
