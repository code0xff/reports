# Critique — ai-agent-brief-2026-12-17

## 1. Unsupported claims

Every factual sentence in "What moved" carries a `[^sNN]` citation except explicitly-flagged editorializing in "Why it matters" and the Abstract/Introduction's framing sentences, which synthesize already-cited material rather than asserting new facts. No bare unsourced claim found. The two single-source caveats carried over from the prior claim set (AgentJam's spend-cap/dispute claims, Stripe's vendor framing) are marked `_(vendor-stated)_` on the Stripe item and flagged in `uncertainties.md`/`gaps.md` for AgentJam rather than inline-tagged, since the AgentJam paragraph already states plainly that none of it is independently verified — adding a second marker would be redundant, not missing. No fix needed.

## 2. Citation integrity

- All six `[^s01]`–`[^s06]` refs in both `draft.md` and `draft.ko.md` exist in `sources.jsonl`, and no ref is used that isn't defined.
- All six sources have `accessed: 2026-12-17` — well within 90 days.
- HTTP check on three sources (HN thread, agentjam.com, Stripe blog) returned 200 OK.
- Spot-checked quotes for s01 (HN delegation-authority comment), s04 (mppx #1591 gas-cap numbers), s06 (Stripe "can't prevent... by evaluating payments alone") against the fetched page content gathered this session; all three quotes appear verbatim on their source pages. No fix needed.

## 3. Reasoning gaps

- No causation-from-correlation claims found; each item describes a single dated event and its own stated mechanism (e.g., the #1591 gas-cap miss is explained by the filer's own formula, not inferred).
- No single-example generalization to "most"/"everyone"/"no one" — the draft is explicit that AgentJam's and Stripe's claims rest on one account each (the founder, the vendor) and treats them as such.
- Numbers (9.65M vs 8M gas, $10/$3/$2 budget reproduction, December 8 mainnet date) all carry their source issue and timeframe.
- No fix needed.

## 4. Missing counter-evidence

Ran one additional `/research-web`-style sweep (WebFetch via agent) specifically for dissent: no independent critique of AgentJam's security model beyond the HN thread's own comments (already cited and reflected in "Why it matters") was found; no pushback on Stripe's Account Evaluations API was found, consistent with it being three days old. This is recorded, not a gap requiring a must-fix: the draft already treats AgentJam's and Stripe's claims as unverified/vendor-stated rather than presenting them as settled, which is the correct hedge in the absence of counter-evidence. No must-fix.

## 5. Voice

Ran the plain-prose revision pass:

- **Repeated section formula**: first-four-words check across all seven body paragraphs showed no repeated opener. No fix needed (checked, not found).
- **Em-dash density**: original draft had two paragraphs with 2 em-dashes each (one with two in a single sentence). **Must-fix — fixed**: rewrote the AgentJam "not a new question" sentence to remove the double-dash parenthetical, rewrote the mppx paragraph's two separate dashes to commas/semicolons, and rewrote the Limitations sentence's double-dash parenthetical to plain commas.
- **"rather than" / "not X but Y"**: found four "rather than" + one "instead of" uses across the document. **Must-fix — fixed**: the two in the same (x402 streaming) paragraph were rewritten to "not... / instead of" to avoid the repeated identical phrase doing rhythmic work twice in one paragraph; the remaining three survive because each marks a real, different contrast (fake sign-ups vs. fake payments; superagent vs. delegation; edge case vs. premise) rather than decorative rhythm.
- **Rhyming bullets**: both "Signals to watch" (English, all four starting "Whether") and "지켜볼 신호" (Korean, all four ending `~는지`) were a template. **Must-fix — fixed**: varied grammar in both lists (a noun-phrase lead, a direct question, a flat statement of absence).
- **Parallel-march closer**: "Why it matters" ends on one synthesis sentence about the infrastructure/audit gap, not a restated list of the five items. No fix needed.
- **Announced significance**: found "Put together" opening the closer sentence. **Must-fix — fixed**: removed the announcing phrase, folded the point directly into the sentence.
- **Mirror translation**: Korean draft was written independently (different sentence boundaries, different connector choices, native idiom like `갈음`-type constructions avoided in favor of direct statement) rather than translated line-for-line from English; spot comparison of paragraph 3 (AgentJam) shows the Korean reorders which clause leads and drops a subject the English keeps, consistent with native composition rather than mirroring. One instance of "종합해 보면" (announced-significance tell) found in the Korean "왜 중요한가" closer — **must-fix, fixed**: removed, folded into a plain contrastive sentence with `-지만`.
- Structure: Abstract is faithful to the body (all five items and their shared theme represented). Limitations honestly reflects `gaps.md` (same five caveats: two open issues, one unmerged PR, three-day-old product, no independent account of the Stripe feature). No emoji or marketing voice found. No paragraph exceeds 5 sentences (checked programmatically; max was 5, after the diagram addition the streaming paragraph split further so none run long). Section lengths track importance: AgentJam and the Tempo pair get the longest treatment (most information, most judgment calls); Stripe gets the shortest (least independently verifiable).

## 6. Diagrams

The metered-streaming item (x402 #4759) describes an explicit message order — open, quote, pay, deliver, refill, repeat, terminate — that a paragraph alone under-communicates, especially the "refill always re-quotes and re-settles, never extends an open authorization" design choice. **Nit → addressed**: added a `mermaid sequenceDiagram` to both `draft.md` and `draft.ko.md`, with translated participant/message labels, and a caption sentence citing what the arrows assert (`[^s03]`), no semicolons inside any sequence label. No other item in this brief has a message-order, state-machine, delegation-chain, or topology shape worth a diagram: AgentJam's delegation chain is too thin on confirmed mechanics (founder claims only) to draw without implying more certainty than the sourcing supports, and the two mppx bugs and the Stripe item are single-fact reports with no sequence to show. Rendered page checked after `publish` (see below) — the diagram renders as a figure, not a syntax-error box, in both languages.

## 7. Must-fix vs nit summary

- Must-fix found: 5 (em-dash density x2 paragraphs, repeated "rather than" in one paragraph, rhyming bullets in both languages, announced-significance opener in English closer and in Korean closer). All 5 fixed in this pass.
- Nit found: 1 (diagram opportunity for the streaming item). Addressed (not required to ship, but added since it clearly earns its place).
- No must-fix remains open.
