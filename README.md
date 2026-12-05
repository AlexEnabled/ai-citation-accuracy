# About 1 AI-sourced claim in 12 cites a page that does not contain it

**[Read the write-up](https://alexenabled.github.io/ai-citation-accuracy/)**

The invented citation is a solved problem — the link 404s and you notice. The one that gets
through is the **real URL whose page does not contain the quote beside it**.

## Measured

Six research questions with canonical, fetchable sources. Two ways of asking, 50 claims. Every
cited page fetched and searched for the quoted span, after folding whitespace, case, smart quotes
and dashes.

| how it was asked | claims | verified | not in the page | verified % |
|---|---|---|---|---|
| a plain prompt that already asks for a URL **and** a verbatim quote | 25 | 23 | 2 | **92%** |
| a full rule sheet: search, fetch, copy verbatim, self-review, delete what you cannot point to | 25 | 22 | 1 | **96%** |

**About one claim in twelve cites a page that does not contain the quote.**

The rule sheet moved 92% to 96% — one claim across 25, which is not a real effect at that sample
size. **You cannot prompt your way out of this.** The claims that fail do so precisely because
the model believes it is quoting correctly; something outside the generating step has to open the
page.

## The archetype

The clearest failure cited `docs.python.org` — the correct page — and quoted a function signature
plus a sentence of documentation. Neither string was on the page. Both had been reconstructed
from memory of what that page looks like rather than copied from it.

## Checking it yourself

The [write-up](https://alexenabled.github.io/ai-citation-accuracy/) has a ~20-line version you
can paste. Two things matter more than they look: a page that cannot be read is **not a pass**,
and **retry before calling a page unreadable** — one brief here scored 1/3 then 3/3 minutes
later purely because two fetches had failed.

## Limits

One model, six questions, 50 claims, one day — the 8% is an order of magnitude, not a constant.
The questions used canonical, easily fetched pages, so harder research would be worse rather than
better. And this checks that the quote is **in** the page, not that the quote **supports** the
claim; a claim can over-reach a quote that is genuinely present, and this passes it.

## The tool

[sourcecheck](https://appenable.gumroad.com/l/sourcecheck) — one Python file, no dependencies,
three verdicts (VERIFIED / NOT FOUND / UNCHECKABLE, and uncheckable never passes), retry, and a
non-zero exit so it gates a script. 29 offline tests. €29, and the method above is free.
