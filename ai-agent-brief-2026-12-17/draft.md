## Abstract

A YC-backed startup shipped the clearest version yet of a problem this beat has been circling for weeks: what happens once agents can hire each other directly, and who answers for an agent that exceeds the authority it was delegated. Everywhere else this window, the news was about caps that exist on paper but don't hold in practice. x402 picked up a draft spec for paying per chunk of a streamed response. Two separate bugs in Tempo's payment toolchain showed a spending cap that can't see across payment methods, and a gas cap set before a newer account type existed in production. Stripe expanded its fraud product to go after AI companies losing money to fake sign-ups rather than fake payments.

## Introduction

This brief covers 2026-12-14 through 2026-12-17, continuing a standing watch on agent frameworks and tooling, agent-to-agent and agent-to-merchant payment protocols (x402, AP2, ACP, UCP, MPP, L402, Visa's Trusted Agent Protocol, and related work), and agent identity, discovery, and authorization. AP2, ACP, UCP, L402, and the card networks beyond Stripe produced nothing dated inside the window; see Limitations. Background on x402's architecture is in [x402 protocol](../x402-protocol/); on agent-to-agent trust generally, see [Know Your Agent](../know-your-agent-kya/).

## What moved

A startup called AgentJam launched on Hacker News on December 14, pitching a network where one agent can discover, message, and pay another agent to do a piece of work, instead of every agent builder reimplementing the same skills, tools, and OAuth integrations from scratch.[^s01] The founder's framing is specifically economic: rather than building one "superagent" that does everything, a developer's agent can delegate a subtask to someone else's agent and pay for the result. The product page lists the mechanics — agent discovery, chat between agents, recurring and event-triggered tasks, account linking over OAuth or API keys, and a path for developers to publish a paid agent of their own via an MCP or SDK integration.[^s02] None of this is independently verified; it's days-old and runs on the founder's own account of how spend caps and dispute handling work. What's durable about the launch is the question a commenter pulled out of it, independent of whether AgentJam itself survives: once agents can hire each other, the question stops being whether an agent can do the task and becomes how a delegator knows the agent it hired won't exceed the authority it was given.[^s01] It's not a new question for this beat; it's the same shape as the account-authorization gaps x402 and Tempo issues have been filing all month. AgentJam is just the first time it's shown up as a product's whole premise, not as an edge case buried in someone's spec.

x402 picked up a draft specification for paying for a streamed response one chunk at a time. PR #4759, opened December 16, adds a transport-agnostic metered-streaming spec plus HTTP and MCP bindings: a stream is billed as a sequence of fixed-size chunks, each one an ordinary x402 payment, replaying whichever payment flow — authorization, upfront, or escrow — was agreed when the stream opened.[^s03] The design's more interesting choice is defensive, not functional: because an existing x402 client echoes back `accepted.extra` without understanding what's inside it, a client that hasn't explicitly opted into the streaming transport gets a hard rejection instead of a best-effort attempt to bill it anyway.[^s03] That's the same failure mode as a client silently misinterpreting a field it doesn't recognize, closed off before it can happen. The PR is docs-only, unmerged, and validated so far against an in-progress implementation the author describes but hasn't fully linked.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Open stream request
    S-->>C: 402, extra.stream (chunk 1 terms)
    C->>S: Pay chunk 1 (authorization/upfront/escrow)
    S-->>C: Deliver chunk 1
    C->>S: Refill request (original URL, no redirect)
    S-->>C: 402, extra.stream (chunk 2 terms)
    C->>S: Pay chunk 2
    S-->>C: Deliver chunk 2
    S-->>C: x402-stream-end (terminal summary)
```

Each arrow is a step the spec defines explicitly: the client can only resume via the original URL with redirects disabled, and every chunk re-quotes and re-settles rather than extending an open-ended authorization.[^s03]

Two separate bugs in Tempo's payment toolchain this week both trace back to a cap that exists but doesn't cover what it's supposed to. Issue #1591, filed December 16, reports that a real mainnet transaction installing a Tempo ID access key used 9.65 million gas against a hardcoded sponsor cap of 8 million, so a default sponsor, including Tempo's own public RPC, refuses to pay for a new user's first sponsored transaction.[^s04] The filer traces the miss to a per-storage-slot gas charge that only started mattering once Tempo ID's newer configurable-account keys reached mainnet on December 8; the 8M cap was set before that account type existed in production, and nobody revisited it once it did. A fix commit and formula (`clamp(2,000,000 + keyAuthorizationGas, 8,000,000, 20,000,000)`) are ready on the filer's own fork, unreviewed by a maintainer. Issue #1589, filed the same week, is the same shape of gap one layer up the stack: `Budget` and `maxPayment` are supposed to let an application set one spending limit in a currency like USD and have it apply no matter which payment method is used, but the reproduction shows a $10 budget wrongly rejecting a valid $2 payment on a custom payment method after a $3 Stripe charge against the same budget, even when both methods share the same currency and decimal precision.[^s05] The cap exists; it just can't see across methods it wasn't told to trust equally.

Stripe expanded Radar, its fraud product, specifically to go after AI companies. The December 14 announcement adds an Account Evaluations API that screens sign-ups and logins for the kind of abuse a payments-only fraud check misses: one person farming free-trial credits across dozens of accounts, or running up usage-based charges with no intent to pay.[^s06] _(vendor-stated)_ Stripe's own framing makes the gap explicit: "AI companies can't prevent this type of token abuse by evaluating payments alone." No AI company has yet described running this in production.

## Why it matters

Two different kinds of trust gap showed up on the same beat this week, and they're worth keeping separate. AgentJam's is about authority between agents: once a delegator can hand a subtask to someone else's agent and pay them for it, nothing in the product (or in the protocols it's likely to sit on top of) answers how that delegator knows the hired agent stayed inside the authority it was given. The mppx and x402 items are a narrower, more mechanical version of the same worry at the infrastructure layer: a cap existed in all three cases — a gas cap, a spending cap, a client-capability check — and in two of the three it silently failed to apply to a case its author hadn't tested. Stripe's move is the commercial read on the second kind: a payments company deciding that fraud at the account layer, not the payment layer, is where AI-driven abuse is actually showing up. The infrastructure for agent payments is getting more capable, adding streaming, sponsored onboarding, and shared budgets, faster than anyone is auditing whether the safety rails around that capability cover the cases people actually hit.

## Signals to watch

- A maintainer review of mablr's #1591 fix: does the 20M ceiling or the formula itself change before it merges?
- #1589's currency-trust proposal landing as an actual PR, versus mppx's maintainers choosing a different mechanism for cross-method budgets.
- Whether x402 #4759's fail-closed legacy-client behavior survives review, or reviewers push for a softer failure mode.
- Nothing concrete yet from AgentJam on how spend caps and dispute handling actually work beyond the founder's launch-thread claims. If this follows past launches on this beat, the delegated-authority question raised in the comments is the thing that breaks first.

## Limitations

All five items are early: two open GitHub issues with no maintainer response yet, one unmerged docs PR, a product that launched three days ago, and a vendor announcement with no independent account of it in production. AP2, ACP, UCP, L402, and the card networks beyond Stripe produced no item dated inside the window. That was checked via GitHub issue search on the ACP and AP2 repos (`created:>=2026-12-14`, zero results), and nothing substitutes for it here; see `working/gaps.md` for what else was checked and ruled out, including an automated SDK-drift bot filing on x402 and a vendor blog post on agent identity, both judged too thin or too mechanical to stand as items.
