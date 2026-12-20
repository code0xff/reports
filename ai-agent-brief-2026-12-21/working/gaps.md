# Gaps

- Stripe has not confirmed the referral-fee test publicly; the only reporting is The Information's paywalled article (seen only via secondary coverage) plus Stripe's own developer docs for the underlying mechanism. No merchant has been named as a participant.
- Sui's own product page (sui.io/agentpayments) carries no publish date and does not state a specific number of supported services; the "50+ services" figure comes only from secondary crypto-news coverage (Coinfomania), not from Sui itself.
- The x402 Bazaar discovery bug (#4824) is not closed. The facilitator operator (AgentCoffeeBreak) fixed one confirmed cause (the header/body split) but has not confirmed the second, more consequential hypothesis — that cataloguing is gated on an undocumented post-settlement follow-up request that can itself fail — because "our logs don't identify the caller." Nobody who operates the CDP Bazaar facilitator itself has commented on the thread.
- No independent, non-vendor confirmation was found that Sui Agent Payments' onchain grant mechanism has been used in an actual agent-initiated purchase outside of the vendor's own description.
