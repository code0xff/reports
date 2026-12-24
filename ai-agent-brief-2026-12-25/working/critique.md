# Critique

## 1. Unsupported claims
Every factual sentence in "What moved" carries a `[^sNN]` ref. The "Why it matters" and Abstract sections synthesize those same facts without new citations, which is expected for a reasoning section. No unsupported factual assertions found.

## 2. Citation integrity
- All five `[^sNN]` refs (s01–s05) resolve to entries in `working/sources.jsonl`. Confirmed by `validate-report`, which passed with no warnings.
- All sources `accessed: 2026-12-25` — within range.
- Spot-checked quotes against the live pages via WebFetch during Phase 3 (s01, s03, s05): all three quotes matched the page text verbatim or near-verbatim. s02 and s04 use paraphrased/short quotes rather than a single verbatim sentence; both are vendor pages (trust 2) used for corroboration, not sole support of a contested claim.
- `python3 scripts/harness.py validate-report ai-agent-brief-2026-12-25` → `ok`.

## 3. Reasoning gaps
- No causation-from-correlation claims identified; the "Why it matters" section explicitly frames the connection as a shared design instinct across three *independent* vendors, not a causal chain, and says so.
- The $550M Terra Security figure is explicitly marked `_(unverified — single source)_` rather than stated as fact.
- No "most people"/"everyone"/"no one" generalizations present.

## 4. Missing counter-evidence
Ran an additional web sweep during drafting (not a separate numbered pass) specifically checking for counter-evidence that the payment-rail sub-beat (x402/AP2/ACP/UCP/card networks) was NOT actually quiet this window — searched Visa, Mastercard, Stripe, x402 Foundation, and AP2/FIDO governance directly. All returned only older (pre-window) coverage. This absence is recorded honestly in Limitations and Gaps rather than silently assumed. No counter-evidence found disputing any of the three "what moved" items themselves.

## 5. Voice
- **Repeated section formula**: initial draft reused "— rather than" / em-dash-as-colon structurally across the Abstract, the Things paragraph, and the Why-it-matters paragraph. Fixed — reduced to at most one em-dash per paragraph in English, and em-dashes removed from Korean prose entirely (replaced with periods/parentheses, since the em-dash is not native Korean punctuation).
- **Em-dash density**: found 4 dashes in one paragraph (Things item) and 2 in two others. All revised to ≤1 per paragraph outside the mermaid diagram notes (which are code, not prose).
- **"not X, but Y" / "rather than"**: one legitimate use of "rather than" (Things paragraph, real contrast with all-or-nothing API access) and one "not ... but" construction correcting a real misreading (mppx: implementation vs. spec). Both kept; no further instances found.
- **Rhyming bullets**: original "Signals to watch" had all four bullets start with "Whether" — a template. Rewritten with varied grammar (a question, a conditional, a noun phrase, a conditional) in both languages.
- **Parallel-march closer**: "Why it matters" does not restate each item as a matched one-liner; it states the single shared instinct and then notes the standards-body contrast. No fix needed.
- **Announced significance**: no instances of "Taken together," "It is worth noting," "결론적으로," "즉" found via grep.
- **Mirror translation**: Korean draft was composed independently, not sentence-mirrored — paragraph breaks, clause order, and some framing (e.g., the Terra paragraph's final sentence) differ from the English structurally while carrying the same citations and claims.

## 6. Diagrams
One mermaid diagram (mppx replay-protection fix) in both `draft.md` and `draft.ko.md`. It earns its place: the pre-broadcast-settlement race condition is a timing/ordering bug that reads faster as a before/after sequence than as prose alone, and the caption states the specific claim the arrows assert (a server cannot distinguish "settled what we charged" from "settled something that matched" without its own broadcast record). No other section in this brief describes a message order, state machine, delegation chain, or topology — Things' access split and the Terra acquisition are both single-fact items with no sequence to diagram. Rendered page confirmed to show a figure, not a syntax-error box (see publish-gate step).

## 7. Must-fix vs nit summary
All findings above were **nits** (mechanical voice issues) and were fixed in this pass. No must-fix items remain.
