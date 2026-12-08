# Claims

- c01: A live x402 client bug let the default spend-control policy sign a payment authorization toward a zero EVM address, which has already happened with two real CDP Bazaar sellers, not just in theory.
- c02: x402's `@x402/express` middleware could leak an internal control-plane header (`Settlement-Overrides`) to the client on an error path that every other HTTP adapter (hono, fastify) already guards against.
- c03: The AVM (Algorand) exact-payment verifier in x402 rejects a legitimately signed, post-quantum Falcon-signature transaction as unsigned, because the verifier's decoder silently drops the new signature field.
- c04: mppx's December 8 patch releases close three distinct payment-safety gaps: an unauthorized-upgrade credential-reuse bug, an idempotent-replay bypass on Stripe challenges, and a Zone-withdrawal fee that could exceed the client's authorized spending limit.
- c05: Google Cloud's new machine-to-machine access architecture for Gemini Enterprise agents authorizes a programmatic caller via three keyless patterns, explicitly to avoid static API keys as the credential for agent-to-agent calls.
- c06: This window's agent-payments news is entirely bug reports and patch notes on existing rails (x402, mppx), not a new protocol, partnership, or vendor product — a contrast with recent briefs' standards announcements.
