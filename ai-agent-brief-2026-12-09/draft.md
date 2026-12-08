## Abstract

Nothing new shipped on this beat in the last three days; what moved instead was a round of fixes to things already shipped. Three separate bugs surfaced against x402 this week, one of them already caught paying a seller whose address can't receive the funds.[^s01][^s02][^s03] Wevm's mppx client took three patches in a single day closing gaps that would have let a replayed credential, a retired signing key, or an unbudgeted withdrawal fee slip past the client's own spending limits.[^s04][^s05][^s07] And Google Cloud published the identity side of the same problem one layer up: not whether an agent can pay, but whether the thing calling it is who it claims to be.[^s06]

## Introduction

This is the standing brief on AI agents, developer tooling, and agent payments: frameworks, the rails connecting agents to merchants (x402, AP2, ACP, UCP, MPP, L402, Trusted Agent Protocol and successors), the card networks' and PSPs' agentic-commerce products, and agent identity and authorization. It covers December 6–9, 2026, checked against the fourteen briefs before it. Visa, Mastercard, Stripe, and PayPal again produced nothing datable to this window — the seventh time in the last eight briefs.

## What moved

### A client happily signed a payment to an address that can't receive it

On December 4, a security researcher found two live sellers in Coinbase's CDP Bazaar whose 402 response advertised `payTo = 0x0000...0000`, the Ethereum zero address, on Base mainnet.[^s01] The default `@x402/fetch` client signs that requirement anyway: its spend controls already reject an unknown asset or an amount over $1, but nobody had taught them to reject a destination that cannot hold the money. With USDC the transfer then reverts, so the agent gets a signing success followed by a settlement failure, after it already committed to the payment. _(unverified — single source, not independently confirmed with CDP Bazaar)_

```mermaid
sequenceDiagram
    participant Client as x402 client (default spend controls)
    participant Seller as Seller (CDP Bazaar listing)
    participant USDC as USDC contract
    Seller->>Client: 402 requirement, payTo = 0x000...000
    Client->>Client: checks asset + amount only — payTo unchecked
    Client->>USDC: sign + submit EIP-3009 authorization
    USDC--xClient: transfer to zero address reverts
```
*What the client checks today versus what it doesn't: asset and amount pass the filter, destination doesn't.[^s01]*

The fix on the table is one line: reject any EVM requirement whose `payTo` is the zero address, the same way an unknown asset is filtered today. The issue's author offered to send the PR.[^s01] No maintainer has responded yet.

The same week turned up two narrower bugs. `@x402/express` was leaking an internal `Settlement-Overrides` control header to the client whenever a protected route handler threw after setting the header — every sibling adapter (hono, fastify) already strips it on that path, express didn't.[^s02] And an AVM (Algorand) verifier was rejecting correctly signed payments from accounts using Algorand's new post-quantum Falcon-1024 signature, because its decoder silently drops the signature field it doesn't recognize; when the reporter patched just the signature check, the public TestNet facilitator verified and settled the payment without any other change.[^s03] Both are decoder and header-hygiene bugs rather than design flaws, and both come with a working one-line fix in the issue itself.

### mppx closes three ways to move money it shouldn't

Wevm shipped three mppx patches on December 8, each closing a distinct way the client could pay more, or pay twice, than its own limits allow.[^s04][^s05] One stopped a credential signed by a root key from reusing an active subscription after an account upgrade had retired that key — the client now checks the signer's config commitment and rejects the credential if it's stale.[^s04] Another made the client treat an idempotently-replayed Stripe PaymentIntent as a hard stop (`CredentialReplayedError`) instead of paying the replacement challenge it was offered.[^s04] A third folded Zone withdrawal fees into the client's own spending-limit checks, so a fee increase can no longer push a withdrawal over what the client authorized.[^s05] A fourth, shipped the day before, is smaller: Stripe charge challenges now carry a `livemode` flag, and the client refuses a challenge written for the other mode before it creates a payment token.[^s07]

None of the four has a public incident behind it — they read as hardening found in review or testing, not exploits caught in the wild. Stacked against this week's x402 bugs, though, the shape is the same: a payment client's job is now substantially "don't let the server-side counterparty's mistake, or a replay, become the client's problem," and that job keeps growing by one case at a time.

### Google answers a narrower question: who is this call from?

Google Cloud published a reference architecture for securing machine-to-machine calls into Gemini Enterprise agents. It sits underneath every other item this week: before a client can misbehave on payment, something has to establish what it's allowed to call at all.[^s06] The design has two IAM layers: platform-level access granted once, and per-agent access granted directly on an individual agent's own IAM policy. Both are reached through three keyless patterns: a caller's direct Google identity, Workload Identity Federation against an external OIDC or AWS credential, or WIF combined with service-account impersonation.[^s06] _(vendor-stated)_ The explicit target is removing static API keys as the credential for agent-to-agent calls. That's the same failure mode x402's spend-control bug shows on the payment side: a credential or address that looks valid on inspection but shouldn't be trusted by default.

## Why it matters

Every item this window is a patch, not an announcement: three live bugs against x402, four patches to mppx, and a reference architecture Google calls best practice rather than a new API. That's a different texture from the last two briefs' standards pledges and cross-filed proposals. It also says something about where these rails actually are: mature enough that the interesting news is what breaks when real sellers, real signers, and real retried requests hit them. The zero-address bug is the sharpest data point of the week for that reason: it's a demonstrated live gap, caught against two real sellers, before any client shipped a fix.

## Signals to watch

- Does `@x402/fetch` merge the zero-address rejection as a default, or as an opt-in nobody turns on?
- Other AVM facilitators may or may not share the Falcon-signature decoding gap; nothing here establishes which.
- mppx's four December patches: routine hardening, or the tail end of an incident that surfaces later.

## Limitations

All six primary sources this window are GitHub issues or release notes — self-reported by the finder or the maintainer, with no independent outlet covering any of them yet. The zero-address claim in particular rests on one researcher's account of contacting two sellers privately; this brief could not independently verify that CDP Bazaar served those responses. None of the three x402 issues shows a maintainer response as of this writing, so "filed" is the right word, not "fixed." Visa, Mastercard, Stripe, and PayPal produced no dateable news this window. DoorDash and Instinct announced an agent-led delivery integration on December 7, but it names no payment protocol or settlement mechanism, so it was scouted and left out as adjacent rather than on-beat.
