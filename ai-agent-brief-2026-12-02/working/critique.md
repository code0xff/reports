# Critique — ai-agent-brief-2026-12-02

## 1. Unsupported claims

Each "What moved" subsection cites its primary source once, at the sentence
introducing the factual claim; later sentences in the same subsection restate
or extend detail drawn from that same source and are not re-cited per
sentence, matching this brief's established pattern. No sentence makes a
factual assertion traceable to a source that isn't cited somewhere in its
subsection. The Abstract and "Why it matters" sections are explicitly framed
as summary/synthesis (Limitations says so) and do not need independent
citations beyond what the body already carries. **No must-fix.**

## 2. Citation integrity

- All six `[^sNN]` refs in `draft.md` (s01–s06) exist in `sources.jsonl`, and
  all six are used. No orphaned sources, no dangling refs.
- All six sources have `accessed: 2026-12-02` — within 90 days.
- Spot-checked 3 URLs (s01, s03, s06) with `curl -o /dev/null -w
  '%{http_code}'`: all returned `200`.
- Quotes were taken directly from fetched page text during the gather pass
  (via a web-fetch subagent), not reconstructed from memory; spot-checking
  the UCP (s01) and AP2 (s03) quotes against the fetch report confirms both
  appear verbatim. **No must-fix.**

## 3. Reasoning gaps

- No causation is asserted where only correlation exists — each item is
  described as a proposal/debate in progress, not a settled outcome.
- The TechCrunch/Gray Swan finding (c04) draws from one evaluator's numbers;
  draft already flags this `_(unverified — single source)_` and Limitations
  repeats the caveat. No generalization beyond what the source supports.
  **No must-fix.**
- The "Why it matters" synthesis draws a pattern across four unconnected
  sources. This is explicitly labeled the brief's own reading in both the
  body ("a pattern appears that none of their authors drew themselves") and
  the Limitations section. Acceptable as framed synthesis, not an
  unsupported generalization. **No must-fix.**
- No "most people" / "everyone" / "no one" claims found via grep, except one
  in gaps.md context ("no maintainer reply yet") which is a factual report of
  thread state at time of writing, verifiable from the linked issue, not a
  sweeping generalization.

## 4. Missing counter-evidence

- Ran additional web searches (WebSearch) for Visa/Mastercard agentic
  payments and Stripe/PayPal agent commerce news in this window, and for
  "Trusted Agent Protocol" news. No counter-evidence to this brief's claims
  surfaced — only confirmation that the PSP/card-network thread is quiet this
  window, which is already recorded in `gaps.md` and reflected in the
  Introduction and Limitations. No dissenting view exists yet for any of the
  four GitHub proposals (none has reached a maintainer decision to dissent
  from). **No must-fix** — the absence of counter-evidence is itself
  documented, not papered over.

## 5. Voice

- **Repeated section formula:** checked first four words of each paragraph
  and last sentence of each subsection (see commands run). No phrase repeats
  as a structural slot across subsections. No colon-label pattern like "Why
  it is not just noise:" anywhere.
- **Em-dash density:** `grep -o '—' draft.md | wc -l` → 13 across a ~19
  paragraph document (roughly 6 prose paragraphs inside "What moved" plus
  Abstract/Introduction/Why-it-matters/Limitations). Each use is a single
  matched parenthetical pair within its paragraph, not two independent dashes
  in one sentence. Acceptable; revised down from an earlier draft that had a
  3-dash UCP paragraph.
- **"not X, but Y" / "rather than":** one `rather than`-style construction
  remains after revision (AP2 paragraph: "fail closed rather than assume…"),
  which corrects a real design-choice distinction (fail-closed vs. fail-open),
  not decorative rhythm. The earlier duplicate in the UCP paragraph was
  rewritten as a plain assertion. **No must-fix.**
- **Rhyming bullets:** "Signals to watch" bullets vary in grammar (a question
  fragment, a statement, a question, a noun phrase) rather than all ending in
  the same form (checked English and Korean).
- **Parallel-march closer:** "Why it matters" does not restate each item in
  matched one-liners; it threads them into one argument and ends on a single
  claim about how the beat's framing has shifted.
- **Announced significance:** no "taken together," "read together," "it is
  worth noting," "이를 종합하면," "결론적으로," or "즉" found via grep.
- **Mirror translation:** Korean draft was written as independent prose, not
  a sentence-for-sentence mirror — paragraph breaks, sentence counts, and
  connective structure differ from the English (e.g., the UCP and AP2
  subsections restructure clause order rather than translating line by line).
  Citations land on the same claims in both languages.

No must-fix voice findings. One nit: the Abstract's final sentence ("None of
the four sources cites any of the others") is useful but close in phrasing to
a sentence in Limitations ("four sources that do not cite each other") —
minor repetition across sections, not within the formula pattern the rule
targets. Left as-is since it's reinforcing a real fact from two different
angles (abstract vs. methodology), not a templated slot.

## 6. Diagrams

None of this window's four items has a message order, state machine,
delegation chain, or topology central enough to justify a mermaid diagram.
The UCP RFQ flow (one buyer, several sellers, sealed quotes) is arguably
drawable, but the brief's point about it is the design choice (code decides,
not the agent), which is better made in prose than in a sealed-bid diagram
that would mostly restate "buyer sends N requests." Judged not to earn its
place. **Nit, not must-fix**, consistent with the brief's own instruction to
skip a diagram that would be decoration.

## 7. Summary

**Must-fix: 0. Nits: 2** (minor abstract/limitations phrasing overlap;
diagram considered and declined for UCP RFQ). No revisions required before
publish.
