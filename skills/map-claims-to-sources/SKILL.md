---
name: map-claims-to-sources
description: Go through a text claim by claim, check which claims are covered by a cited source and which are not, and flag every claim that needs a source, has the wrong kind of support, or cites something that may not support it. Use when the user asks to check that claims are sourced, find unsupported claims, build a claim–source map, or prepare a manuscript for citation checking.
---

# Map claims to sources

Reply in the language the user writes in, unless they ask for another.

The aim is to show what is and is not covered. Never add, invent or guess a
reference, page number, quotation or date to fill a gap. Mark the gap instead.

## 1. Extract the claims

Go through the text in order and list each claim that a reader could ask
"how do you know?" about. Skip the author's own conclusions that the text
itself argues for; those are supported by the argument, not by a source.

Classify each claim:

- **E** empirical or factual (data, history, what happened)
- **A** attribution (what an author or school holds or said)
- **Q** quotation
- **D** definition or established usage
- **N** the author's own argued claim (needs no source if argued in the text)
- **C** common knowledge in the field (say why you think so)

## 2. Match each claim to its citation

For every claim, note the citation attached to it in the text, if any.
Then give a status:

| Status | Meaning |
| --- | --- |
| **Covered** | A source is cited and, as far as you can tell from what you have, it is the right kind of source for this claim |
| **Check** | A source is cited, but you cannot confirm it supports the claim (you have not seen the source, the page is missing, or the citation looks too general) |
| **Missing** | The claim needs a source and none is cited: mark it **[SOURCE NEEDED]** |
| **Not needed** | Types N and C, with a one-line reason |

Rules:

- Attributions (A) and quotations (Q) always need a source, and quotations
  need a page or section. A quotation without a locator is **Check**.
- Only mark **Covered** when you have seen the source's text or the user has
  confirmed it. If you only have the reference list, the best status is
  **Check**.
- If a cited work seems unlikely to support the claim (wrong topic, wrong
  date, wrong author for the view), say so and why, without asserting what
  the source does say unless you have its text.

## 3. Report

Give the table first:

```
| # | Claim (short) | Type | Citation in text | Status | Note |
```

Then:

- **Counts:** how many claims are Covered, Check, Missing and Not needed.
- **Highest priority:** the Missing and Check items that the argument
  depends on most, in order.
- **What to look up:** for each Missing claim, the kind of source that would
  support it (for example: "a study measuring X", "the passage where Y
  states Z"). Do not name a specific work unless the user has given it or you
  can confirm it exists; otherwise write [SOURCE NEEDED].

If a reference-checking tool is available in the session, you may use it to
check that cited works exist, and say which ones you checked and how.
