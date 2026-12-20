## Abstract

A Bazaar listing bug that had sat unexplained since December 11 got a real answer this week, and the answer undercuts the thing itself: a facilitator fixed one bug that was silently dropping a payment extension from its own header, then found that its own operator can't tell whether a resource gets listed because nobody who runs the catalogue will say what decides it. Meanwhile the settlement side of the beat kept shipping. Stripe is testing a cut for agents that drive a sale, and Sui opened an onchain-enforced spending grant to the public on mainnet. Money moves faster than proof does.

## Introduction

This brief covers 2026-12-18 through 2026-12-21, continuing a standing watch on agent frameworks and tooling, agent-to-agent and agent-to-merchant payment protocols (x402, AP2, ACP, UCP, MPP, L402, Visa's Trusted Agent Protocol, and related work), and agent identity, discovery, and authorization. Background on x402's architecture is in [x402 protocol](../x402-protocol/); on agent-to-agent trust generally, see [Know Your Agent](../know-your-agent-kya/); on card-network agent rails, see [Visa and Mastercard's AI agent push](../visa-mastercard-ai-agent/).

## What moved

The x402 Bazaar's missing-listings problem, open since December 11 and still unresolved as of Tuesday's brief, got real movement this week, in two directions at once.[^s06] A contributor had already shown that the facilitator's `PAYMENT-REQUIRED` header was missing the `extensions.bazaar` field the Bazaar reads for discovery, even though the JSON body carried it. The facilitator's operator confirmed it Thursday: since December 16, the header had been compacted to stay under an 8 KB line limit that some HTTP clients choke on, and the compaction dropped the extensions field along with some descriptive text. That's fixed now, deployed as v0.30.78, with the header carrying the extension verbatim. It closes one real cause. It does not close the bug. A second seller reported the same symptom on two unrelated, parameterized routes, and when the facilitator operator compared timestamps, a pattern emerged: a paid route gets an unsigned, unauthenticated follow-up request 60–360 milliseconds after settlement, and whatever decides whether that follow-up succeeds also decides whether the route gets catalogued. Before a configuration change on the seller's end, those follow-ups came back 400 and the routes stayed off the catalogue; after the change, they came back 402 and every route appeared within about 58 milliseconds. Nobody involved can say who sends that request. "Our logs don't identify the caller, so the validator part stays a hypothesis from our side," the operator wrote. The facilitator that actually runs the Bazaar hasn't shown up in the thread at all.

```mermaid
sequenceDiagram
    participant A as Agent
    participant S as Seller's server
    participant X as Unidentified caller
    participant B as Bazaar catalogue
    A->>S: Paid request, settles
    Note over S: Before Dec 20 fix
    X->>S: Unsigned follow-up, ~60-360ms later
    S-->>X: 400 (missing input)
    S--xB: Route never listed
    Note over S: After Dec 20 fix
    X->>S: Unsigned follow-up, ~60-360ms later
    S-->>X: 402 (valid offer)
    S->>B: Route listed, ~58ms later
```
The caption is the finding itself: nobody in the thread can name who sends the unsigned follow-up, but whatever it is, its answer decides whether the catalogue ever learns the resource exists, not the agent's settlement.

Stripe is testing a way for an AI shopping agent to take a cut of the purchases it drives, The Information reported Thursday.[^s02][^s03] The mechanic is a referral-fee field on Stripe's existing Shared Payment Token: an agent or marketplace attaches a percentage, 0 to 50 with two decimal places, and the fee gets split off at settlement.[^s01] A merchant has to agree to the fee before an agent can buy from them — Stripe isn't inserting itself as a toll on existing agent checkouts, it's building the plumbing for agents to be paid a commission the way an affiliate is. The feature is private preview only, with no named merchants and no public rollout date, and refunding or disputing the underlying purchase does not reverse the fee Stripe already paid out. If an agent's recommendation turns out to be wrong, unwinding that payment is on the parties involved, not automatic.

Sui's Agent Payments moved from an invite-gated feature to an open mainnet beta this week, and the interesting part isn't the chain, it's the trust model.[^s04] Instead of an agent asking for approval on every purchase, an owner funds a shared pool and grants an agent scoped access to it: which services it can buy from, a total budget, a per-payment cap, and an expiry, all enforced onchain at settlement and revocable at any time.[^s05] The product runs on both MPP and x402 rather than a Sui-only rail. No signup is required to try it, and Sui's own page gives no date or service count — the "50+ services" figure comes only from crypto trade press, not from Sui.

## Why it matters

Put the three side by side and a line splits them. Stripe's fee split and Sui's spending grant are both ways of moving money with less friction, and both shipped as working features this week, one gated to private preview, one opened to the public. The Bazaar bug is the opposite kind of thing: it's not about moving money, it's about whether anyone outside the transaction can tell what happened to it, and even the operator closest to the problem can't answer that without data nobody will hand over. A `payTo` field and a catalogue entry carry the same kind of question, does this say what it claims, and this week's evidence is that the industry is answering it for payment rails faster than for the directories meant to make those rails discoverable and auditable. Sui's pitch of "set a grant once, enforced onchain" quietly depends on the same kind of discoverability: an agent that discovers services through a catalogue inherits whatever blind spots that catalogue has, onchain enforcement or not.

## Signals to watch

- Whether the CDP facilitator operating the Bazaar ever joins the #4824 thread to confirm or rule out the post-settlement-follow-up theory, or whether it ages into the backlog the way #4824 almost did before this week.
- A named merchant or publicly disclosed fee range for Stripe's referral-fee test, versus it staying a private-preview rumor into next quarter.
- Independent, non-Sui confirmation that an agent has actually spent from a Sui Agent Payments grant in production, plus a firm service count from Sui itself instead of trade coverage.
- UCP's #1287 thread (the post-quantum gap in its credential-encryption proposal) and wg-identity's unreviewed outside submission (#71) both carried over from last week's brief with no further movement — worth checking again next cycle before calling either stalled.

## Limitations

The x402 Bazaar bug is an ongoing GitHub thread, not a resolved incident; this brief reports the state of the investigation as of December 20, which may have moved again by publication. Stripe has not confirmed its referral-fee test directly — the only reporting is The Information's article, read through secondary coverage, plus Stripe's own documentation of the underlying mechanism it would use. Sui's "50+ services" figure and exact launch date come from trade press, not Sui's own product page, which carries neither. AP2's mandate-lifecycle issues and UCP's identity-scope discussion continued without maintainer response this window and are not re-reported here as "what moved."
