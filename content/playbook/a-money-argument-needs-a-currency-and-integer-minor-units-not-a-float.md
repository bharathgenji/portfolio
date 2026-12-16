---
title: "A Money Argument Needs a Currency and Integer Minor Units, Not a Float"
date: "2026-12-16"
summary: "Your refund tool takes `amount: number`, and the model has to guess whether 50 means dollars, cents, or yen. It guesses differently on different days."
tags: ["agents", "tools", "reliability"]
status: draft
author: "Bharath"
---

## The refund that was 100x too small

A support agent issued refunds through a tool with one parameter: `amount: number`. In testing it worked. In production, a customer asked for a refund of "$49.99" and the agent called the tool with `4999`. The next customer got `49.99`. A third, whose order was in Japanese yen, got `49.99` for a ¥5,000 purchase.

The schema was valid every time. The model made a reasonable guess each time. The tool had no way to know which guess it was looking at.

## Why a bare number fails

A numeric field for money hides three decisions: the currency, the unit, and the precision. The model fills the gaps from context, and context varies. If your prompt or tool result shows `"total": 4999` somewhere, it will copy that convention. If the user typed "$49.99", it will copy that one. Neither is wrong, and that is the problem.

Floats add a second failure. `19.99 * 3` is `59.97000000000001` in most languages. If the model does arithmetic in its head and emits the result, you also get rounding differences between the model's answer and your ledger's.

## The shape that works

Make the schema carry the decision:

```json
{
  "refund": {
    "amount_minor": 4999,
    "currency": "USD"
  }
}
```

Three rules:

- **Integer minor units only.** `amount_minor` is an integer, and the description says "smallest currency unit, e.g. cents for USD." Never accept a decimal string or a float.
- **Currency is required and is an enum of ISO 4217 codes.** No default. A missing currency should be a validation error, not an assumption.
- **The exponent comes from a table, not the model.** USD has 2 decimals, JPY has 0, KWD has 3. Your code knows this. The model doesn't need to.

## Check against the order, not against the schema

A schema can only say "integer." It can't say whether the integer is plausible. So validate in the tool:

```python
order = get_order(order_id)
if currency != order.currency:
    return error(f"Order is in {order.currency}, got {currency}")
if amount_minor > order.refundable_minor:
    return error(f"Max refundable is {order.refundable_minor} "
                 f"{order.currency} minor units")
```

Put the order's currency and refundable amount in the error text, in the same format the tool expects. The model's retry then uses the right unit without any prompt changes. That makes this a case where the tool's error wording is doing the teaching.

## Let code do the math

If the refund is a proportion, such as a partial return or a tax-inclusive line item, expose it as parameters (`line_item_id`, `quantity`) and compute the amount in your code. Every figure the model computes is a figure you have to audit. Every figure it only selects is one you can check against the order.

## Test it

Add three fixtures to your evals: a zero-decimal currency (JPY), a three-decimal one (KWD), and a user who writes the amount with a symbol and a comma ("$1,299.00"). If your tool has only ever seen USD in tests, the first yen refund will be the real test.
