## Abstract

Three items this window sit in different corners of the same beat, and none of them is a protocol announcement. Cultured Code's popular to-do app Things shipped Model Context Protocol support split across two servers; the one facing mobile AI agents was deliberately built so it cannot read a user's existing data, only write to it. wevm's mppx library, patched yesterday for a digest-matching gap, shipped a second patch a day later closing nine more replay and verification holes in the same Machine Payments Protocol implementation. And Palo Alto Networks agreed to buy Terra Security, an Israeli startup that sells AI agents stress-testing a company's own network to find the holes before an attacker's agents do. No event broke on x402, AP2, ACP, UCP, or the card networks' agent-commerce programs this window, the third consecutive quiet edition for that sub-beat.

## Introduction

This brief covers 2026-12-22 through 2026-12-25, continuing a standing watch on agent frameworks and tooling, agent-to-agent and agent-to-merchant payment protocols (x402, AP2, ACP, UCP, MPP, L402, Visa's Trusted Agent Protocol, and related work), and agent identity, discovery, and authorization. Background on the payment protocols is in [MPP — A Documentation-Grounded Technical Analysis](../mpp-machine-payments-protocol/) and [Five Attacks on x402](../five-attacks-on-x402/). Yesterday's edition covered METR's findings on agent oversight inside Anthropic, mppx 0.24.0's digest fix, and Friend's $999 purchasing tier; none of those advanced further this window except mppx, which is this brief's second item.

## What moved

Cultured Code's Things, a long-running Mac and iOS to-do app with no prior agent story on this beat, added Model Context Protocol support in public beta on December 24.[^s01] The rollout is split in a way that is itself the news: a local MCP server runs on the user's own Mac and gives a connecting AI app full read-write access to their task data, while a separate cloud server serves mobile agents (ChatGPT, Claude, Grok, and agents like ChatGPT's Dot) and, in Cultured Code's words, "cannot read users' Things data—it can only enter data as it creates and edits a to-do list or project."[^s01] Setup requires Things 3.26 and a short pairing flow documented on Cultured Code's own site.[^s02] Nothing here is a protocol change; MCP already supports scoped tool access. What is new is a mainstream consumer app choosing, by default, to give a remote agent write access and nothing else, rather than the all-or-nothing API access that most third-party integrations still default to.

wevm shipped mppx 0.24.1 on December 24, a day after 0.24.0's fix for a Challenge whose digest could mismatch the request body it was meant to pay for.[^s03][^s04] The new release's patch notes list nine further fixes, most in payment verification and replay protection: servers now compare a Challenge's `currency` and `recipient` addresses case-insensitively; a Tempo charge server whose broadcast outcome is unknown now returns a retryable 402 instead of a 500; and, most pointedly, a Tempo charge server that received a transaction Credential for a transfer already recorded onchain before the server itself broadcast it will now refuse that Credential as replayed unless it holds its own broadcast record for that transaction and Challenge.[^s03] A related fix stops replay-claim windows on a shared payment memo from expiring, closing a case where a later Challenge could accept a transfer a previous one had already consumed.[^s03]

```mermaid
sequenceDiagram
    participant U as User's wallet
    participant S as Tempo charge server

    Note over U,S: Before 0.24.1
    U->>S: Broadcast transfer directly (server hasn't broadcast yet)
    U->>S: Present Credential for that transfer
    S-->>U: Settles — server has no record it never sent this itself

    Note over U,S: mppx 0.24.1
    U->>S: Broadcast transfer directly
    U->>S: Present Credential for that transfer
    S->>S: Check own broadcast record for this Challenge
    S-->>U: Refuse as replayed — no matching record
```
The caption is the claim: a server that settles any Credential matching an onchain transfer, regardless of who broadcast it, cannot tell "the payer settled what we charged them" from "the payer settled something that happened to match." 0.24.1 makes the server's own broadcast record the only thing it will accept as proof it was the one being paid.

As with yesterday's item, this is one TypeScript implementation maturing, not the MPP specification changing — but a second release in 24 hours, with nine more fixes in the same area, says the first pass at "the client and server agree on what was paid for" needed more than one patch to hold.

Palo Alto Networks said on December 23 it would acquire Terra Security, an Israeli startup whose product has human and AI-agent red teams stress-test a customer's own networks and web apps to find exploitable gaps before anyone else does.[^s05] Deal terms are undisclosed by both companies; Calcalist reported a price of roughly $550 million, which TechCrunch's reporting cites but does not independently confirm _(unverified — single source)_. CEO Nikesh Arora framed the acquisition as pre-empting a specific threat model: Terra will "help organizations find and fix exploitable vulnerabilities before AI attackers can weaponize them."[^s05] Where Terra differs from this window's other two items is in who the agent works for: Things' and mppx's agents act on behalf of a user or a payer, while Terra's agents act on behalf of the defender, attacking the defender's own systems on purpose.

## Why it matters

Read next to each other, these three items describe the same design choice showing up at three different scales. Things decided a remote agent gets write access and no read access at all. mppx's fixes are, almost without exception, about making sure a server never accepts a claim it cannot independently verify against its own record. And Terra's entire business model is that the fastest way to find where an agent's access exceeds what it should verify is to point another agent at it on purpose, before an adversary's agent finds the same gap. None of this is a standards-body decision; it is three vendors, independently, converging on the same instinct that an agent's access should be narrower and more verifiable than a human's would be in the same role. The payment-rail standards work on this beat (x402, AP2, ACP, UCP) is trying to formalize exactly that instinct, and for the third straight window it produced nothing dated to point to.

## Signals to watch

- Does any other mainstream consumer app pick up Things' write-only cloud server pattern, or does it stay a one-off?
- A third mppx patch in this area would mean 0.24.1 did not actually close the replay-protection gaps.
- Palo Alto Networks disclosing the Terra Security deal price, or a similar acquisition from another platform security vendor in Q1 2027.
- A fourth consecutive quiet edition for the payment-rail sub-beat (x402, AP2, ACP, UCP, the card networks) would be the longest stretch yet in this brief's run.

## Limitations

Things' access-separation design is described only by Cultured Code's own help page and TechCrunch's reporting on it; no independent security review of either MCP server exists yet, and this brief did not test the integration directly. The mppx changelog is the vendor's own account of its fixes, not an independently reproduced finding, and the release page gives no day-and-year-free timestamp beyond "24 Dec," which this brief resolves to 2026 from the page's copyright footer. Terra Security's acquisition price rests on one trade outlet (Calcalist) relayed through TechCrunch, not on a disclosure from either company. Searches this window covering Visa, Mastercard, Stripe, the x402 Foundation, AP2/FIDO governance, and UCP directly turned up nothing dated inside 2026-12-22 through 2026-12-25; that sub-beat's silence is a result of this brief's search, not confirmation that nothing happened there.

