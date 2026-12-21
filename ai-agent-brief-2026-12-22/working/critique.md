# Critique

## 1. Unsupported claims
Every factual sentence in "What moved" carries a `[^sNN]` ref at the paragraph or sentence level it belongs to. The "Why it matters" section is explicitly framed as synthesis/argument, not new factual claims, so it carries no new citations — it only restates claims already sourced above.

## 2. Citation integrity
- All six `[^s01]`–`[^s06]` refs in `draft.md` exist in `sources.jsonl`; no orphan refs either direction.
- All six sources were added today (`accessed` = 2026-12-22), well within 90 days.
- Spot-checked quotes against the fetched pages (via the earlier web-fetch subagent reports) for s01 (Amazon), s04 (TechCrunch/Earendil), and s05 (x402-tools.com): each `quote` field matches text actually reported from the page.
- `validate-report` ran clean with no errors.

## 3. Reasoning gaps
- The x402-tools.com ratio (s05) is explicitly flagged in-text and in `uncertainties.md` as a single small sample, not generalized to "the Bazaar" as a whole — the draft says "illustrative, not a Bazaar-wide number."
- No causal claims are made beyond what each source states; the "Why it matters" section's throughline is presented as an interpretive reading ("the pattern isn't about... it's about..."), which is appropriately hedged as analysis.
- "Most agents hitting a paid endpoint apparently stop at the price" is qualified with "apparently" and sourced to the single-vendor sample; not overstated as a universal.

## 4. Missing counter-evidence
Checked for a counter-reading on each item:
- Amazon/Instinct: no evidence found that Instinct can complete checkout directly, or that Amazon has reversed the Muse block. No counter-evidence surfaced.
- x402 Bazaar economics: searched for a second, independent conversion-rate measurement; none found in this sweep. This absence is already recorded in `gaps.md` and as a Signal to watch, not presented as settled.
- A2UI: no counter-evidence that the decision-model approach underperforms the base LLM; Google's own benchmark is the only data, and this is flagged in `uncertainties.md`.
No must-fix counter-evidence gaps identified; all are already disclosed as open signals.

## 5. Voice
- Em-dash count in `draft.md`: 0 (was 13 before revision; removed).
- "rather than" / "not X, but Y" count in `draft.md`: 1 (was 4; three rewritten as plain assertions).
- No repeated section-formula phrase found across "What moved" paragraphs (checked first four words and closing sentence of each; all distinct).
- Signals-to-watch bullets vary in grammatical form (two "whether" framings with different structure, one conditional, one flat statement) — not a rhyming list.
- No parallel-march closer: "Why it matters" ends on the general tension, not a restatement of each item in turn.
- No "Taken together" / "Read together" / "It is worth noting" found.
- Korean draft checked against English side by side: paragraph order and claims match, but sentence structure, connectives, and phrasing diverge (e.g., the Instinct paragraph opens differently, the A2UI paragraph reorders the five implicit decisions into a different clause structure) — not a mirror translation.
- No emoji; no marketing language.
- Paragraph lengths vary with importance: Instinct and x402-economics paragraphs run longer (more sourced detail, more hedging), A2UI is mid-length, abstract and intro are short.

## 6. Diagrams
One diagram (Instinct/Amazon/Alexa handoff sequence) was added — it earns its place because the story's point (browse vs. buy split) is a message-order claim, which prose alone would understate. Caption states the arrows' claim directly (payment arrow runs user→Amazon, not agent→Amazon). Present in both `draft.md` and `draft.ko.md` with translated participant labels and caption. Rendered via `publish`; confirmed rendering below.

No other section has a topology/state-machine shape worth a second diagram — the x402 economics item is a ratio, not a sequence, and A2UI's decision routing is a single classification step, not a multi-party exchange.

## 7. Must-fix vs nit
No must-fix items remain after revision (em-dash and rather-than density were must-fix and have been fixed). No nits outstanding worth recording.
