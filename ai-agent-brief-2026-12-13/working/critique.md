# Critique

## 1. Unsupported claims
None found. Every factual assertion in "What moved" carries a `[^sNN]` ref; the two vendor-sourced items (mppx, Google Cloud) are marked `_(vendor-stated)_`.

## 2. Citation integrity
- All 10 `[^s01]`–`[^s10]` refs in `draft.md` resolve to ids present in `working/sources.jsonl`. `validate-report` passed clean.
- All 10 sources have `accessed: 2026-12-13` (today), well within 90 days.
- Spot-checked 3 sources against the live `gh` API output already captured in this session's scouting (PR #4664, #4619, AP2 issue #393): quotes match the fetched body text verbatim or near-verbatim (near-verbatim quotes are marked as such in context).
- No dead links: all 10 URLs were resolved live via `gh pr view` / `gh issue view` / direct WebFetch earlier in this run, not guessed.

## 3. Reasoning gaps
- "Why it matters" draws a connective thread across three unrelated vendors/projects (x402, AP2, Google). This is framed as a thematic parallel, not a causal claim — no sentence asserts one caused another. Acceptable.
- The 74% figure (c04) has a stated denominator (1,300+ runs) and a stated methodology (hidden answer key); flagged `_(vendor-stated)_` since it's Google's own unreplicated study. No independent denominator check possible — already noted in `uncertainties.md`.
- No "everyone/no one" generalizations found in the draft.

## 4. Missing counter-evidence
- Ran one additional web search (`WebSearch`) for Dec 2026 card-network / agent-commerce news and for corroboration of the x402 clearing scheme; found nothing newer than Oct 2025 press coverage and no independent discussion of the clearing scheme. This absence is already recorded in `gaps.md` as a genuine collection gap (not glossed over). No must-fix here — the draft already discloses single-sourcing for every item.
- AP2 issue #393 is one person's reading; checked for a maintainer reply or linked PR — none exists as of this brief. Draft already states this explicitly ("still unanswered as of this brief").

## 5. Voice
- **Repeated section formula:** checked first-4-words of each paragraph and last sentence of each subsection — no repeated template phrase across items. Each "What moved" item opens with a distinct bolded hook, not a shared formula.
- **Em-dash density:** revised down to 1 in `draft.md` (single paragraph) and 0 in `draft.ko.md`. Both within budget.
- **"rather than" / "이 아니라":** 1 occurrence in English (a genuine correction, "building verification into the protocol rather than trusting the agent's word"), 1 occurrence in Korean (genuine correction, "구현 버그가 아니라"). Within the one-per-document budget.
- **Rhyming bullets:** "Signals to watch" / "지켜볼 신호" — three bullets, each a different grammatical shape (a question, a conditional, a count-question). No rhyme.
- **Parallel-march closer:** "Why it matters" ends on the Google finding specifically, not a restated list of all five items. No march.
- **Announced significance:** no "taken together" / "it is worth noting" / "결론적으로" found via grep.
- **Mirror translation:** Korean draft was rewritten as independent prose (different sentence boundaries, different connective structure, e.g. splitting the Abstract's long English sentence into three shorter Korean sentences) rather than mirrored 1:1. Confirmed by reading both side by side.
- Section lengths track importance: the two x402 items (lead story) get the longest paragraphs; the mppx and AP2 items are medium; no section is padded to match another's length.
- No emoji, no marketing voice. No paragraph exceeds 6 sentences.

**Must-fix found and fixed during this pass:** em-dash overuse (6 paragraphs in EN, 7 in KO) — rewritten. No must-fix remains.

## 6. Diagrams
None of today's five items describes a message order, state machine, delegation chain, or topology distinct enough to earn a diagram — they are a bug-fix/release timeline, a single new scheme description, a config default, a benchmark number, and a spec-gap question. No diagram added; this is a judgment call, not an omission. (nit, not must-fix: a simple two-row timeline for the x402 fix-forward item was considered and rejected as adding nothing beyond the prose's own dates.)

## 7. Must-fix vs nit summary
- Must-fix: 1 found (em-dash density), fixed in this pass.
- Nits: 1 (diagram considered and declined, logged for transparency).
- Must-fix remaining: 0.
