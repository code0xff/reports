# Critique — ai-agent-brief-2026-12-01

## 1. Unsupported claims
Checked every paragraph in `draft.md`. All factual sentences carry a `[^s..]`
ref except framing/transition sentences (e.g., "None of the three talks to
the others") and the "Why it matters" section, which is explicitly flagged
in Limitations as this brief's own synthesis rather than a sourced claim.
No must-fix.

## 2. Citation integrity
- All five `[^s01]`–`[^s05]` refs resolve to entries in `sources.jsonl`; no
  orphan refs, no uncited sources.
- All five sources have `accessed: 2026-12-01` — well within 90 days.
- URL check via `curl -L`: s01, s02, s04, s05 returned 200. s03 (TechCrunch)
  returned 403 to a scripted curl request with no browser UA — TechCrunch is
  known to block bare scripted fetches; the page was already read
  successfully (HTTP 200) via WebFetch during gathering. Not a dead link.
- Spot-checked quotes for s01, s02, s05 against the fetched page content
  recorded during gathering — all three match verbatim. Nit: not
  re-fetched a second time in this pass; low risk given same-day access.

## 3. Reasoning gaps
- No causation-from-correlation claims found; each item is reported as a
  discrete, dated event, not as one causing another.
- No generalization from a single example beyond what's already flagged:
  the "why it matters" synthesis explicitly names itself as editorial
  reading, not a reported fact (see Limitations).
- The AWS "150,000 employees" figure has no independent verification —
  already flagged in `uncertainties.md` as vendor-stated and not restated
  as fact in the draft body (draft only cites preview/launch dates, not the
  usage figure).
- No "everyone/no one" generalizations present.
No must-fix.

## 4. Missing counter-evidence
Ran one additional web sweep on x402's attempt-identity gap vs. the
industry-standard idempotency-key model. Found that the site's own
`five-attacks-on-x402` report (arXiv 2605.11781) already documents a
concrete exploit of exactly this gap (248 grants from one payment). This is
corroborating prior work, not a dissent — added as a cross-link in both
`draft.md` and `draft.ko.md` so the new proposal reads against known
stakes rather than in isolation. No must-fix; this was a gap, now closed.

## 5. Voice
- Repeated section formula: none found. Each "What moved" item opens
  differently and the closing sentences of each subsection do not repeat a
  template phrase (checked via grep on first-four-words and closing
  sentences).
- Em-dash density: 13 em-dashes across ~9 paragraphs in `draft.md`, all used
  as bracketing pairs (≈1 per paragraph) rather than scattered singles. No
  sentence carries two independent dash uses. Acceptable.
- "not X, but Y" / "rather than": reduced to one genuine instance (the
  abstract's framing sentence). Two other instances found in an earlier pass
  were rewritten as plain assertions before this critique was written.
- "Signals to watch" bullets: four bullets, mixed grammar (a question, two
  statements, one two-clause statement) — not rhyming.
- No parallel-march closer: "Why it matters" ends on a specific comparison
  (Google vs. AWS), not a restated list of all three items.
- No "taken together" / "결론적으로" / "즉" significance-announcing found.
- Korean draft checked independently for native phrasing, not sentence-
  mirrored from English: paragraph counts and sentence breaks differ from
  the English version in every section; no `다만`/`오히려` openers, no
  `~라는 점이다` endings (grepped, zero hits).
No must-fix.

## Structure
- Abstract is faithful to the body — matches the three items and the
  identity/attribution framing used in "Why it matters."
- Limitations honestly reflects `gaps.md` (five sources, no card-network
  news, synthesis-not-fact caveat).
- No emoji, no marketing voice.
- No paragraph exceeds 6 sentences (longest is the GKE item at 5).
- Section lengths track substance: the GKE item (most concrete, most
  technical detail) runs longest; the x402 item (thinnest — no discussion
  yet) is shortest.

## 6. Diagrams
No message order, state machine, delegation chain, or topology in this
brief rises to diagram-worthy complexity: the Quick→Kiro hand-off is a
single two-step delegation describable in one sentence, and the GKE
governance mechanism, while technical, is a policy-attribute list rather
than a flow. Considered and skipped — a diagram here would be decoration.
Nit, not must-fix, per PROTOCOL.md's own "skip it on a brief where nothing
has a shape worth drawing" guidance.

## 7. Summary
**Must-fix: 0. Nits: 2** (quote re-verification not repeated a second time;
diagram explicitly considered and skipped). Report is ready for publish.
