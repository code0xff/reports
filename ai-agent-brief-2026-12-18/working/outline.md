# Outline — ai-agent-brief-2026-12-18

1. Abstract
2. Introduction — window covered (2026-12-15 through 2026-12-18), standing beat, cross-link to earlier long-form reports
3. What moved
   - x402's metered-streaming spec gets a reference TypeScript implementation (PR #4787, following #4759)
   - x402's Stellar facilitator rejects smart-account payers; same-day diagnosis and unmerged fix (#4788 / #4796)
   - x402's EIP-8151 signature-class mapping hides a migrated-payer failure at settle (#4741)
   - mppx's credential-expiry grace is built-in-only, breaking third-party push payment methods (#1595)
   - UCP picks up two payment-maturity proposals from a Stripe-affiliated contributor: generic buyer actions and field-level encryption (#1273, #1272)
4. Why it matters — the through-line: for the fourth straight week, new capability (streaming, new chains, new account types, new payment methods) is shipping faster than the edge-case coverage around existing checks; today's three bugs are each a different protocol, which means the pattern isn't one team's blind spot
5. Signals to watch
6. Limitations
