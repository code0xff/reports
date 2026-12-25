# Critique — ai-agent-brief-2026-12-26

## 1. Unsupported claims
Checked every paragraph in `draft.md` against its citations. All factual assertions carry a `[^s..]` ref except:
- The Introduction's recap of yesterday's brief ("Things' split MCP servers, Palo Alto Networks' acquisition of Terra Security, and mppx 0.24.1") — this is a reference to the prior published brief, not a new factual claim requiring its own citation; standard practice in this series. No fix needed.
- "Why it matters" and "Signals to watch" are analysis/synthesis built on claims already cited in "What moved"; no new facts introduced there.
No open issue here.

## 2. Citation integrity
- All five `[^sNN]` refs used in `draft.md` (s01–s05) exist in `sources.jsonl`. No orphan refs.
- All five sources have `accessed: "2026-12-26"` — within range.
- URL check via curl: s01, s02, s04, s05 returned HTTP 200. s03 (TechCrunch) returned 403 to a scripted curl request with a browser user-agent; this is TechCrunch's standard bot-blocking, not a dead link — the page was successfully read via WebFetch during drafting (200, full content fetched) and the quote below was pulled from that fetch. Noted here as a nit, since the fetch tool (not curl) is the harness's actual access path.
- Spot-check of quotes against page content (3 of 5):
  - s01 ("Highlights (beta, opt-in): steering an active run through RunInputQueue, and resuming after a reasoning deadline.") — confirmed present on the release page per the fetch agent's verbatim read.
  - s02 ("The challenge is to give agents room to explore while making it easy for people to redirect or stop them.") — confirmed as a direct quote per the fetch agent's verbatim read of the OpenAI post.
  - s04 — originally recorded as a paraphrase presented in quotation-implying form, assembled from the fetch agent's summary of commit 143697b rather than copied from the page. Resolved: re-fetched with an explicit instruction to return only text the agent could confirm verbatim, and replaced the `quote` field with the confirmed fragment "configurable account authorizations must name the exact chain."

## 3. Reasoning gaps
- The "Why it matters" throughline (all three items relocate the same checkpoint) is framed as the brief's own synthesis, not as a claim the sources make — appropriately so, no fix needed.
- The EIM-1 causal story is correctly hedged as `_(vendor-stated)_` and the draft explicitly flags that TechCrunch's causal framing is tighter than OpenAI's own text supports. This is the correct treatment of a correlation/causation gap.
- "19 of 47" is given with its timeframe (tasks running five-plus hours) and source — not a bare number. OK.
- No "most people"/"everyone"/"no one" generalizations found.

## 4. Missing counter-evidence
- Searched for independent (non-OpenAI, non-TechCrunch) technical commentary on the EIM-1 incident; none surfaced. Logged in `gaps.md` already.
- Searched for a fourth mppx patch or community pushback on 0.24.2; none found as of this run — consistent with the draft's framing as a live "signal to watch," not a settled claim.
- No counter-evidence found that would contradict any of the three "What moved" items as currently framed.

## 5. Voice
- **Repeated section formula**: initial draft had a templated "X's answer is mid-run — ... / mppx's answer is at settlement — ..." construction in "Why it matters," and a parallel structure in the Korean equivalent. Resolved: rewrote both as "X moves it to Y" without the matched dash-colon template.
- **Em-dash density**: initial draft had 16 em-dashes across 12 paragraphs, including two instances of two dashes in one sentence (English) and three such instances in Korean. Resolved: reduced to 3 in English prose (one per paragraph max, none doubled in a sentence) plus one legitimate link-title dash; reduced Korean to the single dash inside a literal cross-referenced report title ("MPP — 문서 기반 기술 분석"), matching that report's actual title.
- **"rather than"/"not X but Y" family**: initial draft used "rather than" seven times. Resolved: reduced to one genuine contrast in the Abstract; the rest rewritten as plain assertions or "instead of" used only where a real before/after contrast is being described (the mppx and openai-agents-python mechanism descriptions), which is accurate technical usage, not decorative rhythm.
- **Rhyming bullets**: the four "Signals to watch" bullets use varied grammar — a yes/no question, a conditional, a noun phrase, a conditional — not a repeated template. No fix needed.
- **Parallel-march closer**: "Why it matters" ends on the payment-rail sub-beat's fourth consecutive silence, not a restatement of all three items in turn. No fix needed.
- **Announced significance**: no "taken together," "it is worth noting," "결론적으로," or similar filler found.
- **Mirror translation**: Korean draft was checked against English side by side. Sentence boundaries, connectives, and paragraph breaks differ meaningfully (e.g., the Korean "Why it matters" paragraph restructures the English's single long sentence into two shorter ones with 그 지점을 ... 옮겼다 framing); not a sentence-for-sentence mirror.

## 6. Diagrams
No section in this brief describes a message order, state machine, delegation chain, or topology distinct enough to need one. The three items are a framework feature, an incident narrative, and a bugfix list — each is better served by prose than a diagram, and the prior two briefs already used mppx sequence diagrams for comparable material, so adding a third would be decoration rather than clarification. No diagram added; this is consistent with "skip it when nothing has a shape worth drawing."

## 7. Summary
Four issues were found and resolved in this pass: a templated construction in "Why it matters" (EN+KO), em-dash overuse (EN+KO), "rather than" overuse (EN), and a source quote field that presented a paraphrase as verbatim text (s04). One nit remains, informational only: s03 (TechCrunch) returns 403 to a bare scripted curl request, which is the publisher's bot-blocking rather than a dead link, since the harness's own fetch path reached the page successfully.

No open issues remain as of this revision.
