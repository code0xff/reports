# Claims — ai-agent-brief-2026-12-07

- **c01.** OpenAI's Agents SDK v1.0.0-alpha.4 (Dec 4) and Google's ADK v2.16.0
  (Dec 3), released a day apart, both harden the same capability — one agent
  delegating a task to another agent or to sandboxed tools — rather than
  shipping it for the first time: OpenAI adds an A2A client plus sandboxed
  MCP servers and schema-validated final answers; Google adds grounding
  verification, an optimizer for agent trees, and bounds/scopes its default
  A2A task store. Neither framework calls this out as a cross-vendor
  coordination, but the two releases converge on hardening the same
  delegation surface independently.
- **c02.** A proposal to add an `arl-escrow` payment scheme to x402 (opened
  Dec 5 by the team running the reference deployment) argues the protocol's
  existing schemes have no way to make payment depend on an independent
  check of delivered work, and offers a scheme that holds funds until staked
  validators vote on a deliverable against a pinned spec. _(vendor-stated —
  the proposer operates the only live deployment and is asking the working
  group to standardize their own scheme.)_
- **c03.** x402 Identity WG members measured 123,432 "planted payee" transfers
  across 3,352 agent wallets between June 5 and December 3, 2026 — zero-value
  or fake-token transfers that write a false entry into an agent's own
  on-chain payment history — which defeats a safeguard still being designed
  (comparing a new `payTo` against previously-paid addresses) before that
  safeguard ships.
- **c04 (why it matters).** Three unrelated items this window — a framework
  capability, a payment-settlement proposal, and an identity threat finding —
  all reduce to the same gap: each adds or needs a check from a party that
  is neither of the two sides transacting, and in every case that third-party
  check does not exist yet outside the proposer's own camp (no cross-agent
  trust protocol for A2A delegation, no neutral validator set yet operating
  for arl-escrow, no shipped fix for planted payees).
