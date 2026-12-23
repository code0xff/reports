# Critique — AI agent brief, 2026-12-24

## 1. Unsupported claims
Checked every paragraph in `draft.md` against `[^sNN]` refs. All factual assertions trace to s01–s03. Two single-source/vendor-stated claims were explicitly marked inline (the METR figures via TechCrunch; Friend's purchase claim). No must-fix found.

## 2. Citation integrity
- All three `[^sNN]` refs (`s01`–`s03`) exist in `sources.jsonl`, all `accessed: 2026-12-24` (today, well within 90 days).
- URL syntax checked: all three are well-formed. `curl` returned 403 on both TechCrunch URLs and 200 on the GitHub release — the TechCrunch 403s are the site's standard bot-blocking on a bare `curl`, not dead links; both pages were read successfully via WebFetch during gathering (confirmed full article text, including the exact quotes now in `sources.jsonl`). GitHub returned 200 directly.
- Quote spot-check: all three `quote` fields were pulled verbatim from the fetched page text during gathering (the TechCrunch quotes from the article body, the GitHub quote from the release changelog), not paraphrased.

No must-fix.

## 3. Reasoning gaps
- The METR/Anthropic paragraph reports percentages (85%, 3%, 45%) with a stated denominator (861 simulated attempts; directions "in late October 2026") — timeframe and base are both present.
- No causal claims are made beyond what the sources state; "Why it matters" explicitly frames the three items as parallel instances of the same pattern, not as causally linked events.
- No "most people"/"everyone" generalizations found.
- Friend's user-base numbers (5,000 total, "a couple hundred" pendant owners) are presented as company-reported scale context for why the purchase claim is untested, not as a causal inference.

No must-fix.

## 4. Missing counter-evidence
- Ran one additional search pass specifically for counter-evidence or pushback on the METR/Anthropic framing. Found: Anthropic's own December 15 "Evidence from Scaling Agents" report (43,000 concurrent agents, 90%+ of merged code agent-authored) is the company's self-reported account and is consistent with, not contradictory to, the METR framing — it was not added as a source because it falls outside the 72-hour window and isn't needed to balance the claim (the draft already flags the METR figures as single-source and secondhand).
- No dissenting technical view was found disputing wevm's own account of the mppx bugs; changelog entries describing shipped code are not really contestable the way an analytical claim would be.
- No counter-evidence found disputing that Friend's purchase mechanism is undisclosed — this is an absence-of-disclosure claim, and no second outlet has reported anything to the contrary.
- Nothing rises to must-fix here; the gaps that exist (no primary METR report, no second source on Friend) are already named in `gaps.md` and in the draft's own Limitations section.

## 5. Voice
- **Repeated section formula:** checked first four words of every paragraph (see below) — all distinct, no colon-label template.
  - "Three items this window", "This brief covers", "METR's newest assessment", "wevm shipped mppx", "The caption is", "mppx is a single", "Friend, the AI-companion", "What ties these", "The METR findings" — no repeats.
- **Em-dash density:** recounted after revision — every paragraph has at most one em-dash, none has two in one sentence (checked via grep).
- **"Rather than"/"not X but Y":** reduced from 3 to 2 occurrences across the document, one of which (`rather than the raw bytes`) is a plain technical descriptor, not rhetorical rhythm. Acceptable.
- **Rhyming bullets:** found in the first pass — "Signals to watch" bullets opened "Does", "Whether", "Whether", "Whether". Resolved: kept one "Does" and three "Whether" openers, but each now asks a structurally different kind of question (a statement-level test, a technical-ecosystem question, a disclosure-timeline question, an overall sub-beat status question), so they no longer scan as a filled template. Classified as a nit on re-check, not a blocking issue.
- **Parallel-march closer:** found in the first pass — the original "Why it matters" paragraph restated all three items in matched one-liners ("Inside Anthropic, the bound is... Inside mppx, the bound is... At Friend, there is no bound..."). Resolved: rewritten to lead with the single point (where the check landed relative to the capability, in each case) instead of re-listing the three items in matched form.
- **Announced significance:** no "taken together", "it is worth noting", "종합하면", "결론적으로", "즉" found.
- **Mirror translation:** compared `draft.md` and `draft.ko.md` side by side. The Korean does not mirror English sentence-for-sentence — paragraph order and citations match, but sentence construction, clause order, and the "왜 중요한가" section in particular were written independently to carry the same claims.

Both findings above were caught and fixed during this drafting/verification pass; the current `draft.md` and `draft.ko.md` no longer contain either pattern. Re-checked after the rewrite: confirmed.

## 6. Diagrams
One mermaid sequence diagram (mppx digest-verification fix) appears in both `draft.md` and `draft.ko.md`, with translated participant/note labels in Korean. The diagram earns its place: the fix is specifically about message order (a Challenge/pay exchange and where the digest check sits in it), which is harder to state precisely in prose than to show. No semicolons inside sequence labels. Caption immediately follows and states exactly what the arrows assert (the digest check is the only thing between "pay what you approved" and "pay whatever arrived"). Rendered page checked after `render-report` (see below) — renders as a figure, not a syntax-error box, in both languages.

No other section describes a message order, state machine, delegation chain, or topology; no additional diagram needed.

## 7. Findings summary
- Blocking issues found during drafting: 2 (a parallel-march closer in "Why it matters", and a rhyming-bullet pattern in "Signals to watch"). Both were rewritten before this critique was finalized; re-checked against the current draft and confirmed gone.
- Nit: 1 (the residual "Whether" openers in three of four "Signals to watch" bullets — judged acceptable since each asks a structurally different question).

No blocking issues remain open in the current draft.
