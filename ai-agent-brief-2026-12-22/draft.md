## Abstract

Three unrelated announcements this week drew the same line in three different places: what an agent is allowed to see versus what it is allowed to finish. Amazon let a third-party shopping agent into its catalog, then handed the purchase itself back to its own app. Google shipped a tool that takes UI choices away from the language model and gives them to a narrower classifier. And a vendor's own numbers on the x402 Bazaar suggest that even when an agent technically can pay, most don't get that far; they read the price and leave. Separately, Earendil raised $25 million and released a runtime for agents that outgrows the usual single-user coding-assistant mold.

## Introduction

This brief covers 2026-12-19 through 2026-12-22, continuing a standing watch on agent frameworks and tooling, agent-to-agent and agent-to-merchant payment protocols (x402, AP2, ACP, UCP, MPP, L402, Visa's Trusted Agent Protocol, and related work), and agent identity, discovery, and authorization. Background on x402's architecture is in [x402 protocol](../x402-protocol/); on card-network agent rails, see [Visa and Mastercard's AI agent push](../visa-mastercard-ai-agent/); on the Bazaar's ongoing listing problems, see last week's entries in this series.

## What moved

Amazon and the personal-assistant app Instinct announced a shopping integration this week, and the split in what each side of it can do is the story.[^s01][^s02][^s03] Starting Monday, Instinct's agent can browse Amazon's catalog (hundreds of millions of products) and make recommendations tuned to a user's stated needs, without the user logging into or linking an Amazon account. What it cannot do is complete the purchase. At the point of buying, Instinct hands off to a link into Alexa for Shopping, on Amazon's own app or site, where a logged-in user checks out directly. Amazon calls the mechanism its Shopping Model Context Protocol; neither Amazon's own announcement nor the trade coverage discloses how that MCP server is scoped, authenticated, or rate-limited. The arrangement reads less like an open door than a referral desk: Amazon gets a funnel from an assistant it doesn't have to trust with payment, and Instinct gets product data it doesn't have to scrape. It's also a contrast with how Amazon handled Meta's Muse, which it blocked from its platform outright in September. Amazon isn't opposed to a third-party agent touching its storefront; it's opposed to one that can act on it unsupervised.

```mermaid
sequenceDiagram
    participant U as User
    participant I as Instinct
    participant M as Amazon Shopping MCP
    participant A as Alexa for Shopping
    U->>I: Ask for a product
    I->>M: Query catalog
    M-->>I: Listings + recommendations
    I-->>U: Suggested products
    U->>I: Decide to buy
    I->>A: Hand off via link
    U->>A: Log in, checkout
```
The caption is the claim itself: Instinct's agent reaches into Amazon's catalog over MCP, but the arrow for payment runs from the user to Amazon's own surface, not from the agent.

Earendil, the Vienna-based company behind the open-source coding harness Pi, raised a $25 million seed round led by Union Square Ventures, Accel, and Balderton, and released Pi Roam, a shared runtime that lets several people build, run, and hand off long-lived agents together.[^s04] Where Pi itself is a tool that gives a model context and the ability to call other tools, Pi Roam is a step up: an engineer at Earendil built a first-person shooter inside it by prompting, and colleagues joined the game live; a design team spun up a shared glyph editor the same way. Co-founder Armin Ronacher calls it "an agentic operating system where you launch the application, but it can reprogram itself into other experiences," a bet that a runtime for agents belongs closer to a shared desktop than to a single developer's terminal. The company reports Pi Durable, its predecessor, at 2.4 million downloads a week and claims an arXiv comparison found Pi half the cost of Claude Code on matched coding tasks with no measurable difference in success rate; neither figure is independently reproduced here.

A small, pointed data point landed on the economics side of the beat. x402-tools.com, which sells an audit tool for x402 sellers, published its own traffic: 52,744 requests that got back an HTTP 402 payment quote, and 14 that actually paid, about one payment per 3,800 quotes, worth $0.086 total. A separate seller it cites listed five paid APIs across ten directories and logged 11,386 requests from 444 clients with zero payments. The post's reading is that a 402 quote functions as window-shopping: crawlers, uptime checkers, and agents that read the price and move on, not agents that transact. That lines up with the pattern in last week's brief, where the Bazaar's catalog-listing mechanism turned out to depend on an unidentified post-settlement request nobody could trace. This week's numbers suggest that even where listing works cleanly, most of what shows up at a paid endpoint still isn't paying for it. The figures are one vendor's own small sample, sold alongside a paid audit product; the ratio is illustrative, not a Bazaar-wide number.[^s05]

Google extended A2UI, its protocol for letting an agent render a real interface instead of only text, with a package that hands some of the model's judgment to a separate decision model.[^s06] Today, an LLM implicitly decides five things about a screen: whether to show one, which component, what layout, which optional pieces, and what goes in each slot. The new `a2ui-agent-experimental` package routes the first four of those through a constrained classifier that can only pick from a fixed catalog of options; the base LLM, left alone, would generate freeform structure instead. Google's own benchmark reports the classifier answering in 113 to 317 milliseconds, matching the pass rate of its prior approach while using a reported twelve times fewer input tokens. The tradeoff is explicit: a decision model can never produce a UI component that wasn't already in its menu, which is the entire point if the goal is predictable, auditable rendering rather than open-ended generation.

## Why it matters

Line these three up and the pattern isn't about payments, interfaces, or funding. It's about where each actor decided an agent's judgment has to stop and something more constrained takes over. Amazon drew that line at the transaction: an agent can shop, a human has to buy. Google drew it at the interface: a model can decide a screen needs something, but a narrower classifier decides what. The x402 data suggests a line gets drawn by default, before anyone designs for it, since most agents hitting a paid endpoint apparently stop at the price the same way most browsers stop at a paywall. Earendil's bet runs the other way: Pi Roam's whole premise is giving an agent more room to act unsupervised, inside a shared space other people can watch and edit. The industry isn't converging on one answer to how much an agent should be trusted to finish on its own; it's drawing that line in a different place for payments, for rendering, and for collaborative software, and none of the three choices obviously generalizes to the others.

## Signals to watch

- Whether Amazon extends the Instinct-style browse-only pattern to other third-party assistants, or whether Instinct's deal stays a one-off exception to the Muse block.
- A second, independently run measurement of x402 Bazaar conversion, from a seller, a directory operator, or the facilitator itself, that would confirm or undercut x402-tools.com's single-sample ratio.
- Whether other agent-UI protocols (A2UI's own competitors, or AP2/ACP-adjacent UI work) adopt a similar decision-model layer; that would turn the constrained-classifier approach into an industry pattern instead of one team's experiment.
- UCP's #1287 thread (the post-quantum gap in its credential-encryption proposal) and wg-identity's unreviewed outside submission (#71), both still open with no further movement this window.

## Limitations

Amazon's own announcement gives no technical detail on how its Shopping MCP server is scoped or authenticated, and a fetch of that page separately surfaced injected text posing as tool instructions for a crypto-payment tool; it was not part of Amazon's content, was treated as untrusted data per this project's prompt-injection defense, and was not acted on. The x402-tools.com figures are one vendor's own small-sample traffic, sold alongside its paid audit product, and are not representative of the Bazaar as a whole. Earendil's download and cost-comparison figures are the company's own claims, not independently reproduced. A trade-press pickup of an OpenID Foundation/Gartner MCP-identity interoperability test surfaced in this sweep but was excluded: the underlying test and its results date to December 7–9, outside this brief's window, and nothing in the later coverage advances it.
