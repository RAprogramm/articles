---
slug: dialect-check
category: api-design
lang: en
title: Every construct the reading surface accepts
subject: A fixture that exercises the whole markdown dialect at once.
status: evergreen
created: 2026-07-27
updated: 2026-07-27
words: 0
code_lines: 0
reading_minutes: 1
tags: [fixture]
---

# Every construct the reading surface accepts

## Headings and anchors

### A subheading

#### A fourth level

##### A fifth

###### A sixth

## Pinned anchor {#pinned}

Text under a heading whose anchor is written by hand.

## Emphasis and inline

Plain, *emphasis*, **strong**, `inline code`, ~~struck out~~, and a [link off site](https://example.invalid/page) next to an [internal one](/articles).

## Lists

- first
- second
  - nested
    - deeper
- third

1. one
2. two
   1. two point one

- [x] a finished task
- [ ] an unfinished one

## Definitions

Surrogate

: A newtype whose public API is the vocabulary for one real type.

Vocabulary

: The fixed set of types and methods an expression may use.

## Quotation and callouts

> An ordinary quotation, which the article uses for the request itself.

> [!NOTE]
> Something worth knowing but not urgent.

> [!WARNING]
> Something that will cost you an afternoon.

## A table

| Column | What it holds | Notes |
|---|---|---|
| `expr.rs:126-147` | A citation, which opens | short form |
| Plain | Ordinary text | wraps |

## Code

```rust
pub fn toggle(&self) {
    panic!("client only");
}
```

```
a fence with no language, where <angle brackets> stay literal
```

## Footnotes

A claim that needs support[^one] and another[^two].

[^one]: The first piece of evidence.
[^two]: The second.

## A rule

---

Text after the rule.
