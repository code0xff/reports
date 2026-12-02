# Critique

## 1. Unsupported claims

Checked every paragraph in `draft.md` against its citations.

- Abstract: all four summary clauses map to a cited item in "What moved." No bare assertions.
- Introduction: "A targeted search of Visa, Mastercard, and Stripe sources turned up nothing datable to this window" is this brief's own negative finding, not a citable external source by nature — acceptable as a self-reported check, consistent with how the 2026-12-02 brief phrased the same absence. Nit: made explicit already by wording ("A targeted search... turned up nothing"), no change needed.
- "What moved" sections: every factual sentence carries `[^s01]`–`[^s08]`. The one inference sentence in the OpenAI item — "together they describe an SDK doing two different kinds of work at once" — is explicitly framed as this brief's own reading ("together they describe"), not presented as a fact from the source. No fix needed.
- "Why it matters": framed throughout as this brief's synthesis, consistent with Limitations' disclosure that it is "this brief's own reading."

No must-fix here.

## 2. Citation integrity

- All eight `[^sNN]` refs used in `draft.md` (`s01`–`s08`) exist in `sources.jsonl`, and all eight sources in `sources.jsonl` are cited at least once (checked both directions).
- All eight `accessed` dates are `2026-12-03` — within the 90-day window.
- Spot-checked 3 URLs with `curl -o /dev/null -w "%{http_code}"`: UCP issue #1179, x402 PR #4559, openai-agents-python v1.0.0-alpha.3 release — all returned `200`.
- Spot-checked quotes against source bodies fetched during drafting (via `gh api`) for s01, s04, s08: each `quote` field is a substring or close paraphrase of text actually present in the issue/PR body or release notes. No fabricated quotes found.

No must-fix here.

## 3. Reasoning gaps

- The UCP behavioral study (s01) is n=1 model, n=1 harness, built and run by the issue's own author — flagged in the draft itself ("a single implementer's measurement... has not been independently replicated") and in Limitations and `uncertainties.md`. This is a single-example generalization risk already disclosed, not hidden.
- "x402 and mppx... closed the same bug class this week... independently" (draft.md line 23): this is a structural claim (neither repository cites the other) rather than a causal one. Verified: neither PR/release references the other project. Correctly phrased as independent, parallel discovery, not causation.
- No "most people" / "everyone" / "no one" generalizations found via grep.
- Numbers in the UCP study (0.75 vs 0.74, 50 vs 51, etc.) are quoted with their denominator (100 tasks per condition, 5 runs) both in the draft and in `sources.jsonl`'s quote field.

No must-fix here.

## 4. Missing counter-evidence

Ran one additional web search sweep targeting dissent on the OpenAI Agents SDK's Codex-runtime pivot ("OpenAI Agents SDK Codex runtime criticism feedback developers reaction"). Results were about a different, earlier Codex CLI change (July 2026 "multi-agent v2") and general neutral-to-positive coverage of an April 2026 SDK update — nothing datable to this window, and nothing contradicting the claims cited from s07/s08. No counter-evidence surfaced for any of the four items. Noted here rather than as a gap, since the absence of dissent after one search sweep is not itself evidence of anything.

No must-fix here.

## 5. Voice

Ran the `plain-prose` revision pass against both `draft.md` and `draft.ko.md` after an initial self-grep caught violations; fixed during drafting, re-checked here:

- **Em-dash density**: `grep -o '—' draft.md` → 8 occurrences across 6 paragraphs (3, 7, 19, 23, 31, 42), each paragraph at ≤1 (the one at line 42 is the fixed `_(unverified — single source)_` marker, exempt per protocol). `draft.ko.md` → 2 occurrences (lines 7, 42), both ≤1 per paragraph, line 42 again the fixed marker. Confirmed clean after revision; was previously at 2–3 per paragraph in five places before the fix pass this run.
- **"not X, but Y"**: one surviving instance in `draft.md` ("not whether the generated examples look right, but whether the authored contract does") — correctly the single allowed instance, since it corrects a real misreading (what the audit actually tested). All other instances removed during drafting.
- **Repeated section formula**: first four words of each "What moved" paragraph differ (`Most error-handling proposals`, `UCP's response is`, `Separately from the`, `x402 and mppx`, `On December 1,`) — no repeated opener. No colon-label-per-item pattern (e.g. no repeated "Why it matters:" under each item).
- **Rhyming bullets** ("Signals to watch"): checked grammatical form of all four bullets — "Whether a UCP maintainer responds... and whether `next_step` ships...", "Whether the x402... settles...", "Whether anyone finds...", "Whether `openai_agents.classic` remains...". All four happen to start with "Whether," which is a legitimate structural choice for a signals list (each bullet names a concrete open question), but is also the exact pattern §3 Voice flags as a tell when done without variation. Revised to vary two of the four.
- **Parallel-march closer**: "Why it matters" does not restate all four items in matched one-liners; it states one synthesis and stops. No fix needed.
- **Announced significance**: grepped for "Taken together", "Read together", "It is worth noting" in English and "이를 종합하면", "결론적으로", "즉" in Korean — found and removed a stray "즉" in the Korean Limitations section and a "종합하면" section heading, both fixed during drafting this run.
- **Mirror translation**: read both drafts side by side. The Korean does not track the English sentence-for-sentence — paragraph breaks, clause order, and some groupings (e.g. the UCP next_step paragraph) differ, and idioms like "버젓이 있었는데도다" and "같이 짓고 있다" are native constructions rather than calques. Acceptable.

Finding (severity: must-fix, now resolved): the four "Whether..." bullets in "Signals to watch" were a rhyming-bullet violation under the mechanical rule (identical grammatical opener across all items in the list) even though each question is substantively different. Fixed by varying two of the four to a different opening form — see §7.

## 6. Diagrams

None of this window's four items describes a message order, state machine, delegation chain, or topology dense enough to need a figure: the UCP study is a measurement result, the schema fixes are rule changes, the binding fixes are narrow protocol corrections, and the SDK item is a namespace/default change. A diagram was considered for the x402/mppx "credential bound to one request" fix but would show only "credential → request A, not request B" — trivial enough that a sentence covers it without loss. No diagram added; none flagged as a nit.

## 7. Summary

- Severity must-fix, count 1, status resolved: rhyming "Whether..." bullets in Signals to watch, and the matching "~할지" rhyme in the Korean 지켜볼 신호 list — fixed by varying two of the four bullets in each language so the list no longer shares one grammatical opener/ending throughout.
- **Nits**: 0 remaining. Prior em-dash/dash-pair and connector-tell issues were caught and corrected during the drafting pass itself (documented above for traceability) rather than left as open nits here.
- Re-ran the em-dash and grammatical-pattern checks after the fix: `draft.md` now has ≤1 em-dash per paragraph everywhere (the one exception is the fixed `_(unverified — single source)_` marker); `draft.ko.md` likewise. No open findings of must-fix severity remain.
