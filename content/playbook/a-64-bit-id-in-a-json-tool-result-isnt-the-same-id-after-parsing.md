---
title: "A 64-Bit ID in a JSON Tool Result Isn't the Same ID After Parsing"
date: "2026-12-13"
summary: "Your tool returned a perfectly good order ID, your agent passed it to the next call, and it pointed at a different record. JavaScript numbers lose integers past 2^53."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

## The ID that was off by a few

An support agent looked up a customer's latest order, then called `refund_order` with the ID it got back. Most refunds worked. A few returned "order not found," and one, worse, refunded a different customer's order.

The ID in the database was `1734560912345678901`. The ID the agent used was `1734560912345678848`. Nobody typed it wrong. It was altered before the model ever saw it.

## Where the digits go

JSON has no integer size limit. JavaScript does. `JSON.parse` turns every number into a 64-bit float, which holds integers exactly only up to 2^53 (about 9 quadrillion). Snowflake-style IDs, Twitter-era tweet IDs, and many database bigints sit above that. Parse one, and the low digits get rounded to the nearest representable float.

If your tool server or agent harness is in Node or a browser, the damage happens at the parse step. The corrupted number is then serialized back into the tool result. From the model's side everything looks clean: a valid 19-digit number. It copies that number into the next call, and the downstream API accepts it, because it is a valid ID for some other record.

This is the dangerous part. The failure is not always an error. A rounded ID can collide with a real one.

## Fix it at the tool boundary

The model is not the right place to catch this. Fix the serialization:

```ts
// Tool result: always emit IDs as strings
function toToolResult(row: { id: bigint; total: number }) {
  return JSON.stringify({ id: row.id.toString(), total: row.total });
}
```

Rules I now apply to every tool:

- **IDs are strings in the schema.** Declare `"type": "string"` for any identifier, even if the backing column is an integer. The model treats IDs as opaque tokens anyway. A number type invites it to do arithmetic or reformat them.
- **Convert at the edge, not in the middle.** Where the data enters your system (database driver, upstream API), parse big integers as strings or `BigInt`. Many drivers have a flag for this. Turn it on.
- **Validate on the way back in.** When the model passes an ID to a write tool, check it matches the expected pattern and, for destructive actions, that it was returned by an earlier tool call in this run.

That last check catches rounded IDs, hallucinated IDs, and IDs lifted from untrusted text with the same code.

## Test for it

Add a fixture with an ID above 2^53, such as `9007199254740993`. In float math, this value is indistinguishable from `9007199254740992`. Run a lookup-then-act scenario end to end and assert the second call receives the exact string. If any layer in your stack is silently converting through a float, the test will show it.

Check the layers you don't own, too. Logging pipelines, trace viewers, and MCP gateways written in JavaScript can corrupt IDs in transit. If your logs show a different ID than your database, the logs are lying and your debugging will chase a bug that is not there.

## The takeaway

An ID is an identity, not a quantity. Treat it as a string from the moment it leaves the database until the moment it returns. The cost is one line in each schema. The alternative is a refund that lands on a stranger's order.
