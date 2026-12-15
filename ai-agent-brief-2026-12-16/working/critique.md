# Critique

## 1. Unsupported claims

Checked every paragraph in `draft.md`. All factual assertions about the four GitHub items carry `[^s01]`–`[^s04]`. The Abstract and "Why it matters" restate claims already cited in "What moved" without repeating the footnote, which is standard for a summary section — no new facts are introduced there. One sentence worth flagging: "an earlier implementation attempt apparently risked the shortcut" (mppx item) is the critique-writer's inference from the issue's framing, not a quoted claim; softened to "apparently" in the draft, which is the right hedge. No fix needed.

## 2. Citation integrity

- All four `[^s..]` refs used in `draft.md` (s01–s04) exist in `sources.jsonl`; no orphan refs, no uncited sources.
- All four `accessed` dates are 2026-12-16 — within 90 days.
- HEAD check via `curl -L` on all four URLs returned 200.
- Spot-checked quotes for s01, s03, s04 against the live issue body via `gh issue view --json body`: all three quotes are present verbatim (initial `grep -o` false negatives on s01/s04 were due to backticks in the quoted text breaking the shell pattern, not a text mismatch — confirmed by eye against the raw body).

No issues.

## 3. Reasoning gaps

- The "Why it matters" section's framing (all four items are "the same shape of gap") is an editorial synthesis, not a causal claim; it's labeled as a reading, not presented as the filers' own conclusion. Acceptable.
- The #4740 production-impact account is a single example (one seller, two directories) generalized in the abstract as "a seller who lost money" — scoped correctly to that one seller, not generalized to "sellers" plural. No overreach.
- No "most/everyone/no one" claims found via grep.
- Numbers (26 stale rows, $0.01 vs $0.05, four weeks) all carry their source and timeframe already.

No must-fix items.

## 4. Missing counter-evidence

Re-checked comment counts on all four issues (see below) — no new replies have landed since initial research, so there's no disagreement being omitted. For #4740 specifically, the thread itself is the counter-evidence mechanism: a commenter directly disputed the filer's proposed cryptographic binding (on DNS-only forgery) and the filer conceded the point in-thread; the draft already reports that concession rather than only the original (weaker) proposal. No external rebuttal of the "stale copy" framing was found in a `/research-web` sweep for "x402 payTo stale directory" — this is expected for an issue two days old with no outside coverage, and is already flagged as single-source in Limitations.

## 5. Voice

- **Repeated section formula:** checked first four words of each "What moved" paragraph — all four openers are structurally distinct (a claim about a mechanism, a claim about revision process, a claim about disagreement, a claim about inability). No repeated template found.
- **Em-dash density:** `grep -o '—' draft.md | wc -l` → 4 dashes across 7 body paragraphs (Abstract, Intro, 4 "What moved" items, Why-it-matters), each paragraph has at most one. Within the rule.
- **"not X, but Y" / "rather than":** one instance ("rather than ship a second standard for the same fact") — a real contrast, not decorative rhythm. Within the one-per-document allowance.
- **Rhyming bullets ("Signals to watch"):** four bullets, grammatically varied (two "Whether…", one "Which fix…", one "Whether…" with a different clause structure) — acceptable variation, not a mechanical rhyme; left as is since the content genuinely is four "whether/which" questions.
- **Parallel-march closer:** "Why it matters" ends on a single synthesis sentence, not a restated list of the four items. No fix needed.
- **Announced significance:** no "taken together," "it's worth noting," "즉" used as a significance-announcer (the one "즉" in the Korean draft introduces a concrete consequence — "누구든 ... 결제를 완료할 수 있었다" — not a bare announcement).
- **Mirror translation check:** read `draft.ko.md` against `draft.md` side by side. Sentence boundaries differ throughout (Korean frequently splits one English sentence into two, or merges clauses differently — e.g. the #4740 paragraph's English second sentence becomes two Korean sentences with reordered emphasis). Korean uses natural subject omission and verb-final structure rather than mirroring English syntax. Confirmed as independently composed, not transliterated.

No must-fix voice items. 

## Structure

- Abstract is faithful to the body — covers all four items, no claim introduced that isn't in "What moved."
- Limitations accurately reflects `gaps.md` (AP2/UCP/L402/card networks absence, single-source caveat, two dropped narrower items named explicitly).
- No emoji, no marketing voice.
- No paragraph exceeds 6 sentences (longest is the #4740 item at 6 sentences after the em-dash edit pass).
- Section lengths track importance: the #4740 item (richest thread, concrete harm) is the longest; #342 and #1553 (no comments yet) are shorter. Shape follows judgment.

## 6. Diagrams

No diagram in this brief. All four items are text-based protocol/spec disputes (a DNS record format, a pricing-negotiation state machine with only three terminal states, an idempotency status-code disagreement, a credential-type gap) — none has a topology, multi-hop sequence, or state machine complex enough that prose loses information without a figure. Considered a `mermaid` sequence diagram for #4710's ACCEPT/COUNTER_OFFER/REJECT flow, but it's a single request-response round trip with three possible replies — a sentence already says this fully. Skipping is correct per the "decoration if deleted" test. **Nit, not must-fix**, noted for completeness.

## 7. Summary

**Must-fix: 0. Nits: 1** (diagram-consideration note above, logged but not actionable — no diagram is warranted).

No revisions required before publish.
