# Outline

1. Abstract
2. Introduction — window covered (2026-12-13 through 2026-12-16), standing beat
3. What moved
   - x402: a seller-side DNS proof for `payTo`, and the stale-copy problem it doesn't solve (#4740)
   - x402: a negotiation extension for buyer-initiated and volume pricing (#4710)
   - ACP: Delegate Authentication's idempotency rules contradict the two RFCs that cite it as canonical (#342)
   - MPP/Tempo: a configurable-account access key that payment attribution silently drops, defeating sponsorship checks (mppx #1553)
4. Why it matters — each protocol is hitting the same seam (a signature can prove who committed to a fact, not whether a copy of that fact is still true, or whether three sibling specs agree on what a retry means) as it moves from v1 spec to multi-implementer reality
5. Signals to watch
6. Limitations
