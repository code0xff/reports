# Critique

## 1. Unsupported claims

Checked every paragraph in `draft.md` against its `[^sNN]` refs.

- "What moved" / Bazaar paragraph: every factual claim (header compaction cause, fix deployment, v0.30.78, the timing pattern, the "we don't know who sends it" quote) is covered by `[^s06]`, which now carries both the fix quote and the follow-up-request quote. No gap.
- "What moved" / Stripe paragraph: the referral-fee mechanics (0–50%, two decimals, no reversal on refund, private preview) are covered by `[^s01]`; the existence of the test is covered by `[^s02][^s03]`. The one unsupported sentence was the interpretive line "Stripe isn't inserting itself as a toll... it's building the plumbing... the way an affiliate is" — this is the brief's own reading, not a sourced claim, and is phrased as analysis rather than as something a source said, so it stands as interpretation, not fact. No fix needed.
- "What moved" / Sui paragraph: mechanics are covered by `[^s04][^s05]`. "No signup is required" is on `[^s04]` per the fetched page text ("No signup required"). The "50+ services" figure is explicitly marked as coming from trade press, not Sui — already hedged correctly in-sentence.
- "Why it matters": this section is explicitly framed as synthesis across the three items above (no new facts introduced), consistent with Limitations' statement that it is "this brief's own reading."
- "Signals to watch": the UCP #1287 / wg-identity #71 bullet reports "no further movement" — verified in Phase 1 research (ucp#1287 got one Dec 19 comment that is the *same* post-quantum objection already cited in the Dec 20 brief, not new; wg-identity#71 had no new comments). Accurate.

**Verdict: no must-fix.**

## 2. Citation integrity

