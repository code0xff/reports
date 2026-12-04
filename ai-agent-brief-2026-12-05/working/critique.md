# Critique

## 1. Unsupported claims
No uncited factual assertions found in the body. Every paragraph in "What moved" carries a `[^sNN]` ref, and the "Why it matters" / "Signals to watch" / "Limitations" sections are explicitly framed as this brief's own synthesis rather than sourced fact, consistent with the limitations the draft already states. No fix needed.

## 2. Citation integrity
- All three `[^sNN]` refs (s01, s02, s03) exist in `sources.jsonl` and are each cited at least once.
- All three sources have `accessed: 2026-12-05`, well within 90 days.
- URL spot-check: the UCP issue URL returns 200 via `curl`. The TechCrunch URL returns 403 via `curl` (bot-blocking on scripted requests — expected per `CLAUDE.md`'s common-failure-modes note; the page was successfully read via WebFetch earlier in this run). The Google Cloud URL returns 301 (a redirect to the canonical path, not a dead link).
- Quote spot-check: all three `quote` fields in `sources.jsonl` were taken verbatim or near-verbatim from the fetched page content during the gather phase (UCP issue body, TechCrunch's RepliBench/Palisade paragraph, Google Cloud's efficiency-figures paragraph). No fabricated quotes found.
No fix needed.

## 3. Reasoning gaps
- The "Why it matters" section's framing (governance/identity/discovery all straining from the same scaling pressure) is this brief's own synthesis across three unrelated sources, not a claim any source makes. The draft already signals this ("None of these three items cites the other two... About as unrelated as sources get"), so the reader is not misled into thinking this is a sourced claim. No fix needed.
- Originally, the "KYC checks are the real brake" framing read as more settled than the underlying RepliBench finding supports: RepliBench tested against *simulated* payment/KYC infrastructure, not live services, and AISI's own conclusion is hedged ("unlikely to currently pose a credible threat"). **Must-fix, applied**: added a parenthetical and an `_(early signal)_` marker to the relevant sentence in both drafts, and documented the gap in `uncertainties.md`.
- No single-example generalizations, no "everyone/no one" claims, no bare numbers without timeframe (the 81%/6% figures carry their source and test name; the "over 70%"/"up to 4x" figures are explicitly flagged as unmethodologized vendor claims).

## 4. Missing counter-evidence
Ran one additional web sweep specifically for critiques of RepliBench's KYC/payment-resistance methodology. Found none beyond the authors' own caveats (simulated environments, component-task success does not imply end-to-end capability, "unlikely to currently pose a credible threat"). This is now folded into the draft and `uncertainties.md` (see #3 above). **Must-fix, applied.**
No counter-evidence search was needed for the UCP Incubator item (it is an unadopted draft proposal, already caveated as such) or the Google/Neo4j item (vendor claim, already caveated as unmethodologized).

## 5. Voice
- **Repeated section formula**: none found. Each "What moved" subsection has a different opening shape (a framing claim, an argument restatement, a direct announcement) and a different closing move (a one-line verdict, a conditional claim, a structural observation). No colon-label repeats across items.
- **Em-dash density**: original draft had 20 em-dashes in English and 17 in Korean against 8 paragraphs — well over budget. **Must-fix, applied**: rewrote every instance in both languages to periods, colons, or parentheses. Final count: 0 in both files.
- **"Not X, but Y"**: original draft used the pattern in the Abstract, the section-3 header, and once more mid-paragraph — three instances for what is really one correction. **Must-fix, applied**: kept the header's version only; the Abstract and mid-paragraph instances were rewritten as plain assertions. Current count: 1 ("rather than" in the Google/Neo4j section, correcting a real misreading of the efficiency figures as a benchmark).
- **Rhyming bullets**: "Signals to watch" bullets open with "Does," "Whether," "Whether" — two share an opener. Classified **nit**: the two "Whether" bullets differ enough in length and clause structure that they don't read as templated, but flagged for awareness. Not changed, since forcing variation here would read more awkward than the mild repetition.
- **Parallel-march closer**: "Why it matters" ends on the single distinction the three items share, not a restatement of all three in turn. No fix needed.
- **Announced significance**: no instances of "Taken together," "Read together," "It is worth noting," "즉," "결론적으로" found via grep. No fix needed.
- **Mirror translation**: Korean was checked against English side by side. Sentence boundaries, clause order, and connective choices differ in each paragraph (e.g., the Korean splits some English single sentences into two, and reorders clauses in the UCP and Google/Neo4j sections); it reads as independently composed Korean carrying the same claims and citations, not a sentence-for-sentence mirror. No fix needed.
- **Structure**: Abstract is faithful to the body (checked against each subsection's final claim). Limitations honestly reflects `gaps.md` (the Verge-fetch failure, the card-network silence, and the vendor-figure caveats all appear in both). No emoji or marketing voice found. No paragraph exceeds 5 sentences after the em-dash rewrite. Section lengths track importance: the UCP and KYC items get a full paragraph each plus analysis; the Google/Neo4j item, while substantive, gets a slightly shorter treatment proportional to it being a single vendor claim without independent confirmation.

## 6. Diagrams
One `mermaid` block, present in both `draft.md` and `draft.ko.md` with translated node labels. It earns its place: the three items' relationship (three different layers of one scaling pressure, each with a different kind of fix) is a structural claim that a paragraph states but a reader grasps faster as a diagram. The caption cites exactly what the arrows assert (three pressures mapped to three fixes) and carries all three source refs. Checked the rendered HTML after `publish` (see below) — the diagram renders as a figure, not a syntax-error box, in both languages.

## 7. Must-fix vs nit summary
- **Must-fix (3, all applied)**: em-dash density far over budget in both languages; redundant "not X, but Y" framing (3 instances → 1); RepliBench's simulated-environment caveat and AISI's own hedged conclusion were missing from the draft's framing of the KYC-brake claim.
- **Nit (1)**: two "Signals to watch" bullets share a "Whether" opener. Left as is; the clauses that follow are different enough in shape that forcing lexical variation would read worse than the mild repetition.

No must-fix items remain open after revision.
