# Critique

## 1. Unsupported claims
Every factual sentence in "What moved" carries a `[^sNN]` ref. The "Why it matters" and Abstract sections synthesize across items without a single supporting citation per sentence by design — this is flagged explicitly in Limitations rather than hidden. No unsupported claims found that needed a fix.

## 2. Citation integrity
- All 7 `[^s01]`–`[^s07]` refs used in `draft.md` exist in `sources.jsonl`, and all 7 are cited (none orphaned).
- All 7 sources show `accessed: "2026-12-19"` — within the 90-day window.
- `curl -o /dev/null -w "%{http_code}"` against all 7 URLs returned `200`.
- Spot-checked quotes for s01 (#4783), s05 (#2670), and s06 (Google blog) against the live pages via a fetch pass; all three quotes are present verbatim.

## 3. Reasoning gaps
- No causation-from-correlation claims found; items are reported as concurrent, not causal, and "Why it matters" is explicit that it is a synthesis, not a claim any source makes.
- No single-example generalization: each claim about an SDK, a proposal, or a proxy is scoped to the specific issue/PR/page cited, not extrapolated to "most" or "all" agent protocols.
- No unscoped numbers: the one concrete figure (A2A protocol version 0.3.0) is a version string, not a statistic needing a denominator.
- No "everyone"/"no one" claims.

## 4. Missing counter-evidence
- Ran one additional web search sweep for Visa/Mastercard/Stripe/PayPal and x402/AP2/ACP/UCP news dated in the window; found nothing contradicting the items reported, and nothing recent enough to add. Recorded in `gaps.md`.
- Checked whether any maintainer had already pushed back on the #4783 SDK-parity framing, the #4774 pushback, or the #2670 claim/evidence split — none found as of the access date; recorded as an open status in `gaps.md` rather than treated as resolved.
- **must-fix, resolved**: initial draft did not note that wg-identity's #66 claim ("already running on Base mainnet with real payments") is vendor-stated with no independent corroboration anywhere in the window. Added the explicit hedge in both the body and `uncertainties.md`.

## 5. Voice
- **Em-dash density (must-fix, resolved):** first draft averaged 2–4 em-dashes per paragraph in several sections. Rewrote to at most one per paragraph throughout `draft.md`; Korean draft had zero.
- **"Not X, but Y" overuse (must-fix, resolved):** English draft had 3 occurrences of `rather than`; trimmed to 1 (the epistemic "asserted rather than confirmed" distinction, which corrects a real misreading risk). Korean draft had 4 occurrences of `이 아니라`; trimmed to 1 (the Abstract's "참조 구현이 아니라 실제 인프라다").
- **Rhyming bullets (nit, resolved):** "Signals to watch" had 3 of 5 bullets opening with "Whether." Varied openers across all five bullets in both languages.
- **Repeated section formula:** checked first four words of every paragraph and the closing sentence of every section — no repeated template found across "What moved" items; each item has a distinct shape and length proportional to its substance (the #4774 and wg-identity paragraphs run longer because there's more active debate to report; the UCP item is a single short paragraph because it's a single unresolved bug report).
- **Parallel-march closer:** "Why it matters" does not restate each item in turn; it states one through-line (A2A's transport maturity outpacing its trust-layer maturity) and ends there.
- **Announced significance:** no instances of "taken together," "it is worth noting," "종합하면," or similar found via grep.
- **Mirror translation:** Korean draft was written as Korean prose, not sentence-aligned with the English — paragraph boundaries, sentence counts, and connective structure differ from the English throughout (e.g., the Abstract splits differently, "Why it matters" uses different sentence breaks).

## 6. Diagrams
One mermaid sequence diagram (the Gemini Enterprise A2A proxy version-mismatch flow) appears in both `draft.md` and `draft.ko.md` with translated participant labels and a translated caption. It earns its place: the section describes a specific message-order failure (client sends old-schema field, proxy returns a misleading error) that is clearer as a diagram than as prose. No `;` inside any label. Rendered `index.html` and `ko/index.html` both show `<pre class="mermaid">...</pre>` with correctly-escaped content (verified via `render-report` output and the harness's own `check_mermaid_blocks` lint, which ran clean in `validate-report`). No other section describes a message order, state machine, or topology that would benefit from a second diagram — the other four items are single-fact issue reports without a shape to draw.

## 7. Must-fix vs nit summary
- Must-fix found: 3 (em-dash density, "not X but Y" overuse in both languages, missing vendor-stated hedge on wg-identity #66). All 3 resolved in this revision.
- Nits found: 1 (rhyming "Whether" bullets). Resolved.
- Must-fix remaining: 0.

`validate-report ai-agent-brief-2026-12-19` passed after revision.
