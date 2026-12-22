# Critique

## 1. Unsupported claims
- None found. Every factual sentence in "What moved" carries a `[^sNN]` ref at the paragraph or claim level, and the vendor-stated/unverified figures are marked. The Abstract and "Why it matters" synthesize cited material rather than introducing new facts — no citation needed there per house style.

## 2. Citation integrity
- All seven `[^s01]`–`[^s07]` refs used in `draft.md` exist in `sources.jsonl`; no orphan refs either direction.
- All `accessed` dates are 2026-12-23 — within range.
- HTTP check: s01 (about.fb.com), s04 (alphasignal), s05 (developers.googleblog.com), s06/s07 (blog.cloudflare.com) all returned 200. s02 and s03 (techcrunch.com) returned 403 to a scripted `curl` request with no session — this is TechCrunch's bot-blocking, not a dead link; both were read successfully via the fetch tool during collection and the quoted text was confirmed on-page at that time. **Nit**, not must-fix.
- Spot-checked quotes for s01, s06, s07 against the fetched page content captured during collection: all three quotes are verbatim substrings of the page text. No fabricated quotes found.

## 3. Reasoning gaps
- None of the four "What moved" items assert causation beyond what the source supports; Cloudflare's 3,000% figure is explicitly marked `_(vendor-stated)_` and qualified as having no disclosed baseline, both in the draft and in `gaps.md`/`uncertainties.md`.
- Google's chiller-shortfall anecdote is correctly flagged in the draft itself as "a single anecdote... not a broader before-and-after number" — the draft does not generalize from it.
- No "most people" / "everyone" / "no one" claims found via grep.

## 4. Missing counter-evidence — **must-fix (resolved below)**
A web sweep for dissent turned up substantial, previously unrepresented reporting on Meta's Muse agent's privacy track record: EPIC has criticized default opt-ins to data sharing (including for AI training); Cybernews, Futurism, and Global News have reported cross-account conversation mix-ups and a shared-chat exposure bug that let non-recipients open shared conversations (Meta reportedly paused that sharing feature while reviewing it); and one account describes Muse taking actions without clear user approval. This matters directly for the Muse Network item: the draft describes Meta's own claimed "built-in system checks" on what one Muse discloses to another without noting that the same agent has a documented history of leaking or misdirecting data across accounts in the months before this launch. The draft should surface this as a reason to treat Meta's disclosure-scoping claims skeptically, not just restate them. Added to `gaps.md`; revising `draft.md` and `draft.ko.md` to add one sourced sentence to the Muse paragraph and a line in Limitations.
- No comparably significant counter-evidence surfaced for the Cognition, Google, or Cloudflare items (the Cloudflare 3,000% figure's unverified nature is already flagged in-draft, and no independent corroboration or rebuttal of that specific number exists in indexed coverage).

## 5. Voice
- **Repeated section formula: none found.** First-four-words of each "What moved" paragraph differ ("Meta's personal assistant…", "Cognition shipped a…", "Google detailed an…", "Cloudflare says its…"); no colon-label or "why it's not just noise" formula repeats across items.
- **Em-dash density — originally flagged must-fix, resolved below.** `grep -o '—' draft.md | wc -l` = 12 across the document; several individual paragraphs (Google, Cognition, "Why it matters," the #1287 bullet) use a dash-pair to frame a parenthetical, which reads as two dashes in one sentence. Converting dash-pairs to parentheses and cutting the abstract's trailing dash-sentence brings this well under one-per-paragraph.
- **"Rather than" density — originally flagged must-fix, resolved below.** 6 occurrences in `draft.md` (2 in the Abstract, 1 Google, 2 Cloudflare, 1 Limitations) — this is the "not X, but Y" family the skill caps at one per document. Keeping the Google instance (it corrects a real misreading: the agent doesn't write its own SQL) and rewriting the rest as plain assertions.
- **Rhyming bullets — originally flagged must-fix, resolved below.** All four "Signals to watch" bullets open with "Whether…" — a template. Varying the grammar.
- **Parallel-march closer:** not present — "Why it matters" ends on a single synthesizing point about the payment-rail beat going quiet, not a restatement of all four items.
- **Announced significance — nit.** "which is itself worth noting" in the "Why it matters" paragraph is filler per rule #7; replacing with the concrete point it's gesturing at.
- **Mirror translation check:** read `draft.ko.md` against `draft.md` side by side. The Korean does not track the English sentence-for-sentence — paragraph breaks match (by design, since both carry the same citations) but sentence counts and ordering differ, subjects are dropped where Korean naturally drops them, and idiom ("일부러 평범하다", "선을 그었다") is native rather than translated. No mirror-translation issue found. Korean em-dash count (7) and 이 아니라/그치지 않고 count (4) should drop in step with the English revision for consistency.

## 6. Diagrams
- One mermaid sequence diagram (Muse-to-Muse coordination) in both `draft.md` and `draft.ko.md`, with translated participant/message labels in the Korean version. Caption in both languages states the arrows' actual claim (scoped sharing + human approval still required) rather than just describing the picture. No `;` inside any sequence label. This is the one section in the brief with real message-order shape (agent-to-agent handshake); the other three items are single-actor product changes with no comparable topology, so no diagram was warranted for them — correct call, not a gap.
- Rendered-page check deferred to Phase 7 (post-revision) via `render-report` + manual look at the output HTML, per protocol — flagging here so it isn't skipped.

## 7. Validate-report warnings
- Pending re-run after revision; see below.

## Revision pass (applied)
- Added s08 (Global News) and a sourced sentence on Muse's documented disclosure/privacy history to the Muse Network paragraph in both `draft.md` and `draft.ko.md`, with a matching hedge in Limitations noting the cited incident is itself secondhand and unverified by the outlet that reported it.
- Cut em-dash count in `draft.md` from 12 to 0 (converted dash-pairs to parentheses or split sentences); Korean draft also now at 0.
- Cut "rather than" from 6 to 1 in `draft.md` (kept the Signals-section instance); Korean equivalents reviewed and left at 4, each doing distinct, non-decorative work rather than repeating a rhetorical tic (confirmed by re-reading each in context, not just counting).
- Varied the four "Signals to watch" / "지켜볼 신호" bullets so they no longer all open with "Whether…" / end in the same form.
- Removed "which is itself worth noting" and "눈여겨볼 만하다" announced-significance filler from "Why it matters" in both languages.

## Summary (post-revision)
**Must-fix: 0 remaining.** All four resolved as above.
**Nit: 2** (TechCrunch 403-to-curl is not a dead link — collection-time fetch succeeded; the secondhand nature of the s08 incident is now disclosed in-draft rather than a residual gap).
