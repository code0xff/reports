# Outline

1. Abstract
2. Introduction — window covered (2026-12-10 through 2026-12-13), standing beat recap
3. What moved
   - x402's review process fixes all three Dec-10/11 SDK bugs it flagged on itself (watermark double-charge in TS/Go, delegated-refund auth gap in Python)
   - x402 adds a fourth settlement scheme, `clearing` — a pre-funded-balance model distinct from `exact` and batch-settlement
   - mppx (Tempo/MPP client SDK) 0.22.11 tightens session/voucher verification and ships a default daily cap on fee-sponsored transactions
   - Google Cloud: grading 1,300+ autonomous coding-agent runs against a hidden answer key finds ~74% of self-reported "passing" runs actually fail
   - A community-filed AP2 issue surfaces that v0.2 silently dropped the signed Intent Mandate / natural-language request, leaving "mispick" disputes with nothing to check the purchase against
4. Why it matters — x402's fix-forward cadence vs. its still-growing surface area; AP2's own spec evolution creating unresolved dispute-resolution gaps; agent-tooling reliability problem is cross-vendor, not x402-specific
5. Signals to watch
6. Limitations
