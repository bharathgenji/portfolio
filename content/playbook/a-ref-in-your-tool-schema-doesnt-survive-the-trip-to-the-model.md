---
title: "A $ref In Your Tool Schema Doesn't Survive The Trip To The Model"
date: "2026-12-08"
summary: "Pydantic and Zod both dedupe repeated types into $defs and point at them with $ref — and that pointer is exactly the part of your tool schema a provider's compiler is most likely to drop on the floor."
tags: ["agents", "schema-design", "tool-design"]
status: draft
author: "Bharath"
---

## The Pydantic model that worked until it had a nested field

A team building a scheduling agent defined their tool input with a Pydantic model: a top-level `CreateEventRequest` that embedded a reused `Attendee` type, referenced from two places — the organizer field and the invite list. `model_json_schema()` did what Pydantic always does with a type used more than once: it hoisted `Attendee` into a `$defs` block and replaced both usages with `{"$ref": "#/$defs/Attendee"}`. The schema validated fine locally, because every JSON Schema validator resolves `$ref` by definition. They passed it straight through as the tool's `input_schema` and shipped.

The model started forgetting attendee fields — sometimes it emitted an organizer with no email, sometimes an invite list where every entry came back as `{}`. Nothing errored. The tool call parsed as valid JSON and simply didn't have the shape anyone asked for.

## The schema a validator reads isn't the schema a model reads

A JSON Schema validator and a tool-calling compiler do different jobs with the same document. The validator resolves `$ref` as a late step: expand the pointer, check the instance against what it points to, done. A provider turning your schema into constrained-decoding grammar, or into a flattened description of fields for a less strict path, doesn't always do that resolution first. Treat `$ref` as an unrecognized keyword and some implementations drop it silently, leaving the field with no constraint at all. Others resolve one level deep but choke on a `$ref` nested inside another `$ref` — exactly what happens the moment one reused type references another, which is the normal shape of any schema generated from real model classes rather than hand-written for a single tool call.

The attendee fields in the story above weren't malformed because the model didn't understand "attendee." They were malformed because the schema that reached the compiler had, at the point where `Attendee` should have been, either nothing or an opaque pointer it couldn't unfold.

## Inline before you send, every time

Resolve every `$ref` yourself before the schema leaves your process. Most JSON Schema libraries that can hoist shared types into `$defs` can also flatten them back out:

```python
import jsonref
from myapp.models import CreateEventRequest

schema = CreateEventRequest.model_json_schema()
flat_schema = jsonref.loads(jsonref.dumps(schema))
tool["input_schema"] = flat_schema
```

Deduplication is a convenience for your code, not a format the far end of a tool call reliably speaks. Check it the way you'd check `pattern` or `minLength` under strict mode ([[a-strict-schema-doesnt-enforce-the-constraints-it-cant-compile]]): send a payload that only succeeds if the referenced type was actually enforced, and see whether the response ever comes back with the ref'd fields missing or empty. If your schema generator defaults to `$ref` for any type used more than once, that check needs to run on every tool that nests a shared model, not just the one that already broke.

A circular reference — a `Comment` with replies that are themselves `Comment`s — makes this worse, not just repeated: flattening a true cycle by inlining produces an infinite schema, so recursive types need a depth-bounded or string-encoded representation in the tool definition regardless of whether you flatten.

## The rule

A schema with `$ref` in it is valid JSON Schema and an unreliable tool definition. Flatten it before it leaves your codebase — don't delegate that resolution step to infrastructure you don't control and can't watch fail.
