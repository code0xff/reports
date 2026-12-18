# Outline

1. Abstract
2. Introduction — window covered (2026-12-16 through 2026-12-19), standing beat
3. What moved
   - x402: three SDKs, three different error codes for the same unsupported-version/scheme/network case (#4783)
   - x402: delivery-recovery extension proposal, under active multi-contributor design debate (#4774)
   - x402 wg-identity: two concrete Evidence Chain RFP submissions — a live reference service, and GoDaddy's ANS-based offer-signer check (#66, #70)
   - A2A: skill-outcomes proposal splits "agent's claim" from "verified evidence" by design (#2670)
   - Google ships a managed A2A proxy inside Gemini Enterprise — real production traffic, with its own version/endpoint sharp edges (dev blog, 2026-12-17)
4. Why it matters — A2A is now carrying real production traffic (Google's proxy) at the same moment two neighboring specs (UCP's message-signing gap, A2A's own skill-outcomes split) are still deciding what evidence travels alongside a call; x402 keeps producing both the plumbing gaps (error-code parity) and the accountability layer (evidence-chain submissions) in parallel
5. Signals to watch
6. Limitations
