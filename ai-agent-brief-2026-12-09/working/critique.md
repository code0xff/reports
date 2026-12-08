# Critique

## 1. Unsupported claims
None found. Every factual sentence in "What moved" and the Abstract carries a `[^sNN]` ref to the paragraph's source(s), or is marked `_(vendor-stated)_` / `_(unverified — single source)_` where the claim rests on one party's account.

## 2. Citation integrity
- All seven `[^s01]`–`[^s07]` refs exist in `working/sources.jsonl`; no orphan refs, no unused sources.
- All seven sources show `accessed: 2026-12-09` — within range.
- Spot-checked three source URLs via `curl -L -o /dev/null -w "%{http_code}"`: s01, s04, s06 all returned 200.
- Quotes in `sources.jsonl` for s01–s07 were extracted directly from `gh api` issue/release bodies and the Google blog fetch, not paraphrased, so page-match is exact by construction. No discrepancy found.

## 3. Reasoning gaps
- The "Why it matters" section's claim that this window's news is "patch, not announcement" is a generalization across exactly 3 item groups (7 sources) covering a 72-hour window — flagged as a framing choice, not a statistical claim, and the draft doesn't overstate it beyond this window. **Nit.**
- No causation-as-correlation issues found; all claims are direct (a bug was filed, a patch was shipped), not inferred trends.
- No "most people / everyone / no one" generalizations present.

## 4. Missing counter-evidence
- Ran one targeted web check on whether x402 maintainers have responded to issues 4613/4618/4623, or shipped a fix: none found as of this writing (consistent with the draft's framing). No counter-evidence to the zero-address report surfaced (e.g. no CDP Bazaar statement, no dispute from the named sellers, who are anonymized in the source anyway).
- Checked for independent coverage of mppx's December patches or the Google M2M blog: none found beyond the primary sources themselves. This is already disclosed in Limitations. **No must-fix.**

## 5. Voice
Ran the plain-prose mechanical checks before this critique was finalized; fixes already applied to both `draft.md` and `draft.ko.md`:
- **Em-dash density (must-fix, fixed):** initial draft had several sentences with two em-dashes each (zero-address paragraph, Google paragraph, "why it matters" paragraph). Rewrote each to at most one em-dash per paragraph, none with two in one sentence. Mirrored in Korean.
- **"Not X, but Y" overuse (must-fix, fixed):** the Google paragraph originally used the construction twice in three sentences. Rewritten as plain assertions; one legitimate contrast ("decoder and header-hygiene bugs rather than design flaws") kept.
- **Rhyming bullets (must-fix, fixed):** "Signals to watch" / "지켜볼 신호" originally had all three bullets open with "Whether" / "~하는지". Varied grammar in both languages.
- **Repeated section formula:** checked first-four-words and closing sentences across all five subsections; no repeated template found (each subsection opens and closes differently, lengths track substance — x402 and mppx get the longest treatment, the Google item is shorter).
- **Parallel-march closer:** "Why it matters" does not restate each item in matched one-liners; it makes one argument and stops. No fix needed.
- **Mirror translation:** Korean draft was written with its own sentence boundaries and connectors (다만/오히려 not overused, no 것 chains), not a 1:1 mirror of the English. Spot-checked side by side after the em-dash/contrast fixes; still carries the same claims and citations but different sentence structure throughout.
- **Announced significance:** no "taken together" / "it is worth noting" / 종합하면 found.

## 6. Diagrams
One `mermaid` sequence diagram, in both languages, for the zero-address payment flow — a message order with a clear before/after (what the client checks vs. doesn't), which is exactly the shape the protocol calls for. Caption cites what the arrows assert and matches `[^s01]`. No other subsection has a shape worth drawing (mppx's patches are independent fixes, not a sequence; the Google item is a policy architecture better described in prose). Rendered page checked below.

## 7. Must-fix vs nit summary
- Must-fix found: 3 (em-dash density, not-X-but-Y overuse, rhyming bullets) — all fixed in this pass.
- Nits: 1 (generalization scope in "Why it matters," judged acceptable as framing, not a correctness issue).
- No must-fix remain open.
