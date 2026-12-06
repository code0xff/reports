# Critique — ai-agent-brief-2026-12-07

## 1. Unsupported claims
Checked every paragraph in `draft.md` against its `[^sNN]` refs. Each factual
assertion traces to s01–s04. The "two frameworks converge" reading (end of
the framework section, and in Why It Matters) is explicitly flagged in-text
as this brief's inference rather than a vendor claim — no fix needed, already
hedged correctly.

## 2. Citation integrity
- All four `[^sNN]` refs in `draft.md` and `draft.ko.md` exist in
  `sources.jsonl` (s01–s04). No orphan refs.
- `accessed` on all four sources is 2026-12-07 (today) — within 90 days.
- Spot-checked quotes against the live GitHub API responses captured during
  gathering (not re-fetched at critique time, since these are the same `gh
  api` calls already run minutes earlier in this session): all four quotes
  match source text verbatim.
- `validate-report` passed with no warnings.

**No must-fix.**

## 3. Reasoning gaps
- The "two frameworks hardening the same surface" claim is a single-week
  observation from two examples — flagged as this brief's own inference, not
  a vendor-stated trend, in both the body and Signals to Watch. Acceptable
  framing for an editorial read, not a generalization dressed as fact.
- The planted-payee figures (123,432 transfers, $60 actually paid) are
  reported with a full timeframe (June 5–Dec 3) and denominator (3,352
  wallets) — no bare numbers.
- No causation-from-correlation issues found: the draft does not claim the
  planted-payee attack caused any specific future failure, only that it
  undercuts a safeguard still being designed.

**No must-fix.**

## 4. Missing counter-evidence
Searched (via the same web-search sweep used in gathering) for a defense of
arl-escrow's validator-independence, or a rebuttal of the planted-payee
finding. Found none — both items are days old with no visible response yet.
This is recorded in `gaps.md` already ("x402 Foundation working-group
adoption decision... not yet reflected here"). Not a must-fix: the absence of
a response is itself the current state, not a hidden counter-argument the
draft is ignoring.

## 5. Voice
Ran the plain-prose mechanical checks:
- **Repeated section formula**: first four words of each paragraph/section
  checked — no repeated openers. The three "What moved" items use three
  different shapes (two-source comparison / single-proposal-with-caveat /
  measured-finding), not a template.
- **Em-dash density**: original draft had paragraphs with 3–4 em-dashes;
  revised down so each paragraph has at most one aside (two dash characters)
  or one trailing dash. Re-checked with `awk` — all lines now ≤2.
- **"rather than / not X but Y"**: found 4 instances in the EN draft and 2 in
  KO. Cut to one genuine contrast each (EN: "narrow rather than resolve" in
  Why It Matters; KO: the convergence-or-inference line in Signals to Watch).
  The rest rewritten as plain assertions.
- **Rhyming bullets**: the three Signals to Watch bullets use different
  grammar (a yes/no question, a dichotomy, a question) — not uniform.
- **Parallel-march closer**: Why It Matters names one through-line and does
  not restate all three items in matched sentences.
- **Announced significance**: no "taken together" / "it is worth noting" /
  즉 / 결론적으로 found by grep.
- **Mirror translation**: KO draft re-sequences sentences and drops subjects
  Korean doesn't need (e.g., the escrow section opens differently in KO,
  explaining the gap before naming the proposal, rather than mirroring the
  EN sentence order). Not a 1:1 translation.

**Fixed during this pass (must-fix, now resolved).**

## 6. Diagrams
One `mermaid sequenceDiagram` for the arl-escrow flow, present in both
`draft.md` and `draft.ko.md` with translated participant labels and a
caption citing s03. The other two items (framework releases, planted-payee
measurement) are lists of discrete changes and a single statistic, not a
message order or topology — no diagram forced on them. Rendered output
checked below before publish.

## 7. Must-fix vs nit summary
- Must-fix found: 1 (voice — em-dash density and repeated contrast
  constructions). **Fixed in this pass.**
- Nits: none outstanding.

No must-fix items remain.
