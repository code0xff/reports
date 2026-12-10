# Critique — AI agent brief, 2026-12-11

## 1. Unsupported claims
None found. Every factual sentence in each "What moved" subsection carries a `[^sNN]` ref (directly or via the lead sentence of its paragraph), and the Abstract/Why-it-matters/Signals sections only restate claims already cited in the body. **No must-fix.**

## 2. Citation integrity
- All 7 `[^sNN]` refs used in `draft.md` and `draft.ko.md` (`s01, s02, s03, s04, s05, s06, s07, s08`) resolve to entries in `working/sources.jsonl`. (`s03` was present but uncited before this pass — fixed by adding `[^s03]` at its first mention in both drafts.)
- All 8 sources have `accessed: 2026-12-11`, within the 90-day window.
- Spot-checked 3 URLs with `curl -o /dev/null -w "%{http_code}"`: Stripe Claude Duet post, x402 issue #4663, Google AX post — all returned `200`.
- Spot-checked quotes against the fetched page content from the gather pass: the Stripe, x402, and Google quotes in `sources.jsonl` match what the fetch agents read verbatim from each page. No fabricated quotes found.
- `validate-report` now passes with no `!` warnings (the "s03 never cited" warning is resolved). **No must-fix.**

## 3. Reasoning gaps
- No causation-from-correlation claims found. The "Why it matters" section explicitly declines to draw a causal link between Stripe's growth and x402's bugs ("Neither fact cancels the other").
- Numbers all carry a timeframe and denominator (378% YoY in Q3 2026 vs. a 3,500+-company cohort; 250 trillion tokens in the last week of November vs. the first week of December 2025).
- No "everyone/no one" generalizations found.
- **No must-fix.**

## 4. Missing counter-evidence
Ran a targeted search (Google News RSS) for independent coverage of (a) an x402 batch-settlement security issue and (b) Stripe's "100 fastest-growing AI companies" report. Neither turned up any independent coverage — confirming, not contradicting, what `gaps.md` and the Limitations section already say. No counter-evidence exists to fold in. **No must-fix.**

## 5. Voice
- Checked first-four-words and last-sentence of every "What moved" paragraph: no repeated phrase found across items (each lead sentence names a different actor/action; closers differ: "not a Stripe-specific safeguard," a growth-cohort caveat, "not a pattern yet," "is not yet stated," a framework-vs-hardening distinction).
- Em-dash count: 1 per paragraph throughout `draft.md` (verified with `grep -n '—'`); none has two in one sentence, after two were split into parenthetical commas during drafting.
- `rather than` / "not X, but Y" family: reduced to one real occurrence (the Stripe gating paragraph — "gated rather than autonomous"); the other two instances found in the first pass were rewritten as plain assertions.
- "Signals to watch" bullets: three different grammatical openings ("How long…", "Whether…", "Whether…") — two share "Whether," which is a minor repeat but each clause's content and length differ enough that it reads as three distinct questions, not a template. **Nit.**
- No parallel-march closer: "Why it matters" ends on a single synthesis sentence, not a restated list of the four items.
- No "Taken together" / "Read together" / "It is worth noting" / 이를 종합하면 / 즉 found via grep.
- Korean draft read side-by-side with English: sentence order and grouping differ (e.g., the Stripe-gating sentence restructures the English's em-dash aside into a separate clause; the x402 paragraph reorders "Separately, Python's..." into its own sentence flow rather than mirroring English punctuation); Korean avoids 다만/오히려/이는 as repeated openers and uses 이중 과금, 공정상의 신호 etc. as native phrasing rather than transliteration. Reads as written Korean, not mirror-translated. **No must-fix.**
- Section lengths track importance: the two Stripe items and the x402 item run 4-6 sentences (the most consequential/complex news); the AX and ADK-Kotlin items run 3 sentences each (real but narrower developer-tooling news). Not uniform. **No must-fix.**
- No emoji, no marketing adjectives ("game-changing," "revolutionary," etc.) found.
- No paragraph exceeds 6 sentences (longest, the x402 paragraph, runs 6 — right at the edge, kept because each sentence carries a distinct, cited sub-finding).

## 6. Diagrams
No message order, state machine, delegation chain, or topology appears in this brief — four independent vendor/project announcements and one cross-cutting observation, none of which has a "shape." No diagram added; none should be. **No must-fix.**

## 7. Summary
- **Must-fix: 0** (the one real gap — `s03` uncited — was fixed in this pass, not left open).
- **Nit: 1** (two of three "Signals to watch" bullets both open with "Whether"; acceptable as-is given each reads as a distinct, differently-shaped question, but could vary further in a future revision).

Ready for `publish`.
