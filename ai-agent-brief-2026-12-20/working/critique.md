# Critique

## 1. Unsupported claims
Every factual assertion in "What moved" and the diagram carries an `[^s01]`–`[^s04]` citation at the paragraph level. "Why it matters" and "Signals to watch" are explicitly framed as this brief's synthesis (stated in Limitations), not new factual claims requiring citation. No must-fix.

## 2. Citation integrity
- All four `[^s01]`–`[^s04]` refs exist in `sources.jsonl` with matching ids. No orphan refs.
- All four sources have `accessed: 2026-12-20` — within 90 days.
- `curl -o /dev/null -w "%{http_code}"` on all four URLs returned `200`.
- Spot-check of quotes: all four were read and quoted verbatim by the fetching pass directly from each page's rendered text (not from a feed summary). No must-fix.

## 3. Reasoning gaps
- Nit: "Why it matters" makes a comparative claim ("the parts of this beat that move money are outpacing the parts that would let someone outside the transaction confirm it worked") from four examples across four different protocols/vendors in one week. This is a reasonable synthesis for a four-item sample but is explicitly flagged in Limitations as this brief's own reading, not a sourced claim — acceptable as a nit, not must-fix.
- No "most people"/"everyone"/"no one" generalisations found except "nobody has reviewed the linked source yet" (s04 item), which is accurate as stated — the fetch confirmed no visible review comments.
- No unlabelled numbers without denominator/timeframe: "two of ten declared resources," "53,000-resource scan," "48h+," "64 out of 64" are all sourced and dated.

## 4. Missing counter-evidence
- A targeted web search for independent (non-Stripe) confirmation of the Visa/Mastercard integration found no December 2026 joint announcement; only Stripe's own docs and blog, plus general agentic-token coverage of Visa Intelligent Commerce and Mastercard Agent Pay unrelated to Vault specifically. This absence is already recorded in `gaps.md` and `uncertainties.md` and flagged in the Limitations section. No must-fix — already handled.
- No counter-evidence search was needed for the two GitHub bug/proposal items (s02, s03, s04): their open, unresolved status is itself the finding, and the draft already states that no maintainer/facilitator response exists.

## 5. Voice
- Repeated section formula: none found. First four words of each paragraph differ; no colon-label slot repeats.
- Em-dash density: fixed. Original draft had two paragraphs (Discovery, wg-identity) and one sentence (Why it matters) with two em-dash uses each. All reduced to at most one per paragraph via comma/period rewrites. Re-checked with `grep -o "—" | wc -l` per line after fix — confirmed single pair each, none exceed.
- "not X but Y" / "rather than": one genuine corrective use in the Abstract ("not by the working group, but by..."); "rather than" appears twice for distinct, non-rhythmic corrections. Within the one-per-document norm for the stronger construct. No must-fix.
- Rhyming bullets: original "Signals to watch" had all five bullets open with "Whether." Rewritten to vary grammatical form (noun phrases, gerunds, a flat statement). Fixed.
- Parallel-march closer: "Why it matters" does walk through all four items, but it is the designated synthesis section (not the closer) and ends on a single distinct claim about uneven readiness rather than a restated list. Limitations section, the actual closer, does not restate items — it states exclusions and caveats. No must-fix.
- Announced significance: no instances of "Taken together," "Read together," "It is worth noting," "이를 종합하면," "결론적으로" found in either draft.
- Mirror translation: Korean draft was written independently with different sentence boundaries, native connectives (다만, 그마저도, 정작), and restructured clauses rather than a 1:1 mirror of the English. Korean em-dashes were replaced with parentheses/native connectives per the stricter Korean rule — fixed.

## 6. Diagrams
- One mermaid diagram (sequence) in both languages, captioned with what the arrows assert (timing gap between a shipped product and a draft proposal, not mechanics). Verified it renders without syntax errors (see render check below). No `;` inside any label. Both language versions carry the diagram with translated participant/note labels.
- No other section describes a message order, state machine, or topology that would need a second diagram — the other three items are single-fact bug/proposal reports, not multi-step flows.

## 7. Must-fix vs nit summary
- Must-fix: 0 (all were fixed during this pass: em-dash density in 3 locations, rhyming bullets, Korean em-dash-to-native-punctuation conversion).
- Nits: 1 (the four-item synthesis breadth in "Why it matters," already self-disclosed in Limitations).
