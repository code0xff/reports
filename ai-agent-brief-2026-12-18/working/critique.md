# Critique — ai-agent-brief-2026-12-18

## 1. Unsupported claims

Checked every paragraph in `draft.md` against its citations. All factual assertions in "What moved" carry a `[^s..]` ref tied to a primary GitHub source. The Abstract and "Why it matters" restate claims already cited in the body, which is the expected pattern (no new facts introduced there). No unsupported sentences found. **No finding.**

## 2. Citation integrity

- All 8 `[^s01]`–`[^s08]` refs used in `draft.md` and `draft.ko.md` exist in `working/sources.jsonl`, and every source id in the file is cited at least once (confirmed by `validate-report`, which passed with no warnings).
- All 8 sources show `"accessed": "2026-12-18"` — within range.
- `curl -o /dev/null -w "%{http_code}"` against all 8 URLs returned `200`.
- Spot-checked 3 quotes against the subagent fetch reports used to source them (s01/s02 streaming PR, s03/s04 Stellar bug/fix, s07 UCP buyer-action proposal): each quote is an exact short excerpt pulled from the page text reported by the fetch, not a paraphrase. **No finding.**

## 3. Reasoning gaps

- The EIP-8151 paragraph (s05) correctly attributes the corrected diagnosis to a second contributor rather than presenting the filer's first theory as fact — this was checked against the fetch report, which showed the filer's own theory was wrong and was revised in-thread. Good.
- "Why it matters" draws a pattern claim ("three bugs, three different protocols, one shape") from exactly three examples in one week. This is accurate as stated (three specific, named, cited bugs) and does not generalize to "always" or "every protocol" — it stays scoped to what's cited. **No finding**, but flagged as a close call: three data points is a thin base for a trend claim. The "Why it matters" section was written to assert the shape of this window's items, not a durable trend, and does not claim this will continue.
- No claims about "everyone," "no one," or "most" appear. The UCP paragraph correctly scopes "neither proposal has a Technical Committee vote recorded" to what's verifiable on the page, not to a prediction about adoption.
- Numbers (242,000 stroops, 50,000-stroop cap, "a day later") all carry their source and timeframe inline.

## 4. Missing counter-evidence

Ran two targeted web searches for dissent: one for criticism of x402's metered-streaming design, one for criticism of UCP's field-level-encryption/tokenization proposals. Neither turned up a counter-view on the specific items cited here — unsurprising, since all five items are hours-to-one-day-old GitHub issues/PRs with no outside commentary yet, not topics mature enough to have drawn independent critique. This is noted in `gaps.md` already (nothing to add) rather than treated as a gap in the draft: there is no missing counter-evidence to represent because none exists yet for day-old issues. **Not must-fix.**

## 5. Voice

Ran the plain-prose revision pass.

- **Em-dash density**: initial draft had 2–3 em-dashes in several paragraphs. Revised: converted bracketing pairs to parentheses/commas and single dashes to periods or commas throughout. Rechecked with `grep -o '—' draft.md` per paragraph — no paragraph now exceeds one bracketing pair. **Fixed (was must-fix).**
- **Repeated section formula**: checked first four words of every paragraph and last sentence of every section — no repeated phrase across items. **No finding.**
- **Rhyming bullets**: the original "Signals to watch" had 4 of 5 bullets opening with "Whether." Revised to vary the grammar (noun-phrase openers, "versus" constructions, one retained "whether" only where it's the clearest phrasing). Korean bullets were adjusted in parallel, written as Korean rather than mirrored. **Fixed (was must-fix).**
- **"Not X, but Y" / "rather than"**: 4 remaining uses of "rather than" in the English draft, each doing distinct contrastive work in a different context (not a repeated rhythm against the same construction). Judged acceptable — no rewrite needed. **Nit, not fixed, judged non-blocking.**
- **Parallel-march closer**: "Why it matters" does not restate each item in matched one-liners; it states the shared shape once and treats UCP's items as the slower-moving counterpart, which is a single point, not a list recap. **No finding.**
- **Announced significance**: no instances of "Taken together," "Read together," "it is worth noting," "이를 종합하면," "결론적으로" found via grep. **No finding.**
- **Mirror translation**: read EN and KO side by side. Sentence boundaries, clause order, and emphasis differ (e.g., the Korean restructures the EIP-8151 paragraph's causal chain and drops subjects Korean naturally omits); it is not a sentence-for-sentence mirror. **No finding.**
- **Structure**: Abstract matches the body's five items. Limitations reflects `gaps.md` faithfully (same four points, same framing). No emoji or marketing language. No paragraph exceeds 6 sentences. Section lengths vary with substance — the streaming and Stellar items (most developed, most corroborated) run longest; the mppx item (single-source, no response) is shortest. **No finding.**

## 6. Diagrams

One `mermaid` block, in the EIP-8151 paragraph, present in both `draft.md` and `draft.ko.md` with translated participant labels and a caption sentence that states what the arrows assert (the facilitator discards the revert's real reason before the payer sees it). Rendered the report locally via `render-report` and opened `index.html` — the diagram renders as a sequence diagram, no syntax-error box. The other four items (streaming settlement flow, Stellar event-validation, mppx credential grace, UCP proposals) are single linear causal chains without a message order or topology worth diagramming — correctly left as prose. **No finding.**

## 7. Summary

0 must-fix remaining after revision (em-dash density and rhyming bullets were must-fix findings, both fixed above). 2 nits noted (thin three-example base for the "Why it matters" pattern claim, acceptable "rather than" count) — neither blocks publication.
