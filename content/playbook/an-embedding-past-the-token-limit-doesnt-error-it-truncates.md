---
title: "An Embedding Past the Token Limit Doesn't Error, It Truncates"
date: "2026-12-02"
summary: "Most embedding APIs silently drop everything past their input limit instead of rejecting the call, so the back half of every long document in your index was never actually embedded."
tags: ["agents", "rag", "reliability"]
status: draft
author: "Bharath"
---

## The contract clause that wasn't there

A legal-review agent kept missing an indemnification clause that was unambiguously present on page 11 of a 14-page contract. The chunk existed in the index, the retrieval call ran fine, the embedding model hadn't drifted. The clause just never made it into the vector that represented the document, because the document had been embedded whole instead of chunked, it ran past the embedding model's input limit, and the API truncated the input before encoding it. Pages 11 through 14 were silently discarded. The vector that came back was a perfectly valid embedding — of the first ten pages only.

## Truncation isn't an edge case, it's the default

Every embedding API has a maximum input length, and the overwhelming majority of them handle an over-limit input by truncating rather than throwing. You'd expect a `400` with a token-count error. What you get is a `200` with a vector that quietly represents a prefix of what you sent. This is defensible from the provider's side — truncation is predictable, cheap, and doesn't break batch jobs over one long outlier. It's indefensible from yours if you didn't know it was happening, because nothing in the response tells you truncation occurred. No warning field, no partial flag. The returned vector has the exact same shape and the exact same apparent validity whether it represents a four-word query or the first 8,191 tokens of a document four times that length.

This is especially dangerous in RAG pipelines that embed whole documents for a coarse first pass, or that paste several concatenated sources into a single embedding call to save on request count. Both patterns work perfectly in testing, because your test documents are short. They fail in production against the actual long tail of PDFs and transcripts that no one sized the pipeline for.

## Count tokens before you embed, not after it fails

The fix is boring and that's the point: measure the input against the model's actual limit before the call, not after a silent failure three hops downstream in a retrieval miss.

```python
def embed_safe(text: str, model: str) -> list[float]:
    limit = EMBEDDING_TOKEN_LIMITS[model]
    n = count_tokens(text, model)
    if n > limit:
        raise ValueError(f"{n} tokens exceeds {model} limit of {limit}; chunk before embedding")
    return embedding_client.embed(text, model=model)
```

Raising instead of truncating moves the failure to the place where you can actually fix it — your chunker — instead of the place where it just looks like an indexing or recall mystery months later. If you already have a large index and suspect this happened, the check is cheap to run retroactively: re-tokenize every source document against the limit of the model that embedded it, and anything over the line got only partially indexed.
