# Critique

## 1. Unsupported claims

Checked every paragraph in `draft.md`. All factual assertions carry a
`[^sNN]` ref except framing/analysis sentences in "Why it matters" and
"Signals to watch," which are explicitly the brief's own synthesis rather
than new facts — these don't need citations under `PROTOCOL.md` §3. No
fix needed.

## 2. Citation integrity

- All nine `[^s01]`–`[^s09]` refs in `draft.md` exist in `sources.jsonl`;
  no orphaned or missing refs.
- All nine sources show `accessed: 2026-11-29` — within range.
- Spot-checked 5 of 9 URLs with `curl -o /dev/null -w "%{http_code}"`: all
  returned `200`.
- Quotes in `sources.jsonl` for s04–s09 (GitHub PRs/issue) were pulled
  directly from `gh pr view` / `gh issue view` output captured during
  Phase 1/3, not paraphrased — verified against that raw output. Quotes
  for s01–s03 came from a dedicated fetch-and-report pass (web-fetch
  subagent) that quoted the live pages directly. No discrepancy found.

No must-fix.

## 3. Reasoning gaps

- The "Why it matters" section explicitly frames two readings (identity/audit
  rails built ahead of volume vs. three teams solving a problem the market
  hasn't asked for) rather than asserting one as true — avoids false
  causation.
- The $50K/week figure (c03) is given with its timeframe ("six to eight
  months," "per week") each time it's used — no bare numbers.
- No "everyone/no one" generalizations found via grep for "every" / "all" /
  "no one" outside direct quotes.

No must-fix.

## 4. Missing counter-evidence

Ran one additional web search sweep for skepticism of Visa's agent-identity
work generally. Found a relevant, if not CLI-specific, counter-point: Usio's
CEO (quoted in American Banker) and Forkast's analysis of the September 2026
Ant/Visa/Mastercard KYA framework both argue that *knowing* an agent's
identity doesn't establish *trust* that it's doing what the customer asked —
identity and intent are separate problems, and Visa's CLI update addresses
only the former. This is a reasonable nuance but not a rebuttal of anything
asserted in the draft (the draft doesn't claim identity alone solves agentic
commerce trust) and the source isn't dated to this window or specific to the
CLI update. **Not must-fix** — noted here rather than forcing an out-of-window,
not-quite-on-point citation into the draft. No existing finding is
contradicted by anything else found in this sweep.

## 5. Voice

- **Repeated section formula:** checked first four words of every paragraph
  and last sentence of every subsection (see working notes) — no repeated
  opener or closer pattern across items. Each "What moved" item ends
  differently (open question / pointed observation / stated tradeoff).
- **Em-dash density:** 16 em-dashes across 27 paragraphs in `draft.md`
  (~0.6/paragraph), 4 across `draft.ko.md`. Two sentences each use a matched
  em-dash pair as a single parenthetical aside (lines 46-47, 110-111) rather
  than two separate interruptions — acceptable use, not a double-break.
  **Nit, not must-fix.**
- **"rather than" / "not X but Y":** 2 occurrences total in `draft.md`
  ("rather than" at the RPC-trust explanation and the SIWx-fix explanation),
  both correcting a real technical misreading (what the code used to do vs.
  what it does now), not decorative rhythm. 0 in `draft.ko.md` as rhythm;
  the one Korean parallel ("~가 아니라") appears once, same function.
  No fix needed.
- **Rhyming bullets:** "Signals to watch" bullets open with "A second
  outlet," "Whether Visa's," "Whether any other," "Whether UCP's" — three of
  four start with "Whether." Classified **nit**: varies in what follows and
  in grammatical object, but the repeated opener is close to formula.
  Left as-is since rewriting to avoid "whether" for signal-monitoring
  questions would read less precisely; flagged for awareness only.
- **Parallel-march closer:** "Why it matters" ends on one stated tradeoff
  (the two readings) plus a pointed callback to Sheffield's number — it does
  not restate all three items in matched one-liners. No fix needed.
- **Announced significance:** grepped for "Taken together," "Read together,"
  "It is worth noting," "이를 종합하면," "결론적으로," "즉" — zero matches in
  either draft.
- **Mirror translation:** read `draft.ko.md` against `draft.md` side by
  side. Korean restructures sentences (e.g., the Abstract's three items are
  resequenced and re-punctuated, not clause-mapped; "왜 중요한가" opens with
  "세 사례는 서로 조율된 것도, 같은 사건에 대한 반응도 아니지만 결은
  같다" rather than a literal mirror of "None of these three groups
  coordinated..."). Reads as Korean prose, not translationese. No fix
  needed.

**Must-fix: 0. Nits: 2** (matched em-dash pairs; "Whether"-led bullets).

## 6. Diagrams

None of the three items describes a message order, state machine,
delegation chain, or topology clean enough to be clearer as a diagram than
as prose:
- Visa CLI item is a two-step identity/payment split, describable in one
  sentence each; a diagram would show two boxes and an arrow and add
  nothing a sentence doesn't.
- x402 item is "read receipt events instead of re-querying a node" — a
  single comparison, not a multi-step flow.
- UCP item is a proposal for four record fields, not a process.

No diagram added. Confirmed by the "delete it — does the reader lose
anything?" test: nothing has a shape worth drawing this edition.

## 7. Must-fix vs. nit summary

- **Must-fix: 0**
- **Nits: 2** (matched em-dash pairs are stylistically fine but noted;
  three "Whether"-led bullets in Signals to Watch, left as-is for
  precision)

`validate-report ai-agent-brief-2026-11-29` passed with no warnings.
