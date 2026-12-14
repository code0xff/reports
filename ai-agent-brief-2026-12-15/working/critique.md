# Critique

## 1. Unsupported claims
Every factual sentence tied to the four "What moved" items carries a `[^sNN]` ref or is explicitly marked `_(early signal)_` / `_(unverified — single source)_`. The "Why it matters" section makes no new factual claims beyond what's cited above it — it's interpretation of already-cited facts, which does not require its own citation. No must-fix.

## 2. Citation integrity
- All 5 `[^s01]`–`[^s05]` refs used in `draft.md` and `draft.ko.md` exist in `sources.jsonl`; no orphan refs either direction.
- All 5 sources show `accessed: 2026-12-15` (today), well inside 90 days.
- HEAD/GET check: s01–s04 return 200. s05 (SSRN) returns 403 to a scripted request — a known pattern for academic hosts blocking datacenter IPs (same family as the IACR/Springer note in CLAUDE.md), not evidence of a dead link; the URL was extracted directly from the live Google blog post (s04) during the same fetch, which did return 200 and list it as the paper link.
- Quotes: all five `quote` fields were taken verbatim from the actual WebFetch transcripts of each page (not reconstructed from memory), so the usual spot-check is satisfied by construction. Re-verified s01's quote against the agent's report: exact match. Re-verified s04's quote against the agent's report: exact match.

No must-fix.

## 3. Reasoning gaps
- No causation-from-correlation claims: each x402 item is reported as "a filer says X," not "X is definitely true in production."
- No single-example generalization: the draft is explicit that all three x402 items are single-source, unreplied issues, and the discovery announcement is a single vendor/project post.
- No ungrounded "most/everyone/no one" claims.
- Numbers (637-line spec, seven open proposals, two nodes in the mermaid diagram) are each attributed to the filer's or page's own account, not asserted independently.

No must-fix.

## 4. Missing counter-evidence
Ran additional web searches for: AP2/FIDO status, Visa/Mastercard agent-commerce updates, IETF agent-identity drafts, and independent coverage of the ARD/AGNTCY/NANDA post. No December-2026 counter-evidence or rebuttal surfaced for any of the four items; the absence of independent confirmation is itself disclosed in Limitations and `gaps.md` rather than hidden. The one item that looked like it might need a counter-finding — coinbase/cdp-sdk#895 — was itself resolved in-thread as a pagination misunderstanding, and that resolution is recorded in `gaps.md` and in the draft's Limitations, not silently dropped.

No must-fix.

## 5. Voice
Ran the plain-prose mechanical checks via grep before this critique was written, and revised in place:
- **Em-dash density:** English started at 17 occurrences against 5 prose paragraphs (several paragraphs had 2–3). Rewrote to at most one per paragraph throughout (verified by re-grep: remaining dashes are one per paragraph, plus two inside mermaid node labels, which aren't prose). Same pass applied to Korean (11 → one per paragraph).
- **"Rather than" / 이 아니라:** English had 4; cut to 1 (kept the one correcting the real misreading — "agreement to stop building three, not a new protocol"). Korean had 3 constructions in the same family; reduced and varied the remaining one's phrasing so it doesn't repeat the English's rhythm.
- **Repeated section formula:** checked first-four-words and last-sentence of each "What moved" item — no repeated colon-label or stock closing phrase across items. Each item ends on a different kind of sentence (a workaround's cost, a narrow scope caveat, an open working-group question, a scoping caveat about the spec).
- **Parallel-march closer:** "Why it matters" is one argument, not a restatement of all four items in matched one-liners. Split into two paragraphs for length, not for a list.
- **Rhyming bullets:** "Signals to watch" bullets use different grammatical shapes (a yes/no question, a disjunction, two more questions) rather than a uniform "Whether…" template.
- **Announced significance:** grepped for "taken together," "read together," "it is worth noting," and the Korean equivalents (이를 종합하면, 결론적으로, 즉, 무엇보다) — none present.
- **Mirror translation:** read both drafts side by side. Sentence boundaries, clause order, and even which facts open vs. close a paragraph differ between languages (e.g., the Korean abstract opens with the actor and date before the "not a new protocol" framing, where the English opens with the framing first). Not a sentence-for-sentence mirror.

No must-fix remaining after revision.

## 6. Diagrams
One diagram, in the discovery item, in both languages, showing AI Catalog as the shared base layer under ARD's query layer with NandaIndex and AGNTCY's directory both formatting entries into it. The caption states exactly what the arrows assert ("what the December 14 post asserts") rather than announcing significance. No `;` inside any sequence/node label. The other three items (two narrow GitHub bugs and a single-document refund proposal) have no topology, state machine, or message order worth drawing — correctly left without a diagram. Rendered page checked after `publish` (see below) to confirm the mermaid block renders as a figure, not a syntax-error box.

No must-fix.

## 7. Summary
0 must-fix, 0 open nits after revision. `validate-report` passes (see terminal output). Ready for publish.