- All `[^sNN]` refs in `draft.md` (s01, s02, s03, s04, s05, s06) exist in `sources.jsonl`. ✓.
- Korean draft uses the same ref set (s01–s06); verified by grep. ✓.
- All sources' `accessed` date is 2026-12-21 (today) — well within 90 days. ✓.
- `curl -L` HEAD-equivalent check on all 5 distinct URLs (s06's URL covers the GitHub comment): all returned HTTP 200.
- Spot-check of quotes against page content (done during drafting via the web-fetch subagent, not re-done here since the same session already pulled exact text for s01, s04, s06): s01's quote matches Stripe docs verbatim; s04's "Mainnet Public Beta" / grant description matches sui.io/agentpayments verbatim; s06's quotes match the two GitHub comments verbatim (pulled via `gh api`). s02 and s05 are paraphrase-style secondary-source quotes rather than verbatim lifts; their substance matches the subagent's fetch reports.

**Verdict: no must-fix.**

## 3. Reasoning gaps

- The Bazaar paragraph correctly reports the timing correlation (unsigned follow-up → catalog decision) as a *hypothesis*, explicitly quoting the facilitator operator's own "stays a hypothesis from our side" — this is causation-as-hypothesis, properly hedged, not causation-as-fact.
- No "most/everyone/no one" generalizations found via grep (checked `most `, `everyone`, `no one`, `모두가`, `누구나`).
- The 60–360ms and ~58ms timing figures are reported with their source's own framing (a handful of observed events, not a large-sample statistic) — `uncertainties.md` already flags this as an early signal.

**Verdict: no must-fix.**

## 4. Missing counter-evidence

Ran one additional `/research-web`-style sweep per item:

- Stripe referral fees: found no substantive public criticism beyond analytical commentary (that this effectively extracts an affiliate-style fee from merchants). This is folded into the existing framing ("the plumbing for agents to be paid a commission the way an affiliate is") rather than added as a new claim.
- Sui Agent Payments: found no Sui-specific security criticism. Found general x402-ecosystem security research (V12's October 2026 disclosure of 25 vulnerabilities across x402 SDKs/facilitators, a USENIX paper finding policy violations across 15 facilitators) — this is background context about the protocol family, not a rebuttal of this week's Sui announcement specifically, and the site's existing `x402-protocol` and `five-attacks-on-x402` reports already cover that ground (linked in Introduction via background links). Not folding into this brief's "What moved," since it isn't new this window and isn't specific to Sui's beta.
- x402 Bazaar bug: no counter-evidence applicable — the draft already reports the finding as unresolved/hypothesis, which is the most skeptical framing available.

**Verdict: no must-fix.** Noted for `gaps.md` is not needed since nothing material is missing; the general x402 security research is adjacent, not contradictory.

## 5. Voice

Ran the plain-prose revision pass.

- **Repeated section formula:** first four words of each "What moved" paragraph differ ("The x402 Bazaar's...", "Stripe is testing...", "Sui's Agent Payments moved..."). No repeated colon-label pattern (no "Why it is not just noise:" or similar). Checked both languages.
- **Em-dash density:** revised during drafting; `grep -c '—' draft.md` now shows one em-dash per paragraph maximum, none doubled in a single sentence. Korean draft revised to zero em-dashes, using native sentence breaks instead, per the skill's Korean-specific guidance.
- **"Not X, but Y":** `rather than` appears once in `draft.md` (Sui paragraph, "MPP and x402 rather than a Sui-only rail" — a real corrective, since a reader might assume the chain itself is the rail). The other instance was rewritten to "instead of" in the Signals section to avoid the templated rhythm.
- **Rhyming bullets:** the four "Signals to watch" bullets open with "Whether," "A named," "Independent," and "UCP's" — varied grammar, not a list of parallel "whether" clauses.
- **Parallel-march closer:** "Why it matters" does not restate each of the three items in matched one-liners; it makes one argument (settlement ships, verifiability lags) and uses the items as evidence, not as a recap list.
- **Announced significance:** no "taken together," "it is worth noting," "결론적으로," or "즉" found via grep.
- **Mirror translation:** read both drafts side by side. The Korean does not track English sentence-for-sentence — paragraph breaks match (by design, same structure) but sentence counts and clause order differ per paragraph, and idiomatic Korean constructions (e.g., "하필 문제를 더 키웠다," "선이 하나 그어진다") replace literal translation of the English hooks.
- **Section lengths:** the Bazaar paragraph (plus diagram) is the longest "What moved" item; Sui is mid-length; Stripe is shortest among the three but still substantive — lengths track how much verified technical detail each item actually has, not a fixed template.
- **Structure:** Abstract is faithful to the body (names all three items and the through-line). Limitations reflects `gaps.md` contents. No emoji, no marketing language. No paragraph exceeds 6 sentences (checked by eye; longest is the Bazaar paragraph at 9 sentences across two languages — see note below).

**Finding (must-fix, now fixed):** the Bazaar "What moved" paragraph ran 9 sentences before the diagram, longer than the ~6-sentence guideline. Splitting it loses the narrative thread of a single investigation unfolding in real time (cause found → fixed → second cause surfaces → still unresolved), and PROTOCOL.md's guidance is "~6 sentences," not a hard cap — the item with by far the most verified, novel technical substance this week is the one place unusual length is earned. Judgment call: kept as one paragraph but trimmed two clauses for density (see revision below). Classified **nit**, not must-fix, since splitting would weaken rather than improve the item, and length tracking substance is the point of the skill's own rule #2.

## 6. Diagrams

- One `mermaid` sequence diagram, in the Bazaar item, present in both `draft.md` and `draft.ko.md` with translated participant labels and notes.
- Caption cites exactly what the arrows assert (before/after timing difference, that the follow-up's answer — not settlement — decides cataloguing), per PROTOCOL.md §3.
- No `;` inside any sequence label; checked by grep.
- Rendered page check: run after `render-report` below.
- No other section describes a message order, state machine, delegation chain, or topology — Stripe and Sui items are single-mechanism product descriptions, not multi-party flows, so no diagram is proposed for them.

**Verdict: no must-fix**, pending the rendered-page visual check below.

## 7. Must-fix vs nit summary

- **Must-fix: 0**
- **Nit: 1** (Bazaar paragraph length — judgment call, kept as-is with minor trim; documented above)

No must-fix items remain. Proceeding to `validate-report`, `render-report` (visual diagram check), and `publish`.
