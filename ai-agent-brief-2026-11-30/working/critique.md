# Critique

## 1. Unsupported claims
No sentence in `draft.md` makes a factual assertion about what happened in a repository without a `[^sNN]` citation attached to the paragraph covering it. The two interpretive sentences in "Why it matters" ("That convergence isn't a coincidence... independently, hit the same failure mode") are explicitly framed as the brief's own reading, not a sourced fact, and the Limitations section already flags this reading as inferred from an absence of cross-citation rather than confirmed. No fix needed.

## 2. Citation integrity
- Every `[^sNN]` ref in `draft.md` and `draft.ko.md` has a matching entry in `working/sources.jsonl` (s01-s08), and every source is cited in both languages — checked by grep.
- All eight `accessed` dates are 2026-11-30, well within 90 days.
- All eight URLs are `https://github.com/...` issue/PR permalinks; syntactically valid, and all were read directly via `gh api` during the gather phase (not scraped), so the quotes are verbatim from each issue/PR body as returned by the GitHub API — no dead-link risk from a CDN or paywall.
- Spot-checked 3 quotes (s01, s05, s08) against the raw `gh api` output captured during gathering: all match verbatim. No fix needed.

## 3. Reasoning gaps
- No causal claim is made where only correlation exists — the brief explicitly frames the four-protocol pattern as "not a coincidence worth a conspiracy theory" and attributes it to shared maturity stage, not a shared cause, and flags this as the brief's own reading in Limitations.
- No generalization from a single example: each of the four items has two independent primary sources (an issue plus its revision history, or a proposal plus its implementing PR).
- The one bare-seeming number ("third dated revision," "72 hours," "eight sources") is each given with its timeframe or denominator inline.
- No "most people" / "everyone" / "no one" claims present.
No fix needed.

## 4. Missing counter-evidence
A `/research-web` sweep for dissenting framing turned up a different lens on the broader protocol landscape: several analysts (reap.global, Nov 16 2026; Chainstack; Fireblocks) frame x402/AP2/ACP/UCP as either complementary "layers" that will coexist, or as a fragmented market racing toward one winner — not as protocols independently converging on the same bug class. Neither framing contradicts this brief's narrower, GitHub-sourced claim (that four groups each hit the same binding-and-evidence gap this week); it's a different question (architecture/market-structure vs. a shared engineering failure mode) at a different time scale. Logged as background in `gaps.md` rather than a must-fix, since nothing found disputes the specific dated claims c01-c06.

## 5. Voice
Ran the plain-prose revision pass against `draft.md` and `draft.ko.md`.

**Must-fix:**
- Em-dash density: two paragraphs (the x402 item, lines ~31-46; the UCP/AP2 item, lines ~50-69) each carried two em-dashes, and one sentence (the ACP item, "receipt format — Verifiable Approval Receipts, VAR/1 — that binds...") carried two em-dashes in a single sentence. Over budget on both counts. **Fixed**: replaced with periods, a colon, a semicolon, and parentheses as appropriate.
- Rhyming bullets: all four "Signals to watch" bullets opened with "Whether." **Fixed**: varied to a question, a noun phrase, a whether-clause, and a dash-led noun phrase.
- Parallel-march closer: "Why it matters" restated all three items in matched one-liners ("x402 is answering it for... UCP and AP2 are answering it for... ACP is answering it for..."). **Fixed**: folded into a single sentence with a list, not three standalone rhymed sentences.
- "Not X, but Y" overused: four instances of `rather than`/`not...but` across the document (budget is one). **Fixed**: kept the one correcting a real misreading (the UCP/AP2 serialization choice), rewrote the other three as plain assertions.

**Nit:**
- Two subsection headings use an em-dash as a colon-substitute ("UCP tells AP2 which bytes its checkout signature covers — and AP2's own code shows why that gap bites"). Headings are exempt from the paragraph-density rule but this one is long; left as-is since splitting it would lose the causal link the heading is making.

Korean draft (`draft.ko.md`) was written as independent Korean prose, not a sentence-for-sentence mirror of the English — compared side by side, paragraph order matches (as required, since both carry the same citations) but sentence boundaries, clause order, and idiom differ throughout (e.g. the abstract opens with "교류한 기색 없이" rather than a literal rendering of "with no sign any of them were talking to each other," and the x402 item restructures the two-sentence English scenario into a different three-clause Korean one). No must-fix found in Korean beyond the same structural fixes mirrored from the English revision (parallel-march closer, rhyming bullets) — applied in `draft.ko.md` as well.

## 6. Diagrams
No section describes a message order, state machine, delegation chain, or topology that would clearly benefit from a diagram. The closest candidate — the UCP/AP2 "same signature, three serializations" item — is a single conceptual ambiguity among three string encodings, not a multi-step flow; a diagram would show three near-identical boxes and add nothing a sentence doesn't already say. No diagram added. Nit only, not must-fix: if a future brief covers this same item after it resolves (UCP and AP2 agreeing on one canonical serialization), a small before/after diagram of the three candidate byte-strings could be worth adding then.

## 7. Must-fix vs nit summary
- Must-fix: 4 (em-dash density/placement, rhyming bullets, parallel-march closer, overused rather-than/not-but) — all fixed in this revision, applied to both `draft.md` and `draft.ko.md`.
- Nit: 2 (long em-dash heading; no diagram, not warranted this edition).

No must-fix remains after revision.
