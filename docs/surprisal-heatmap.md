# Surprisal heatmap example

![One page of Alice's Adventures in Wonderland with every word tinted by its surprisal](images/alice-surprisal-heatmap.png)

*One page from the scored edition of Lewis Carroll's* Alice's Adventures in
Wonderland. *Each word is tinted by how much it surprised the language model:
blue is predictable, red is unexpected.*

## What the colours mean

The daRSVP scorer runs SmolLM3-3B-Base over the book and computes, for every
token, its negative log-probability given the preceding text, in bits. The
tokens that belong to one word are summed, so a word carries the total
surprisal of its spelling. This is the same `surprisalBits` value that feeds
the timing weight (see [the weight formula](../tools/darsvp-scorer/README.md#the-weight-formula)).

The colours are mapped through the **whole book's** surprisal percentiles, not
the page's:

| percentile | surprisal | position on the gradient |
| --- | --- | --- |
| p10 | 0.003 bits | 0.00 (pale blue) |
| p50 | 0.126 bits | 0.35 (cream) |
| p90 | 3.261 bits | 0.85 (orange) |
| p99 | 13.408 bits | 1.00 (dark red) |

Using book-wide anchors keeps the colours comparable from page to page. The
heatmap deliberately uses **surprisal only**, not the reader's final weight:
the weight adds punctuation, sentence, and chapter pauses on top, which would
otherwise paint every comma and full stop red.

## What this page shows

The page is the Hatter's evidence from *Who Stole the Tarts?* — a passage with
short dialogue, proper names, and unusual contractions.

- Most words stay pale: the model finds the narration highly predictable
  (median 0.5 bits for the page).
- The hot spots are dialogue openings and rare forms: `"You` (18.6 bits),
  `"Sha'n't,"` (19.0), `"When` (17.8), `miserable` (12.3), and
  `sensation—she` (10.6).
- Common function words sit at 0 bits (`the`, `of`, `to`) even in an unusual
  scene, because the model predicts them from grammar alone.
- Words a reader might expect to be hard are cheap for this model:
  `executed` costs 0.2 bits and `Dormouse` 0.2. *Alice* is a canonical text,
  so the base model has effectively memorised much of it. A book the model has
  not seen — for example a contemporary Spanish novel, where an English-heavy
  model has less exposure — produces visibly more contrast across ordinary
  content words.

The takeaway is that surprisal is **model-relative**, not an absolute measure
of reading difficulty. It is one of three layers in the scorer; word length,
frequency, and punctuation pauses supply the rest.

## How the image was made

1. Score the book with the debug fields enabled:

   ```powershell
   darsvp-score score alice.epub --lang en `
     --model SmolLM3-3B-Base.Q8_0.gguf `
     --debug-fields -o alice.debug.darsvp.json
   ```

2. Take one page from the scorer's authoritative `text` and read the matching
   slice of `debug.surprisalBits`, so word sequence and values line up exactly.
3. Lay the words out on an A5 page with ReportLab, tinting each word's
   background through the gradient above, then render the PDF to PNG at 4×
   for this document.

The page uses the same text, word order, and weights that the Android reader
imports from a `.darsvp.json` file; only the colouring is added for the
illustration.
