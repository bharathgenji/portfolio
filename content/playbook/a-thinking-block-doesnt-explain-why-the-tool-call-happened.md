---
title: "A Thinking Block Doesn't Explain Why the Tool Call Happened"
date: "2026-11-29"
summary: "The rationale a reasoning model prints before a tool call is a plausible story, not an audit trail — patch the stated reason and the bug often survives untouched."
tags: ["agents", "reliability", "debugging"]
status: draft
author: "Bharath"
---

An agent deleted the wrong record. Its thinking block said something like "the user asked to remove the duplicate, and record B has the more recent timestamp, so B is the duplicate to keep and A is safe to delete." Clean, specific, wrong — A was the original. The team's first fix was reasonable-looking: they rewrote the system prompt to say explicitly "the duplicate is the one with the *older* timestamp," matching the logic the model had stated. Same bug, next run, different wrong record. The stated reasoning hadn't caused the action; it had described a decision that was already made, in prose that sounded causal.

## Thinking text is a sample, not a trace

A thinking block is generated the same way the final answer is — token by token, from the model's learned distribution over "what would a reasonable explanation look like here." It is not a readout of internal activations, and nothing guarantees the text matches the actual computation that selected the tool call. Models can state a rule and then act against it, state a plausible-but-irrelevant justification for an action driven by something else entirely (a pattern in the few-shot examples, a bias toward the second-listed option, noise), or produce a coherent-sounding rationale for a decision that was effectively arbitrary. None of this is the model "lying" — it's generating the most plausible-sounding explanation token by token, same as everything else it outputs.

## Debug the inputs and outputs, not the prose

Treat the rationale as a hint about where to look, never as the answer. The thing that actually determines behavior is the tool call's arguments, the state of the world at that step, and the exact context the model saw — log all three on every call. When a thinking block cites a specific fact ("record B has the newer timestamp"), check whether that fact was even true and even present in context at that point. If it was false or absent, the rationale was post-hoc, and editing the prompt to correct that specific claim is editing a symptom.

## The ablation that actually tells you something

If you want to know whether a stated reason is load-bearing, change only the thing the rationale pointed to and rerun. Rewrite the prompt so the cited fact is unambiguous, keep everything else fixed, and check whether the bad action disappears. If it does, you found the cause. If the thinking block starts citing a *different* justification for the *same* wrong action, you've confirmed the original explanation was never the cause — it was decoration, and you need to look at ranking order, few-shot bias, or retrieval quality instead.

## The tell

If you've patched the reason a model gave for a mistake and the mistake recurs with a new, equally confident-sounding reason attached, stop trusting the rationale as a diagnostic. Start logging the raw decision inputs and treat every thinking block as a story the model tells about itself, not a log of why it acted.
