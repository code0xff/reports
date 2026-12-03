# Critique

## 1. Unsupported claims

Checked every paragraph in `draft.md` against its citations. All factual assertions in "What moved" carry a `[^s..]` ref. The Abstract and "Why it matters" sections synthesize claims already cited in the body and carry forward their existing refs; no new factual assertions appear there. The Limitations section's source count (eleven) and breakdown (six protocol-repo issues/PRs, three mppx releases, two Google posts) were checked against `sources.jsonl` and match. No must-fix.

## 2. Citation integrity

- All eleven `[^s01]`–`[^s11]` refs resolve to entries in `working/sources.jsonl`; no orphan refs, no uncited sources.
- All eleven sources carry `accessed: 2026-12-04`, well within 90 days.
- Spot-checked 5 of 11 URLs with `curl -L` (s01, s04, s08, s10, s11): all return HTTP 200.
- Spot-checked quotes against fetched page/API content for s01 (GitHub issue body, verbatim match), s04 (GitHub PR body, verbatim match), s08 (GitHub release body, verbatim match), s10 and s11 (fetched via subagent, verbatim match). No mismatches found.

No must-fix.

## 3. Reasoning gaps

- The x402 and UCP items both rely on a single filer's report (one issue author in each case). The draft already flags this with `_(unverified — single source)_`-style hedges in `working/uncertainties.md`; the draft body itself does not overclaim beyond what the filer demonstrated (code citations with line numbers, a reproducible PoC description).
- "Why it matters" draws a two-way distinction (spec-lags-code vs. neither-side-defined-it) from three examples — a generalization, but one explicitly scoped to "this window's items," not a claim about the ecosystem generally. Acceptable as scoped.
- No uses of "everyone"/"no one"/"most people" found via grep, except "most will" (platforms verifying with Standard Webhooks libraries) — a defensible characterization given Standard Webhooks' adoption as a convention UCP itself claims to follow, not an unsupported absolute.
- Google's token-misuse numbers are given with a stated denominator (a vendor A/B test on simulated legal-document traffic) and the draft already notes they may not generalize.

No must-fix.

## 4. Missing counter-evidence

Checked GitHub issue/PR comment threads directly (more targeted than a web search, since these are days-old GitHub threads unlikely to be indexed or discussed elsewhere yet):

- **UCP #1182 (webhook timestamp):** found a substantive comment from a UCP merchant-tooling developer arguing the opposite resolution — keep `Webhook-Timestamp` as event time, add a new `created` field for freshness, rather than redefining the existing header. **This was missing from the draft and is must-fix.** Resolved: added to both `draft.md` and `draft.ko.md` in the UCP webhook item, cited to the same source (s03).
- **x402 #4572/#4573 (Permit2 spec gap):** no comments found disputing the finding; the PR author is credited as co-author alongside the original filer, consistent with a maintainer-accepted fix. No counter-evidence to add.
- **UCP #1166 (checkout_jwt) / AP2 #410, #118:** no comments on #1166 at check time; no dissenting discussion found on AP2 #410 or #118. No counter-evidence to add.
- **mppx and Google posts:** these are shipped releases and vendor posts, not open proposals under debate; no counter-evidence lane applies.

## 5. Voice

Ran the `plain-prose` revision pass on both `draft.md` and `draft.ko.md`.

- **Repeated section formula:** checked first four words of every paragraph and last sentence of every subsection (grep) — no phrase repeats across items. No must-fix.
- **Em-dash density:** found two paired-dash parentheticals creating 2 em-dashes in a single sentence each (one in "What moved" §1, one in §5, one in the Abstract). Rewrote all three as parenthetical commas/parentheses. Fixed, no must-fix remaining — confirmed via re-grep, no paragraph now exceeds roughly one em-dash per 2–3 sentences, and no single sentence carries two.
- **"Rather than" / "not X but Y":** 3 occurrences in `draft.md`, each a distinct, substantive contrast (spec-literal vs. SDK-copied implementation; reject-as-replay vs. accept-as-compliant-retry; spender-field vs. a different address) rather than decorative rhythm. Judged nit-level, not must-fix, since the skill's target is a *repeated* rhythmic tic, not a bounded, meaningful use. One instance ("omitted rather than padded in") was decorative and has been rewritten as a plain assertion.
- **Rhyming bullets:** "Signals to watch" bullets open with "Whether," "A UCP maintainer ruling," "Whether," "Whether" — three of four open the same way. **Must-fix.** Varied: rewrote to mix a question, a conditional, and a direct statement.
- **Parallel-march closer:** "Why it matters" ends on a single distinguishing point about the UCP/AP2 item, not a restated list. No must-fix.
- **Announced significance:** no instances of "Taken together," "Read together," "It is worth noting," "이를 종합하면," "결론적으로," or "즉" found via grep in either draft. No must-fix.
- **Mirror translation:** read both drafts side by side. Korean is restructured per paragraph (different sentence counts and ordering from the English in several items, e.g., the Permit2 and webhook-timestamp sections), not a 1:1 mirror. No must-fix.
- **Section length vs. importance:** the two richest items (Permit2 spec gap, UCP/AP2 binding gap) run longest; the Google Cloud item, the thinnest on independently verifiable detail, runs shortest. Tracks judgment, not uniform.
- No emoji or marketing language found in either draft (grep for common emoji ranges and words like "game-changer," "revolutionary" — none present).
- No paragraph exceeds 4 sentences in the body (checked by eye); none need splitting.

## 6. Diagrams

One mermaid flowchart, in the UCP/AP2 item, present in both `draft.md` and `draft.ko.md` with translated labels. It depicts the three-way serialization ambiguity the paragraph describes (one checkout artifact, three defensible encodings, three different hashes, a binding check that only passes on a coincidence). The caption cites what the arrows assert and carries the `[^s04]` ref. Confirmed via `render-report` that the diagram renders as a figure, not a syntax-error box, in the built HTML for both language pages (see Phase 7 publish log). The diagram earns its place: deleting it would require the reader to track three parallel encode→hash chains in prose alone, which the earlier draft of this paragraph already found cumbersome.

No other section in this brief describes a message order, state machine, delegation chain, or topology with enough structure to warrant a second diagram — flagged and considered, not added (nit-level consideration only, not a gap).

## 7. Must-fix vs. nit summary

- **Must-fix (2), both resolved:**
  1. Missing counter-evidence in the UCP webhook-timestamp item — added.
  2. Rhyming "Whether…" bullets in "Signals to watch" — varied.
- **Nits (2), noted, not blocking:**
  1. Three "rather than" constructions, each independently meaningful — left as is, one decorative instance already rewritten.
  2. Two em-dash-paired parentheticals — already rewritten to parentheses during this pass.

No must-fix items remain after revision.
