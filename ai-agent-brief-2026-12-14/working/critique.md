# Critique

## 1. Unsupported claims

Checked every paragraph in `draft.md` against its citations.

- Abstract: summarizes the four "What moved" items; each factual detail (six issues, 25 seconds, wildcard, double-settle, ERC-1271 rejection, four days unenforced) is backed by a `[^sNN]` ref in the body it summarizes. No bare assertion.
- Introduction: "AP2, ACP, UCP, MPP, and the card networks produced nothing dated inside the window" is a negative claim about absence of coverage, not a citable fact; it is supported by the gaps.md accounting of searches run. Acceptable — stating a search's null result does not need a citation.
- All four "What moved" paragraphs carry `[^s01]`–`[^s05]` on every specific factual claim (bug description, reproduction count, dates, account counts). The interpretive sentences in each paragraph ("a mismatch...", "which points at...", "which says...") are explicitly framed as the reporter's or this brief's own reading, not new factual claims.
- "Why it matters": no new facts introduced beyond the four items; this section is interpretation and is written as such ("says," "is," not a citation-needing assertion).

No must-fix here.

## 2. Citation integrity

- All five `[^s01]`–`[^s05]` refs in `draft.md` and `draft.ko.md` resolve to entries in `working/sources.jsonl`; no orphaned refs, no uncited sources.
- All five source `accessed` dates are 2026-12-14 (today) — well within 90 days.
- HEAD/GET check on all five URLs: all returned HTTP 200.
- Spot-checked quotes against the live `gh issue view` output used to write them (done at collection time): s01, s04, s05 quotes match the issue bodies verbatim or near-verbatim (truncated with `...` where shortened, consistent with how the harness expects a `quote` field to work).

No must-fix here.

## 3. Reasoning gaps

- "Why it matters" draws a causal-sounding claim ("says the review bandwidth and the infrastructure monitoring are two different budgets") from three single-source bug reports in one repository over three days. This is a reasonable editorial read, not a statistical claim, and is hedged as "says" rather than asserted as established fact. Nit, not must-fix — flagged so a future edition doesn't repeat this framing as if it had been confirmed.
- #4700's paragraph correctly declines to call the wildcard behavior a bug outright, noting the counter-evidence (prior regression tests assuming the wildcard) in the same paragraph. Good — no generalization from a single source without the complicating evidence.
- No "most/everyone/no one" claims found in either draft.
- All counts (six issues, 25 runs, 12 accounts, 36 minutes, four days) carry both a number and a timeframe/denominator in the source paragraph.

No must-fix here.

## 4. Missing counter-evidence

- Re-checked all five issues via `gh issue view` immediately before this critique: all five remain OPEN, #4700 has exactly the one comment already quoted in the draft (the counter-evidence about pre-existing regression tests, which the draft already surfaces), the other four have zero comments. No maintainer response, no dissenting view, no rebuttal exists yet to omit.
- Ran one additional web search sweep for independent confirmation or denial of any of these reports (card-network/press coverage of x402 bugs this week); found none, consistent with `gaps.md`'s existing statement that none of today's items has drawn press coverage.

No must-fix here; the single-source nature of every item is already disclosed via `_(unverified — single source)_` markers and the Limitations section.

## 5. Voice

Ran the plain-prose mechanical checks against both drafts.

- **Repeated section formula:** first four words of each "What moved" paragraph differ ("A facilitator that...", "On Solana, a...", "Separately, the public...", "x402's signed-commit..."). No repeated colon-label or formula slot. Korean equivalents also differ in opening structure. No must-fix.
- **Em-dash density:** EN has 5 em-dashes total across a document with roughly 10 paragraphs (not counting headers); checked each location — none exceeds one dash in a single sentence except the two fixed `_(unverified — single source)_` markers (a mandated marker, correctly left alone). KO has 3, same pattern. No must-fix.
- **"rather than" / "이 아니라":** EN uses "rather than" twice, both as real corrections (a deliberate choice *rather than* an oversight; policy-scoped keys *rather than* raw private keys) — not decorative rhythm, and under the document-wide cap read generously. KO uses "이 아니라" once, also a real correction. Nit: could trim the second EN instance, but it's not formulaic repetition of the same clause shape. Nit, not must-fix.
- **Rhyming bullets:** "Signals to watch" originally had two of three bullets opening with "Whether". Fixed — rewrote the first bullet to open with "Which way #4700 resolves" instead. Korean bullets already varied (opens with "#4700이", "퍼실리테이터 팀이", "#4683의"). 
- **Parallel-march closer:** "Why it matters" does not restate each of the four items in matched one-liners; it makes one argument about the gap between code-level review and infrastructure monitoring. No must-fix.
- **Announced significance:** no "taken together," "읽어보면," "결론적으로," or "즉" found in either draft via grep. No must-fix.
- **Mirror translation:** read EN/KO side by side. Korean restructures sentences (e.g., splits/reorders clauses, uses different sentence-final forms, varies "~는다/~이다" endings rather than mirroring English SVO) rather than tracking English 1:1. No must-fix.
- **Structure:** Abstract is faithful to the body (same four items, same emphasis order). Limitations matches `gaps.md`. No emoji or marketing language found. No paragraph exceeds 6 sentences (longest is the #4700 paragraph at 5 sentences). Section lengths track importance: #4700/#4699 paragraph (highest-severity, fund-moving bugs) is longest; #4683 (governance, not yet shown to have caused harm) is comparably sized but focused; all four are proportionate to what's actually known, not padded to match length.

**Must-fix: 0 remaining** (1 found, fixed in this pass: rhyming "Whether" bullets). **Nits: 2** (causal framing in "Why it matters"; "rather than" double use).

## 6. Diagrams

Nothing in this brief describes a message order, state machine, delegation chain, or topology — it is five independent bug reports against one repository. No diagram was added, and none is warranted; adding one here would be decoration. No must-fix, no nit.

## 7. Summary

- **Must-fix: 1 found, 0 remaining** — rhyming "Whether" bullets in "Signals to watch" (EN). Fixed in this revision.
- **Nits: 2** — causal-sounding phrasing in "Why it matters" (left as is, already hedged); double use of "rather than" (left as is, both are genuine corrections not decorative rhythm).
- `validate-report` passes with no warnings.
